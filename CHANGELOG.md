# Changelog

All notable changes to DockSec. Format follows [Keep a Changelog](https://keepachangelog.com); versioning follows [SemVer](https://semver.org).

## [1.2.0] — 2026-07-25 — Continuous monitoring & web dashboard

Scanning only before deployment leaves a blind spot: vulnerabilities are published *after* images ship. This release makes DockSec continuous.

### Added
- **Scan history** (`dss/history.py`): every scan can be persisted to a local SQLite database (`~/.docksec/history.db`) with `docksec scan --save`. New `docksec history [TARGET]` command shows the fleet or a per-target trend (grade, risk score, severity counts per run).
- **Drift detection**: consecutive runs of the same target are diffed by finding fingerprint — new findings (including CVEs published against an *unchanged* image) and resolved findings are identified exactly, not heuristically.
- **Continuous monitor** (`docksec watch`, `dss/monitor.py`): rescans a watchlist of images (`docksec-watch.yaml`, bootstrapped by `docksec watch --init`) either as a long-running loop or as a single `--once` sweep designed for cron / systemd timers / Kubernetes CronJobs. `fail_on_new: <SEVERITY>` turns a scheduled sweep into a production gate — exit 1 exactly when deployed risk increased.
- **Webhook alerting**: HTTPS JSON POST per sweep (Slack incoming webhooks, Teams, Discord, or any internal router) with per-target grades, new/resolved findings and a pre-rendered `text` field. `alert_on: new` alerts only on change — no alert fatigue.
- **Web dashboard** (`docksec serve`, `dss/serve.py`): a read-only local web UI over the history — fleet cards with latest grades, per-target risk-score trend, drift since the previous run, findings drill-down with remediation, and run history. Stdlib `http.server`, binds to `127.0.0.1` by default, CSP headers, XSS-safe rendering (`textContent` only).
- 9 new tests (history roundtrip, drift semantics, watch-config validation, monitor sweep + alert-on-change behavior, live dashboard endpoint tests). Total: **57**.

### Notes
- The static self-contained **HTML report** (`-f html`) remains the shareable per-scan artifact; the dashboard is the live, historical view. They complement each other.

## [1.1.0] — 2026-07-24 — AI security copilot

### Added
- Optional AI layer (`dss/ai/`, extra: `pip install 'docksec[ai]'`, key via `ANTHROPIC_API_KEY` env var only):
  - `docksec explain DOCKERFILE` — plain-English risk explanations with fix snippets tailored to the actual file, per finding.
  - `docksec fix DOCKERFILE` — full corrected Dockerfile proposal with `# docksec:` annotations; never overwrites the original.
  - `docksec review PATH` — AI application-security review focused on the OWASP Top 10 (rules `AI-A01`–`AI-A10`, CWE-tagged), emitting standard findings that share scan's report formats, SARIF export and exit codes.
  - `docksec scan --ai-triage` — model-assisted false-positive suppression for MEDIUM/LOW/INFO findings with an auditable justification recorded per suppression; CRITICAL and secret findings are excluded in code.
  - `docksec scan --ai-summary` — executive summary (posture, top risks, remediation roadmap, CIS-theme mapping).
- Prompt-injection hardening: untrusted-content delimiters, strict JSON schema parsing (model output is never executed), fingerprint validation on triage decisions, secrets redacted before any model call.
- 13 new tests against a fully mocked client — no network, no key needed in CI.

## [1.0.0] — 2026-07-23 — Initial release

- Four analyzers: Dockerfile static analysis (26 rules, DF001–DF026), secret detection (20 signatures + Shannon-entropy, SC001–SC020/SC100), built-image configuration audit via docker CLI (IMG001–IMG007), CVE scanning via Trivy (optional).
- Unified severity model, 0–100 risk score, A+–F grade, stable finding fingerprints, config-driven suppressions (`.docksec.yaml`).
- Four reporters: Rich console, JSON, self-contained HTML, SARIF 2.1.0 (GitHub Code Scanning).
- CI-friendly exit codes with `--fail-on` gating; GitHub Actions workflow including a self-scan; multi-stage non-root Dockerfile; 35 tests; ruff (security lints) + mypy.
