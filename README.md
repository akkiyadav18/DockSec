# DockSec — Docker Container Security Scanner

**DockSec** is a production-grade security scanner for Docker containers. It audits your Dockerfiles, your source tree, and your built images — catching root-user containers, hardcoded credentials, supply-chain risks, dangerous build patterns, and known CVEs *before* they reach production.

```
╭──────────────────────────────────────────────────────╮
│ DockSec Security Report                              │
│ Target: examples/vulnerable.Dockerfile  (dockerfile) │
╰──────────────────────────────────────────────────────╯
  CRITICAL    HIGH    MEDIUM    LOW    INFO     RISK     GRADE
     5         3        3        2      4      85/100      F
```

## Why DockSec

Containers ship to production thousands of times a day, and most container breaches trace back to a handful of preventable mistakes: images running as root, secrets baked into layers, `curl | sh` supply-chain holes, and unpatched base images. DockSec turns those mistakes into failed CI builds instead of incident reports.

- **Shift-left security** — findings appear at build time, when a fix is a one-line Dockerfile change instead of an emergency rotation and redeploy.
- **Four analyzers, one report** — Dockerfile static analysis (26 rules), secret detection (20+ credential signatures plus entropy analysis), built-image configuration audit, and CVE scanning via Trivy — all normalized into a single severity model with a 0–100 risk score and an A+–F grade.
- **CI-native** — deterministic exit codes, a `--fail-on` severity gate, SARIF output that appears directly in GitHub Code Scanning, and stable finding fingerprints for reviewed suppressions.
- **Safe by design** — every secret it finds is redacted before it is stored in any report, so the report never re-leaks the credential it discovered.
- **Continuous, not just point-in-time** — `docksec watch` rescans the images already in your production registry on a schedule, detects drift (a CVE published overnight against an unchanged image shows up as a NEW finding), stores full scan history in SQLite, and alerts a webhook (Slack/Teams/Discord/anything) only when something changed.
- **Web results** — a shareable self-contained HTML report per scan (`-f html`), plus a live local web dashboard (`docksec serve`) with fleet grades, risk trends, drift and findings drill-down.
- **AI security copilot (optional)** — with an Anthropic API key, DockSec explains findings in plain English, proposes a corrected Dockerfile, reviews application code against the OWASP Top 10, triages false positives with auditable justifications, and writes executive summaries. All AI features are strictly opt-in; the scanner is fully functional offline.

## Installation

Requires Python 3.10+.

```bash
# From the project root
pip install .

# With image analysis and dev tooling
pip install ".[docker,dev]"
```

Optional companions:

- **Docker** — needed only for scanning *built images* (`docksec scan myimage:tag`).
- **[Trivy](https://trivy.dev)** — needed only for CVE detection on images. If absent, DockSec degrades gracefully and notes the skipped scan.

Or run DockSec itself as a container:

```bash
docker build -t docksec .
docker run --rm -v "$PWD":/scan docksec scan /scan/Dockerfile
```

## Quick start

```bash
# Scan a Dockerfile
docksec scan ./Dockerfile

# Scan an entire project directory (all Dockerfiles + secret sweep of sources)
docksec scan ./my-project

# Scan a built image: config audit + secret-in-history check + CVE scan
docksec scan myapp:1.4.2

# CI gate: fail the build on CRITICAL findings, emit SARIF for code scanning
docksec scan Dockerfile --fail-on CRITICAL -f console -f sarif -o docksec.sarif

# Shareable single-file HTML report
docksec scan ./Dockerfile -f html -o report.html

# See every built-in rule
docksec list-rules

# Record scans into history, then browse them in the web dashboard
docksec scan myapp:1.4.2 --save
docksec serve                       # → http://127.0.0.1:8321

# Continuously rescan production images (drift detection + webhook alerts)
docksec watch --init                # writes docksec-watch.yaml — add your images
docksec watch --once                # single sweep for cron / K8s CronJobs
```

Exit codes: `0` clean (below threshold) · `1` findings at/above `--fail-on` · `2` scan error.

## What it detects

| Category | Rules | Examples |
|---|---|---|
| Dockerfile misconfiguration | DF001–DF026 | running as root, `:latest` base, `curl \| sh`, `ADD` from URLs, `chmod 777`, sensitive `COPY`, disabled TLS verification |
| Secrets | SC001–SC020, SC100 | AWS/GitHub/Stripe/Slack/OpenAI keys, private key blocks, JWTs, connection strings, high-entropy generic credentials |
| Image configuration | IMG001–IMG007 | root user in image config, secrets in ENV or image history, `docker.sock` volumes, SSH exposure, missing healthcheck |
| Vulnerabilities | CVE-* | known CVEs in OS packages and language dependencies (via Trivy) |
| Application code (AI) | AI-A01–AI-A10 | OWASP Top 10 issues — injection, broken access control, SSRF, crypto failures — found by AI review of your source code |

## AI security copilot (optional)

Enable with `pip install 'docksec[ai]'` and `export ANTHROPIC_API_KEY=...` — the key is read from the environment only and never stored or logged.

```bash
# Explain every finding in plain English, with a fix tailored to YOUR Dockerfile
docksec explain Dockerfile

# Propose a fully corrected Dockerfile (never overwrites the original)
docksec fix Dockerfile -o Dockerfile.fixed

# AI application-security review (OWASP Top 10) — same formats & exit codes as scan
docksec review src/ --fail-on HIGH -f sarif -o review

# Smarter CI: AI-triage suppresses likely false positives with an auditable
# justification per suppression; --ai-summary appends an executive narrative
docksec scan . --ai-triage --ai-summary
```

Prompt-injection hardening is built in: scanned file content is wrapped in explicit untrusted-data delimiters, model output is parsed as strict JSON and never executed, CRITICAL and secret findings are never eligible for AI triage, and every AI suppression is recorded in the report for audit.

## Configuration

Drop a `.docksec.yaml` in your repo root (see the annotated example in this repository):

```yaml
fail_on: HIGH
ignore_rules:
  - DF016            # healthchecks handled by Kubernetes probes
ignore_fingerprints:
  - 3fa9c1d2e07b55aa # accepted risk, ticket SEC-142
enable_cve_scan: true
```

CLI flags override the config file; the config file overrides defaults.

## CI/CD integration

A ready-to-use GitHub Actions workflow ships in `.github/workflows/ci.yml`, including a self-scan job that uploads SARIF to GitHub Code Scanning. The same pattern works in GitLab CI, Jenkins, or any runner:

```bash
docksec scan Dockerfile --fail-on HIGH -f sarif -o docksec.sarif
```

## Documentation

- **[User Guide](docs/USER_GUIDE.md)** — full usage manual, benefits, tech stack, rule reference, CI recipes, troubleshooting.
- **[Architecture](docs/ARCHITECTURE.md)** — internal design, data flow, and how to add your own rules.

## Development

```bash
make dev        # editable install with dev tools
make test       # 35-test suite
make cov        # coverage report
make lint       # ruff (security lints enabled)
make demo       # scan the intentionally vulnerable example
```

## Tech stack

Python 3.10+ · Click (CLI) · Rich (terminal UI) · Jinja2 (HTML reports, autoescaped) · PyYAML (config) · Trivy (CVE engine, optional) · SQLite (scan history) · stdlib http.server (web dashboard) · Anthropic Claude API (AI copilot, optional) · pytest / ruff / mypy (quality gates) · GitHub Actions (CI) · packaged with `pyproject.toml`, distributed as a wheel or a container.

## License

MIT — see [LICENSE](LICENSE).
