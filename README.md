# ThreatLens: AI-Code Security Platform

> A **Software Engineering team project** (UCS503P, Thapar Institute of Engineering and Technology, Patiala, 2026–27 odd semester), built by a team of three.

AI coding assistants write code fast, but that code often ships with hardcoded API keys, outdated vulnerable packages and unsafe patterns like SQL injection. ThreatLens catches these problems **before the code is merged**: it runs three well-known security scanners together and turns their output into **one clean, de-duplicated report** with plain-language explanations and fixes.

It works in three places:

- **Command line**: `threatlens ./my-project` scans a local folder, and `threatlens --github owner/repo` scans a GitHub repo or branch without cloning it yourself.
- **VS Code**: findings show up in the Problems panel and a sidebar, with quick fixes. Published on the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=QuantumWizardz.threatlens-vscode).
- **Pull requests**: a GitHub Actions gate scans every PR, posts a single summary comment, and fails the check on HIGH or CRITICAL findings.

## Team

| Member | Main contribution |
|---|---|
| **Yashti Mittal** | GitHub integration: login, repository and branch selection, secure shallow cloning, guaranteed clean-up and the GitHub scan pipeline (Stage 4). Merged all stages into `master`. Full code review and fixes: fail-closed scans, webhook security and fork handling, PR comment size limits, safer clean-up, reliable Gitleaks errors, per-file OSV findings. Project documentation. |
| **Vidhi Saxena** | Tool setup and verification, scanner wrappers, `SecurityEngine` and the combined scanning flow (Stages 1–2), VS Code GitHub sign-in for remote scans, testing of the PR comment flow and webhook payloads. |
| **Rajat Verma** | Severity classification, plain-language explanations and reporting (Stage 3), the VS Code extension, the GitHub Actions PR gate, sticky PR comment and webhook server (Stage 5), plus packaging, the scanner installer, the CI matrix and the Marketplace release (Stage 6). |

Faculty advisor: **Paramveer Sidhu**, CSED, TIET. The original team repository is [QuantumWizardz/UCS503P_202627_ThreatLens](https://github.com/QuantumWizardz/UCS503P_202627_ThreatLens). This repository is a copy that keeps its full commit history.

## How it works

```
 your code / GitHub repo / pull request
                 │
     ┌───────────┼───────────┐
  Gitleaks   OSV-Scanner   Semgrep
  (secrets)  (vulnerable   (insecure
             dependencies)  code patterns)
     └───────────┼───────────┘
                 ▼
          SecurityEngine
   common Finding format → severity (CRITICAL…INFO)
   → two-tier de-duplication → sorted results
                 ▼
   terminal summary · HTML report · JSON · PR comment · VS Code
```

| Tool | What it finds |
|---|---|
| **Gitleaks** | Hardcoded secrets: API keys, tokens, passwords |
| **OSV-Scanner** | Dependencies with known CVEs (`requirements.txt`, `package-lock.json`, …) |
| **Semgrep** | Insecure code: SQL injection, command injection, unsafe deserialization, … |

**Design choices:**

- **Fail closed.** If a scanner crashes or is missing, the scan is marked incomplete and exits with code `2`, rather than reporting "no issues".
- **Secrets are redacted** in every report.
- **GitHub tokens never touch the command line or disk.** They are passed via an HTTP header in environment variables. Clones are shallow, size-limited (500 MB) and always deleted afterwards.
- **The webhook** checks HMAC signatures, replies `202` immediately and scans in the background.
- **Downloaded scanner binaries** are verified by SHA-256.

## Quick start

```bash
pip install git+https://github.com/QuantumWizardz/UCS503P_202627_ThreatLens.git@cli-v0.1.0
threatlens install-tools        # downloads Gitleaks + OSV-Scanner (checksum-verified)
threatlens doctor               # checks all three scanners are found

threatlens ./some-project       # scan a folder → HTML report
threatlens --github owner/repo  # scan a GitHub repo (needs GITHUB_TOKEN)
threatlens ./some-project --json
```

Exit codes: `0` clean · `1` HIGH/CRITICAL found · `2` scan could not complete.

Try it on the bundled, **deliberately vulnerable** demo project (all secrets in it are fake):

```bash
threatlens "project a/test-repo"
```

Full CLI, CI and webhook docs: [`project a/README.md`](project%20a/README.md).

### Development

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest -q
```

## Tech stack

Python 3.10+ (CLI, engine, Flask webhook) · TypeScript (VS Code extension) · GitHub Actions (CI on Windows/macOS/Linux, PR gate) · PyGithub · Gitleaks · OSV-Scanner · Semgrep · LaTeX + UML (reports)

## Repository layout

| Path | Contents |
|---|---|
| `project a/src/threatlens/` | The Python package: engine, CLI, scanners, reports, GitHub integration |
| `project a/tests/` | Automated tests |
| `project a/test-repo/` | Deliberately vulnerable demo project (fake secrets, old packages) |
| `vscode-extension/` | VS Code extension source |
| `.github/workflows/` | CI matrix, PR security gate, PyPI publish workflow |
| `project-proposal/`, `project-report-prototype-stage/`, `project-report-final/` | Course reports with UML diagrams (LaTeX) |
| `journals/` | Weekly journals of each team member |

## Software engineering process

The project followed the course's SE lifecycle: proposal and requirements (functional and non-functional), UML design (use case, class, sequence, activity, component and deployment diagrams), staged development in six stages over about 19 phases, a mid-semester prototype evaluation, testing, and a final release. The reports and weekly journals in this repo document each step.

**Not built yet (future work):** numeric security score, prompt-to-fix for AI assistants, publishing to PyPI, and Modules 3 and 4 (prompt hardening and scheduled deep scans).

## License

MIT. See [LICENSE](LICENSE). Built on the UCS503P project template by Raghav B. Venkataramaiyer.
