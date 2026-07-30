# DockSec Architecture

## Design goals

1. **Analyzers are independent plugins.** Each detection engine knows nothing about the others; they only agree on producing `Finding` objects. Adding a fifth analyzer touches one file plus one routing line.
2. **One data model, many views.** Severity gating, deduplication, suppression, risk scoring, and all four report formats operate on the same `ScanResult` — so a new reporter or a new analyzer automatically works with everything else.
3. **Graceful degradation.** Missing Docker or Trivy never crashes a scan; the capability is skipped and recorded in `result.errors`.
4. **Never re-leak what you find.** Redaction happens inside the analyzers, before evidence is stored, so no reporter can accidentally print a live secret.

## Data flow

```
                       ┌────────────────────────────────────────────┐
 CLI (click)           │              Scanner (orchestrator)        │
 docksec scan TARGET ─▶│  detect_target_type → route to analyzers   │
   --fail-on HIGH      │  dedupe (fingerprints) → apply suppressions│
   -f console,sarif    └───────┬────────┬───────────┬─────────┬─────┘
                               ▼        ▼           ▼         ▼
                        Dockerfile   Secret      Image      CVE
                        Analyzer     Scanner     Analyzer   Scanner
                        (26 rules,   (20 sigs +  (docker    (trivy JSON
                        stage-aware  entropy,    inspect/   normalized)
                        parser)      redaction)  history)
                               │        │           │         │
                               └────────┴─────┬─────┴─────────┘
                                              ▼
                                         ScanResult
                                (findings, risk score, grade)
                                              │
                     ┌──────────┬─────────────┼─────────────┐
                     ▼          ▼             ▼             ▼
                  Console     JSON         SARIF          HTML
                  (rich)    (full dump)  (code scanning) (jinja2, autoescaped)
                                              │
                                    exit code 0 / 1 / 2
```

## Module map

```
src/dss/
├── cli.py                     # click commands: scan, list-rules; exit-code logic
├── scanner.py                 # target detection, analyzer routing, suppression
├── config.py                  # .docksec.yaml loading, precedence rules
├── models.py                  # Finding, ScanResult, Severity, risk score/grade
├── analyzers/
│   ├── dockerfile_analyzer.py # parser (continuations, stages) + 26 rule functions
│   ├── secret_scanner.py      # signatures, Shannon entropy, placeholder filter, redact()
│   ├── image_analyzer.py      # docker inspect/history audits (IMG001–IMG007)
│   └── cve_scanner.py         # trivy subprocess wrapper + finding normalization
├── reporting/
│   ├── console_reporter.py    # rich tables/panels
│   ├── json_reporter.py       # JsonReporter + SarifReporter (2.1.0)
│   ├── html_reporter.py       # jinja2 render of templates/report.html.j2
│   └── templates/report.html.j2
└── utils/logger.py            # stderr logging, --verbose switch
```

### AI layer (`src/dss/ai/`)

| Module | Responsibility |
|---|---|
| `client.py` | Single choke-point over the Anthropic Messages API: env-var key handling, strict JSON parsing, `wrap_untrusted()` delimiters. Everything else is trivially mockable through it. |
| `prompts.py` | System prompts; every one embeds the same hardening preamble (untrusted-data rule, no secret reproduction, fixed output schema). |
| `remediation.py` | `explain` (per-finding explanation + tailored fix snippet) and `fix` (full corrected Dockerfile proposal). |
| `code_review.py` | `CodeReviewAnalyzer` — collects source files (suffix allow-list, size/count caps, exclude paths), batches them, and converts the model's OWASP-Top-10 JSON into ordinary `Finding` objects (`AI-A01`…`AI-A10`, `Category.CODE`). |
| `triage.py` | Candidate selection (MEDIUM/LOW/INFO only, never secrets), decision validation (unshown fingerprints are discarded), and `apply_triage` which records an audit note per suppression. |
| `summary.py` | Executive summary in fixed Markdown sections from `ScanResult.to_dict()`. |

### Continuous-monitoring layer

| Module | Responsibility |
|---|---|
| `history.py` | `HistoryStore` — SQLite persistence of every run (thread-safe via one locked connection), per-target history, and `drift()` computing new/resolved findings between consecutive runs by fingerprint. |
| `monitor.py` | `docksec watch` — watchlist config (`docksec-watch.yaml`), sweep orchestration (scan → drift → record), HTTPS webhook alerting with an `alert_on: new` change-only mode, and a `fail_on_new` gate for `--once` scheduled runs. |
| `serve.py` + `reporting/templates/dashboard.html` | `docksec serve` — stdlib `http.server` dashboard, read-only, bound to localhost by default: fleet overview, per-target trend, drift and findings drill-down over three JSON endpoints. |

## Key decisions

**Own Dockerfile parser instead of a dependency.** The parser (~40 lines) handles exactly what the rules need — comments, line continuations, multi-stage tracking — and keeps rules trivially unit-testable against raw strings. Rules that only make sense for the runtime image (USER, HEALTHCHECK, EXPOSE) evaluate only the *final* stage; builder stages are exempt.

**Subprocess over SDK for Docker.** `docker inspect` and `docker history --no-trunc` are stable, need no daemon socket library, and make `image_analyzer` testable by mocking one `_run()` function.

**Trivy delegation for CVEs.** Maintaining a CVE database is a product in itself. DockSec wraps Trivy and *normalizes* its output into the shared model, so vulnerability findings participate in the same gating, suppression and reporting as everything else — while the dependency stays optional.

**Fingerprints for suppression.** `sha256(rule_id | location | evidence)[:16]` gives every finding a stable identity. Teams suppress *one accepted instance* rather than a whole rule, and suppressions survive unrelated file changes.

**AI as a layer, not a dependency.** The core scanner never imports `dss.ai`; AI features lazy-import inside CLI commands. The `anthropic` package is an optional extra, the key comes exclusively from `ANTHROPIC_API_KEY`, and a missing key produces exit 2 with instructions rather than a stack trace. AI findings reuse the `Finding` model, so reporting, SARIF, suppression and gating gained OWASP code review without a single change.

**Prompt-injection hardening (OWASP LLM01).** Scanned files are adversarial input to the AI layer. Defenses, in order: static redaction of secrets happens before any model call; content travels inside `<untrusted_*>` delimiters that every system prompt declares data-only; replies are parsed as strict JSON against a fixed schema (malformed items dropped, never repaired by eval); triage cannot suppress findings it wasn't shown, and CRITICAL/secret findings are excluded from candidacy in code, not in the prompt; every AI suppression writes an auditable justification into the result.

**SQLite + stdlib HTTP for continuity.** Continuous validation needs memory (history) and a viewport (dashboard), not a SaaS. SQLite gives durable, portable, zero-service history; `http.server` gives a read-only local viewer with no web-framework dependency. Drift reuses the existing fingerprint identity, so "new since last run" is exact, not heuristic — and a CVE published against an *unchanged* image surfaces as drift, which is the monitoring event that matters in production.

**Dashboard hardening.** Scanned content is attacker-influenced, and it flows into a browser. The dashboard renders every value through `textContent` (never `innerHTML`), ships a restrictive Content-Security-Policy, binds to 127.0.0.1 unless explicitly overridden, and is entirely read-only — there is no endpoint that mutates state or triggers scans.

**Risk score is deliberately simple.** Sum of severity weights (CRITICAL=10, HIGH=7, MEDIUM=4, LOW=1), capped at 100, mapped to A+–F. Simple enough to explain in a PR comment, sensitive enough to trend on a dashboard.

## Adding a rule (5-minute guide)

1. Write a method on `DockerfileAnalyzer` that takes parsed instructions and returns `list[Finding]` — copy any `_check_*` method as a template. Pick the next `DFxxx` ID and a fitting severity.
2. Register it in `analyze()`.
3. Add a positive and a negative test in `tests/test_dockerfile_analyzer.py`.
4. Add the row to `list-rules` in `cli.py`.

New secret signatures are even smaller: append one `Signature(...)` entry to `SIGNATURES` in `secret_scanner.py` and add a test. Remember the placeholder filter runs after your regex, so example values in docs won't fire.

## Quality gates

- `pytest` — 57 tests spanning parser edge cases, every high-severity rule, redaction guarantees, config precedence, end-to-end scans, and reporter output shape (including SARIF schema fields and HTML autoescaping). The AI layer is tested against a fake client — schema conversion, guardrails (forged fingerprints, CRITICAL/secret exclusion), file caps and JSON-extraction edge cases — with zero network access.
- `ruff` with security lints (`S` rules) enabled — the scanner lints itself for the classes of issues it detects.
- `mypy` for type checking; GitHub Actions runs the matrix on Python 3.10–3.12 and performs a self-scan whose SARIF uploads to Code Scanning.
