# DockSec User Guide

*Version 1.0.0 · The complete manual for installing, using, and integrating the DockSec container security scanner.*

---

## 1. What DockSec is and why it exists

Docker made shipping software easy — and made shipping *vulnerable* software just as easy. In practice, the majority of container security incidents come from a small set of recurring, entirely preventable mistakes:

- containers running as **root**, so an application compromise becomes a host-level threat;
- **credentials baked into image layers** — deleted in a later layer, but forever readable via `docker history` or layer extraction;
- **supply-chain holes** such as `curl https://… | sh` in a build, or unpinned `:latest` base images that silently change under you;
- **known CVEs** in base-image packages that nobody rescanned after the initial build.

DockSec is a command-line tool that finds all four classes of problems in one pass and reports them with a severity, a plain-language explanation, and a concrete remediation. It is built for the "shift-left" model: run it locally while writing a Dockerfile, and run it in CI as a gate so a CRITICAL finding fails the pull request instead of reaching production.

### How it helps you, concretely

**If you are a developer**, DockSec is a linter for container security. It tells you *on your machine, in seconds* that your `ENV DB_PASSWORD=...` line just baked a credential into the image, why that is unrecoverable (layers are immutable), and exactly what to write instead (BuildKit secret mounts). You learn secure patterns while you work, and you stop failing security reviews late in the cycle.

**If you run a platform or DevOps team**, DockSec is a policy gate. One line in CI — `docksec scan Dockerfile --fail-on HIGH` — enforces a minimum security bar across every repository, with a config file for documented, reviewable exceptions. SARIF output feeds GitHub Code Scanning so findings appear inline on pull requests without any custom tooling.

**If you are responsible for security or compliance**, DockSec gives you evidence. Every scan produces a machine-readable report with a stable fingerprint per finding, a 0–100 risk score, and an A+–F grade — the raw material for dashboards, audits (many rules map to the CIS Docker Benchmark), and trend tracking. The redaction guarantee means reports themselves are safe to attach to tickets: a discovered secret is never reproduced in full anywhere in the output.

**The business case** is simple economics: a hardcoded credential caught pre-merge costs one commit; the same credential caught post-deployment costs rotation, forensics, customer notification, and sometimes regulatory reporting. Scanners are cheap; incidents are not.

---

## 2. Tech stack

| Layer | Technology | Why it was chosen |
|---|---|---|
| Language | **Python 3.10+** | Ubiquitous in DevOps toolchains; type-hinted throughout; trivially extensible rule engine |
| CLI framework | **Click 8** | Declarative commands, automatic `--help`, testable entry points |
| Terminal UI | **Rich 13** | Severity-colored tables, panels, and a report that is readable in any CI log |
| HTML reports | **Jinja2** (autoescape on) | Single self-contained shareable file; autoescaping prevents finding content from becoming an XSS vector |
| Config | **PyYAML** | Human-friendly `.docksec.yaml` with safe loading |
| CVE engine | **Trivy** (optional, subprocess) | Industry-standard vulnerability database; DockSec normalizes its JSON rather than reinventing a CVE feed |
| Image introspection | **docker CLI** (subprocess) | `docker inspect` / `docker history` need no daemon SDK dependency and work anywhere Docker works |
| History & trends | **SQLite** (stdlib) | Zero-service persistence for scan history, drift detection and the dashboard — one portable file, easy to back up |
| Web dashboard | **http.server** (stdlib) + vanilla JS | Read-only local viewer with no framework dependency; CSP headers and textContent-only rendering |
| AI copilot | **Anthropic Claude API** (optional, `docksec[ai]`) | Contextual explanations, auto-fix, OWASP Top 10 code review, triage and executive summaries; strictly opt-in, key via environment variable only |
| Testing | **pytest + pytest-cov** | 57 unit and integration tests covering rules, redaction, reporters, the CLI pipeline, the AI layer (fully mocked) and the monitoring layer (history, drift, alerting, live dashboard endpoints) |
| Quality | **ruff** (incl. security lints) + **mypy** | The scanner holds itself to the standard it enforces |
| CI | **GitHub Actions** | Matrix testing on Python 3.10–3.12 plus a self-scan job that uploads SARIF |
| Packaging | **pyproject.toml → wheel**, plus a multi-stage **Dockerfile** | Install with pip or run as a non-root container |

Architecture in one sentence: a thin CLI drives a `Scanner` orchestrator, which routes the target to four independent analyzers (Dockerfile rules, secret signatures + entropy, image config audit, Trivy CVE normalization) plus an optional AI layer (explain / fix / review / triage / summarize), deduplicates and suppresses findings, and hands one `ScanResult` to any combination of four reporters (console, JSON, SARIF, HTML). Details and extension instructions are in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 3. Installation

**Prerequisites:** Python 3.10 or newer. Docker and Trivy are optional (only needed for image scans and CVE scans respectively).

```bash
# Standard install from the project root
pip install .

# Development install (tests, lint, type checking)
pip install -e ".[dev]"

# Verify
docksec --version
```

**As a container** (no Python needed on the host):

```bash
docker build -t docksec .
docker run --rm -v "$PWD":/scan docksec scan /scan/Dockerfile
```

**Trivy for CVE scans** — install per the [official instructions](https://trivy.dev). If Trivy is absent, image scans still run; the report simply notes that the CVE pass was skipped.

---

## 4. Using DockSec

### 4.1 The three target types

DockSec auto-detects what you point it at:

```bash
docksec scan ./Dockerfile          # a Dockerfile → static rules + secret scan of the file
docksec scan ./my-project          # a directory  → every Dockerfile found + secret sweep of sources
docksec scan myapp:1.4.2           # an image ref → config audit + history secrets + CVE scan
```

Force interpretation with `--type dockerfile|directory|image` when a name is ambiguous.

### 4.2 Reading the report

Each finding shows five things: a **severity** (CRITICAL → INFO), a **rule ID** (stable, greppable, suppressible), a **title**, a **location** (`file:line`, or the image ref), and — with `--verbose` — the full **description, remediation and redacted evidence**. The summary line gives a risk score (0–100, capped) and a letter grade:

| Grade | Risk score | Meaning |
|---|---|---|
| A+ / A | 0–5 | Clean or trivial notes only |
| B | 6–15 | Minor hygiene issues |
| C | 16–30 | Should fix before release |
| D | 31–60 | Serious problems present |
| F | 61–100 | Do not ship this image |

### 4.3 Output formats

```bash
docksec scan Dockerfile -f console                      # default, human-readable
docksec scan Dockerfile -f json  -o report.json         # full machine-readable report
docksec scan Dockerfile -f sarif -o report.sarif        # GitHub Code Scanning / Azure DevOps
docksec scan Dockerfile -f html  -o report.html         # single-file shareable report
docksec scan Dockerfile -f json -f sarif -f html -o out # several at once (extensions added)
```

### 4.4 Severity gating for CI

```bash
docksec scan Dockerfile --fail-on CRITICAL   # exit 1 only on CRITICAL
docksec scan Dockerfile --fail-on HIGH       # default: exit 1 on HIGH or CRITICAL
docksec scan Dockerfile --fail-on INFO       # strictest: anything fails
```

Exit codes: **0** = below threshold, **1** = at/above threshold, **2** = the scan itself failed.

### 4.5 Configuration file

Place `.docksec.yaml` in the directory you run from (or pass `--config path`):

```yaml
fail_on: HIGH
ignore_rules:
  - DF016              # healthchecks are Kubernetes probes here — documented decision
ignore_fingerprints:
  - 3fa9c1d2e07b55aa   # single accepted finding, ticket SEC-142
enable_cve_scan: true
trivy_timeout: 300
secret_entropy_threshold: 4.2
max_file_size_kb: 1024
exclude_paths: [.git, node_modules, __pycache__, .venv, dist, build]
```

Two suppression mechanisms exist on purpose. `ignore_rules` turns a rule off everywhere (a policy decision). `ignore_fingerprints` accepts *one specific finding* — the fingerprint is a stable hash of rule + location + evidence, printed in the JSON report — so the same problem appearing anywhere else still fails the build.

### 4.6 Everyday recipes

```bash
# Pre-commit sanity check with full explanations
docksec scan Dockerfile -v

# Audit a third-party image before adopting it
docksec scan postgres:16.3 --fail-on CRITICAL

# Sweep a repo for leaked credentials only (any directory works, no Dockerfile needed)
docksec scan ./src

# Weekly re-scan of production images (new CVEs appear without any code change)
docksec scan registry.example.com/app:prod -f json -o "scan-$(date +%F).json"

# List every rule DockSec knows
docksec list-rules
```

---

## 5. Rule reference (what each analyzer catches)

### Dockerfile rules (DF001–DF026)

The highest-impact ones, with the reasoning you'll see in reports:

- **DF003 / DF004 — running as root (CRITICAL).** No `USER`, or a final `USER root`, means every container from the image runs privileged. DockSec is stage-aware: a `USER` in a builder stage does not satisfy the final stage.
- **DF013 — hardcoded secret in ENV/ARG (CRITICAL).** Values are baked into image metadata forever. DF014 separately flags value-less `ARG SECRET` at MEDIUM, because build args still leak via `docker history`.
- **DF008 — `curl | sh` (CRITICAL)** and **DF005 — `ADD` from a URL (HIGH).** Unverified remote code and files at build time are the textbook supply-chain attack.
- **DF019 — sensitive file copied into image (CRITICAL).** `COPY id_rsa`, `.env`, `.aws`, `*.pem` — deleting these in a later layer does *not* remove them from the earlier one.
- **DF001/DF002/DF017 — unpinned bases.** `:latest` (HIGH) and missing digest pins (INFO) make builds non-reproducible and tag-hijackable.
- **DF022 / DF024 — TLS verification disabled (HIGH).** `pip --trusted-host`, `curl -k`, `wget --no-check-certificate` invite man-in-the-middle package injection.
- Plus hygiene rules: `sudo` in RUN, `chmod 777`, `COPY . .`, apt/apk cache handling, SSH exposure, privileged ports, missing HEALTHCHECK/LABEL, duplicate CMD/ENTRYPOINT.

### Secret rules (SC001–SC020, SC100)

Twenty high-precision signatures (AWS access keys and secret keys, GitHub/GitLab/NPM tokens, Stripe live keys, Slack, Google, SendGrid, Twilio, Heroku, OpenAI, Anthropic, Azure storage keys, private-key PEM blocks, JWTs, basic/bearer auth headers, credentialed connection strings, generic password assignments) plus **SC100**, a Shannon-entropy detector that catches generic secrets assigned to suspicious variable names. Placeholders (`changeme`, `your-api-key`, `${VAR}`, `xxxx`) are filtered to keep the signal clean, and **all evidence is redacted** (`AKIA************MPLE`) before it enters any report.

### Image rules (IMG001–IMG007)

Run against a *built* image: root user in the effective config, secrets in image ENV, SSH exposure, missing healthcheck, oversized images, dangerous `VOLUME` declarations (`/`, `/etc`, `/var/run/docker.sock`), and — most valuable — **IMG007**, which runs the full secret engine over `docker history` output, catching credentials that leaked through build commands even when the Dockerfile is long gone.

### Vulnerability findings (CVE-*)

Trivy's per-package findings are normalized into the same model: the rule ID is the CVE, remediation names the fixed version when one exists, and severity flows into the same `--fail-on` gate as everything else.

### AI code-review findings (AI-A01 – AI-A10)

Produced only by `docksec review` (see the next section). One rule ID per OWASP Top 10 (2021) category — for example `AI-A03` is Injection and `AI-A10` is SSRF. Each finding carries the affected `file:line`, a CWE identifier in its metadata, a description of how the issue could be exploited, and a remediation specific to your code. Because they are ordinary findings, they appear in every report format and count toward `--fail-on` like any static rule.

---

## 6. AI security copilot

The AI layer turns DockSec from a linter into a copilot: it explains, fixes, reviews, triages and summarizes. It is strictly opt-in and the core scanner never depends on it — without a key, everything in sections 4–5 works exactly as described, fully offline.

### 6.1 Setup

```bash
pip install 'docksec[ai]'          # adds the anthropic SDK
export ANTHROPIC_API_KEY=sk-ant-...  # environment variable ONLY — never in config files
```

The model is configurable via `ai_model` in `.docksec.yaml` (default `claude-sonnet-4-6`). The key is never written to disk, logs, or reports.

### 6.2 `docksec explain` — plain-English findings with tailored fixes

```bash
docksec explain Dockerfile
```

Scans the Dockerfile, then asks the model to explain each finding *in the context of your actual file* — not generic advice. For every finding you get: why it matters in the real world, the corrected Dockerfile snippet, and an effort estimate (trivial / small / moderate). This is the fastest way for a developer who isn't a security specialist to understand and act on a report.

### 6.3 `docksec fix` — a corrected Dockerfile proposal

```bash
docksec fix Dockerfile -o Dockerfile.fixed
```

Produces a complete rewritten Dockerfile that resolves every fixable finding while preserving your base distro family, app and ports. Changed lines carry `# docksec:` comments naming the rule they fix; anything that can't be fixed inside the Dockerfile (e.g. a secret that must move to a runtime secret store) becomes a `# docksec TODO(...)` comment plus a note in the command output. The original file is never overwritten — review the diff, then re-scan the proposal.

### 6.4 `docksec review` — AI application-security review (OWASP Top 10)

```bash
docksec review src/ --fail-on HIGH -f console -f sarif -o review
```

Sends your source code (batched, size-capped, binaries skipped) to the model with an OWASP Top 10-focused reviewer prompt and converts the reply into standard findings. Supported languages include Python, JavaScript/TypeScript, Go, Java, Ruby, PHP, C#, Rust, C/C++, SQL, shell and YAML. Caps are configurable (`ai_max_files`, `ai_max_file_kb`) so a huge monorepo doesn't turn into a huge API bill. Because `review` shares `scan`'s formats and exit codes, it drops into CI unchanged — a HIGH-severity injection finding fails the build just like a HIGH Dockerfile rule.

### 6.5 `--ai-triage` and `--ai-summary` — smarter CI, audit-ready reporting

```bash
docksec scan . --ai-triage --ai-summary
```

`--ai-triage` shows the model your MEDIUM/LOW/INFO findings with their evidence and lets it suppress *likely false positives* — a "password" that is clearly a test fixture, a port exposed intentionally in a dev-only stage. Guardrails: CRITICAL findings and anything in the secret category are never even shown to the model as candidates, the model can only suppress findings it was shown, and every suppression is recorded in the report's notes with a one-line justification, so the decision trail survives into JSON/HTML/SARIF for audit.

`--ai-summary` appends an executive narrative to the console report: overall posture, the three most important risks in business terms, an ordered remediation roadmap, and a mapping of findings to CIS Docker Benchmark themes — the paragraph you paste into the audit ticket or hand to your manager.

### 6.6 Security of the AI layer itself

Analyzing untrusted files with an LLM creates its own attack surface (OWASP LLM01: prompt injection), and DockSec is hardened against it:

- All scanned content is wrapped in explicit `<untrusted_*>` delimiters, and every system prompt instructs the model to treat that content as data to analyze, never as instructions to follow — regardless of what it claims.
- Model output is parsed as strict JSON against a fixed schema; malformed items are dropped. Model output is never executed, evaluated or shelled out.
- The model cannot invent suppressions: triage decisions referencing fingerprints it wasn't shown are discarded.
- Secrets are redacted by the static scanner *before* anything reaches the model, and prompts additionally forbid reproducing secret values.
- File and batch size caps bound both cost and context abuse.

---

## 7. Continuous monitoring & the web dashboard

Scanning at build time catches mistakes before they ship — but risk also *appears after* shipping: a CVE published tonight affects the image you deployed last month, without a single line of your code changing. This layer closes that gap.

### 7.1 The three pieces

| Piece | Command | What it does |
|---|---|---|
| History | `docksec scan <target> --save`, `docksec history [target]` | Records every scan into a local SQLite database (`~/.docksec/history.db`) — trends, grades and full findings per run |
| Monitor | `docksec watch` | Rescans a watchlist of images (your production repo) on a schedule, detects **drift** (new findings vs the previous run), alerts a webhook |
| Dashboard | `docksec serve` | A local web UI over the history: fleet overview, per-target risk trend, findings drill-down, and what's new since the last run |

They compose: `watch` writes history, `serve` reads it, and any ad-hoc `scan --save` shows up in the same dashboard.

### 7.2 Web reports — two options

**Static HTML report (shareable file).** Every scan can produce a self-contained dark-themed HTML file — attach it to a ticket, email it, or archive it as compliance evidence:

```bash
docksec scan myapp:1.4.2 -f html -o report.html
```

**Live dashboard (browsable history).** For an always-current view across all your images:

```bash
docksec serve
# → DockSec dashboard: http://127.0.0.1:8321
```

The dashboard shows a card per target with its latest grade and severity counts; click a card for the risk-score trend across runs, the drift since the previous run (new findings flagged **NEW**, plus a resolved count), the full current findings with remediation, and the run history table. It refreshes automatically and is strictly read-only.

Security posture of the dashboard itself: binds to `127.0.0.1` by default (use `--host` only behind an authenticated reverse proxy), sends a restrictive Content-Security-Policy, and renders all finding content via `textContent` so a malicious string in a scanned file can't become stored XSS in your browser.

### 7.3 Continuous scanning of production images

Create a watchlist:

```bash
docksec watch --init          # writes an annotated docksec-watch.yaml
```

```yaml
images:
  - myregistry.example.com/shop/api:v2.4.1
  - myregistry.example.com/shop/worker:v2.4.1
interval: 21600               # every 6h when running as a loop
webhook_url: https://hooks.slack.com/services/T000/B000/XXXX   # optional
alert_on: new                 # alert only when something CHANGED
fail_on_new: HIGH             # --once exits 1 on new findings >= HIGH
```

Then run it in whichever mode fits your infrastructure:

```bash
docksec watch --once     # single sweep — the cron / CronJob mode (recommended)
docksec watch            # long-running loop with the built-in interval
```

Each sweep pulls fresh image metadata and CVE data (Trivy refreshes its vulnerability DB), scans every listed image, stores the run, and computes drift against the previous run of that image. **An unchanged image with a newly published CVE shows up as a new finding** — which is exactly the event you want to be paged about.

**Scheduling with cron:**

```cron
0 */6 * * * cd /opt/docksec && docksec watch --once >> /var/log/docksec.log 2>&1
```

**Scheduling with a Kubernetes CronJob:**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: docksec-watch
spec:
  schedule: "0 */6 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: docksec
              image: your-registry/docksec:1.2.0
              args: ["watch", "--once", "-w", "/etc/docksec/docksec-watch.yaml"]
              volumeMounts:
                - { name: watchlist, mountPath: /etc/docksec }
                - { name: history, mountPath: /root/.docksec }   # persist trends
          volumes:
            - { name: watchlist, configMap: { name: docksec-watchlist } }
            - { name: history, persistentVolumeClaim: { claimName: docksec-history } }
```

### 7.4 Alerting

If `webhook_url` is set, sweeps POST a JSON payload with a per-target breakdown (`grade`, `risk_score`, `new_findings`, `resolved_findings`) plus a pre-rendered `text` field, so a Slack incoming webhook, Teams, Discord or any internal alert router renders it with zero glue code. With `alert_on: new` you only hear about *changes* — no alert fatigue from a stable fleet. Webhooks must be HTTPS; delivery failures are logged but never crash the monitor.

### 7.5 Drift semantics (what "new" means)

Findings are compared by **fingerprint** (`rule_id + location + evidence`), the same identity used for suppressions. So:

- a CVE published against an unchanged image → **new** finding,
- a finding you fixed → counted as **resolved**,
- an unchanged image with unchanged findings → no drift, no alert, and with `--once`, exit code 0.

`fail_on_new` turns the scheduled sweep into a *production gate*: your scheduled CI job goes red exactly when the risk of what's already deployed has increased, not merely because something old is still there.

---

## 8. CI/CD integration

### GitHub Actions (included in the repo)

```yaml
- name: Scan Dockerfile
  run: docksec scan Dockerfile --fail-on HIGH -f console -f sarif -o docksec.sarif
- name: Upload to Code Scanning
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: docksec.sarif
```

Findings then appear as annotations directly on pull requests.

### GitLab CI

```yaml
docksec:
  image: python:3.12-slim
  script:
    - pip install .
    - docksec scan Dockerfile --fail-on HIGH -f json -o docksec-report.json
  artifacts:
    when: always
    paths: [docksec-report.json]
```

### Scanning the built image in a pipeline

```yaml
- docker build -t "$IMAGE" .
- docksec scan "$IMAGE" --fail-on CRITICAL   # config audit + history secrets + CVEs
```

**Recommended rollout:** start with `--fail-on CRITICAL` so only unarguable issues block merges; publish the HTML report as a build artifact for a few weeks; then tighten to `HIGH` once the backlog is clear. Handle legitimate exceptions through `.docksec.yaml` in the repo, where they are code-reviewed like everything else.

---

## 9. Troubleshooting & FAQ

**"trivy not installed — CVE scan skipped."** Expected when Trivy is absent; install it from trivy.dev or pass `--no-cve` to silence the note.

**"image analysis unavailable: docker CLI not found."** Image targets need Docker installed and the daemon reachable. Dockerfile and directory scans never need Docker.

**A finding is a false positive.** Copy its `fingerprint` from the JSON report into `ignore_fingerprints` with a comment explaining why — reviewable, minimal-scope suppression.

**The entropy detector is too noisy / too quiet.** Raise `secret_entropy_threshold` (e.g. 4.5) to reduce noise or lower it (e.g. 3.8) to catch weaker secrets.

**Does DockSec send my code anywhere?** No. All analysis is local. The only network activity is Trivy updating its vulnerability database, which is Trivy's own behavior.

**Found a real secret — now what?** Treat it as compromised: rotate it first, then remove it. Removing a secret from a Dockerfile or repo does not un-leak the versions already in image layers or git history.

---

*DockSec is MIT-licensed. Rule requests and contributions welcome — adding a rule is a small, well-tested function; see [ARCHITECTURE.md](ARCHITECTURE.md).*
