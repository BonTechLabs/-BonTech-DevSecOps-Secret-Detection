# BonTech — DevSecOps Secret Detection and Prevention

A hands-on security engineering lab demonstrating credential exposure detection, remediation and automated prevention in a Git development workflow.

## Technical playbook

[Read the complete step-by-step implementation playbook](docs/PLAYBOOK.md), including PowerShell commands, command rationale, troubleshooting, test results and interview questions.

## Overview

Hardcoded API keys, passwords and access tokens can expose cloud and application resources to unauthorized access. This lab applies shift-left security by detecting secrets before they are committed and validating remediation before publication.

**Scope:** A controlled Windows 11 laboratory using only fabricated credentials. No production systems or real credentials were used.

## Architecture

```mermaid
flowchart TD
    A[Developer stages code] --> B[Git pre-commit hook]
    B --> C[Gitleaks scans staged changes]
    C --> D{Scan passed?}
    D -->|Yes| E[Allow local commit]
    D -->|No| F[Block commit and investigate]
    F --> G[Remediate source code]
    G --> A
    E --> H[Validate repository history]
    H --> I[Publish sanitized repository]
```

## Technologies

- Windows 11 and PowerShell
- Visual Studio Code
- Git and GitHub
- Gitleaks

## Implementation

1. Initialized a private local lab repository and committed a fabricated token.
2. Scanned Git history and generated a JSON findings report.
3. Replaced the hardcoded value with a reference to the `BONTECH_API_KEY` environment variable.
4. Rescanned the current application and demonstrated that the original Git history retained the simulated exposure.
5. Implemented a Gitleaks pre-commit hook and verified both clean and vulnerable commit scenarios.
6. Created a separate sanitized repository and validated its current application and history before publication.

## Verified laboratory results

| Test | Observed outcome |
|---|---|
| Initial Git history scan | 1 simulated secret detected |
| Detection rule | `github-pat` |
| Initial affected file | `app/config.js`, line 5 |
| Initial scan duration | 261 ms |
| Current application after remediation | 0 detected leaks |
| Original Git history after remediation | 1 historical finding |
| Clean pre-commit test | Commit accepted |
| Simulated vulnerable pre-commit test | 1 finding; commit blocked, exit code 1 |
| Final sanitized application scan | 0 detected leaks; 27.8 ms |
| Final sanitized history scan | 0 detected leaks; 417 ms |

Results reflect this small controlled lab, not a production performance benchmark or a guarantee that every type of secret is detectable. The original vulnerable history and raw reports were intentionally excluded from the public repository.

## Repository structure

```text
.
├── .gitattributes
├── .githooks/
│   └── pre-commit
├── app/
│   └── config.js
└── README.md
```

## Reproduce the security control

Install Git and Gitleaks, then execute in PowerShell:

```powershell
git clone https://github.com/BonTechLabs/-BonTech-DevSecOps-Secret-Detection.git
cd ./-BonTech-DevSecOps-Secret-Detection
git config core.hooksPath .githooks
git config --get core.hooksPath
gitleaks dir app --verbose --redact=100
gitleaks git . --verbose --redact=100
```

The hook runs Gitleaks against staged changes during a normal commit. It returns the scanner's exit status, allowing clean commits and rejecting detected secrets or scan failures. Git hook configuration is local; each clone must activate it.

## Security principles

- **Detective control:** Identify exposed credentials through automated scanning.
- **Corrective control:** Remove hardcoded values and reference external configuration.
- **Preventive control:** Reject staged changes containing detected secrets.
- **Least privilege:** Perform the lab using standard Windows user permissions.
- **Evidence handling:** Redact findings and exclude sensitive reports from publication.

## Enterprise recommendations and limitations

Local hooks can be bypassed. Enforce complementary server-side push protection and mandatory CI/CD secret scanning with protected branches. Use an approved secrets manager or workload identity for production credentials. Environment variables are a configuration mechanism, not a complete secrets-management solution.

If a real credential is exposed, promptly revoke or rotate it, investigate potential unauthorized use, and coordinate history cleanup where appropriate. Removing a secret from source files alone does not invalidate it or erase prior commits.

CI/CD and server-side enforcement are recommended next steps, not implemented or tested in this lab.

## References

- [Gitleaks documentation](https://github.com/gitleaks/gitleaks)
- [Git hooks documentation](https://git-scm.com/docs/githooks)
- [GitHub secret security](https://docs.github.com/en/code-security/secret-scanning)

## Author

Bonaventure Tamuyeh — [BonTechLabs](https://github.com/BonTechLabs)

Completed December 2026.
