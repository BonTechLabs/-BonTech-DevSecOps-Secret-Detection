# BonTech DevSecOps — Technical Implementation Playbook

**Lab ID:** BT-DEVSECOPS-01  
**Completion:** December 25, 2026  
**Environment:** Windows 11, Windows PowerShell 5.1, Visual Studio Code, Git, Gitleaks, GitHub  
**Scope:** Authorized local laboratory; simulated credentials only.  
**Status:** Core implementation, testing and sanitized GitHub publication completed.

## Contents

1. [Purpose and industry relevance](#1-purpose-and-industry-relevance)
2. [Phase 1 — Install and verify tooling](#2-phase-1--install-and-verify-tooling)
3. [Phase 2 — Simulate credential exposure](#3-phase-2--simulate-credential-exposure)
4. [Phase 3 — Detect and investigate](#4-phase-3--detect-and-investigate)
5. [Phase 4A — Remediate and reassess](#5-phase-4a--remediate-and-reassess)
6. [Phase 4B — Automate prevention](#6-phase-4b--automate-prevention)
7. [Phase 5 — Validate and publish](#7-phase-5--validate-and-publish)
8. [Evidence and results](#8-evidence-and-results)
9. [Troubleshooting](#9-troubleshooting)
10. [Interview and operational reference](#10-interview-and-operational-reference)

## 1. Purpose and industry relevance

Hardcoded credentials can grant unauthorized access to source repositories, cloud workloads and business applications. The goal is to detect these exposures, remediate the source code and prevent unsafe changes from entering version control.

The workflow is applicable to AppSec, DevSecOps, cloud security, IAM, remediation engineering and software supply-chain security. It illustrates detective, corrective and preventive controls and shift-left security.

```mermaid
flowchart TD
    A[Developer creates code] --> B[Stage changes]
    B --> C[Gitleaks pre-commit hook]
    C --> D{Scanner succeeds?}
    D -->|Yes| E[Allow commit]
    D -->|No| F[Reject commit]
    F --> G[Investigate and remediate]
    G --> B
    E --> H[Scan local repository history]
    H --> I[Validate sanitized publication repository]
    I --> J[GitHub]
```

### Safety and evidence conventions

- Use standard PowerShell, not Administrator PowerShell, for this lab.
- Use fabricated credentials only; never create a real token to test detection.
- Keep the original deliberately vulnerable local repository private.
- Do not publish raw reports, authentication screens, recordings that expose credentials, or the original vulnerable commit history.
- The original fake credential is not printed in this public document. An equivalent deterministic test value is assembled from short fragments in Phase 2, preserving reproducibility without publishing a contiguous token-shaped string.
- Commands below reconstruct the supplied terminal evidence and walkthrough. Where a command is an optional recommendation, a correction, a reproducible substitute, or a post-lab step rather than independently screenshot-verified execution, this is noted. This is not a verbatim PowerShell transcript.

## 2. Phase 1 — Install and verify tooling

### 2.1 Open standard Windows PowerShell

Use the Windows Start menu to open PowerShell, or Windows + R, type `powershell` and press Enter. The title bar should not say Administrator.

Check the package manager:

```powershell
winget --version
```

**Why:** Confirms that Windows Package Manager can install the required tooling.

### 2.2 Install Visual Studio Code

```powershell
winget install --id Microsoft.VisualStudioCode -e --source winget
```

**Why:** Provides the graphical editor used to create and remediate JavaScript source files. The package ID selects VS Code; `-e` requests an exact match; `--source winget` selects the package source.

### 2.3 Verify and install Git

```powershell
git --version
winget install --id Git.Git -e --source winget
```

**Why:** Git provides source control, staging, commit history and hooks. The first version check failed because Git was not available in the session.

After installation, close PowerShell and reopen it. Then verify:

```powershell
git --version
code --version
```

**Observed:** Both tools were recognized after the terminal was restarted. The installation reported Git package version 2.56.1.2, with Git subsequently reporting a Windows build.

### 2.4 Install and verify Gitleaks

```powershell
winget install --id Gitleaks.Gitleaks -e --source winget
```

**Why:** Gitleaks is an automated scanner that identifies potential secrets using detection rules, including token patterns and entropy where appropriate.

**Observed troubleshooting:** Running the installation from Administrator PowerShell produced a user-scope permission error. Switching to a standard user PowerShell session resolved the issue according to the user's confirmation.

Close and reopen regular PowerShell, then verify:

```powershell
gitleaks version
```

The user confirmed that all installations and version checks passed. The exact Gitleaks version was not captured in the supplied terminal screenshots.

### 2.5 Optional recording and command history

These were suggested during preparation; execution of the following commands was not verified:

```powershell
winget install --id OBSProject.OBSStudio -e
Start-Transcript -Path "$HOME\BonTech-DevSecOps-Session.txt"
# At the end of the session:
Stop-Transcript
```

**Why:** OBS records desktop activities; PowerShell transcription captures entered commands and displayed output for private review. Pause recording and stop transcription before entering real credentials, then restart if needed.

**Acceptance criteria:** Git, VS Code and Gitleaks execute successfully in the standard user session.

## 3. Phase 2 — Simulate credential exposure

### 3.1 Create the original laboratory directory

```powershell
cd $HOME
mkdir BonTech-DevSecOps-Secret-Detection
cd BonTech-DevSecOps-Secret-Detection
```

**Why:** Establishes an isolated directory within the user's home folder rather than modifying Windows system directories.

### 3.2 Initialize the repository and local identity

```powershell
git init -b main
git config user.name "BonTech Security"
git config user.email "lab@bontech.example"
mkdir app
mkdir evidence
```

| Command | Purpose |
|---|---|
| `git init -b main` | Initializes the repository and names the initial branch main. |
| `git config user.name` | Sets the author name for this local repository. |
| `git config user.email` | Sets a lab-only commit email, not an authentication credential. |
| `mkdir app` | Creates the application directory. |
| `mkdir evidence` | Creates a private findings and evidence directory. |

### 3.3 Open the workspace and create the vulnerable example

```powershell
code .
```

In VS Code, create `app/config.js`. Save with Ctrl + S.

The original file contained an application name, a comment identifying the credential as simulated, and a hardcoded token-shaped value on line 5. The following is a safe equivalent for reproducing the original content locally. Run it from the original lab repository only, before enabling the prevention hook:

```powershell
$demo = 'gh' + 'p_' + 'aB3dE5fG' + '7hJ9kL2m' + 'N4pQ6rS8' + 'tU1vW3xY' + '5zA7'
@(
    ''
    'const appName = "BonTech Application";'
    ''
    '// Simulated credential for security testing only.'
    ('const apiKey = "{0}";' -f $demo)
) | Set-Content -Path app/config.js -Encoding ascii
```

The fragment assembly is a documentation-safe reproduction method; the original file was created manually in VS Code. The generated value is fabricated and provides no access.

**Why:** Intentionally reproduces the insecure practice of embedding a credential in application code.

### 3.4 Stage and commit the simulated vulnerability

```powershell
git add app/config.js
git commit -m "Simulate hardcoded credential exposure"
git log --oneline
git status
```

**Why:** Staging selects the file for the next commit. Committing records the vulnerable example in Git history. The log records the commit ID for investigation. Status confirms the state of the working tree and index.

**Observed:** Root commit `174f668`, branch `main`, working tree clean. A clean working tree is not evidence of security; it only means there were no uncommitted changes at that point.

**Acceptance criteria:** The simulated credential exists in the original local Git history and has not been published.

## 4. Phase 3 — Detect and investigate

### 4.1 Scan Git history

```powershell
gitleaks git . --verbose --redact=100
$LASTEXITCODE
```

| Argument | Why |
|---|---|
| `git` | Scans committed Git history. |
| `.` | Uses the current repository. |
| `--verbose` | Displays detailed findings. |
| `--redact=100` | Masks detected secret values in scanner output. |
| `$LASTEXITCODE` | Displays the native program's exit status; check it immediately following execution. |

**Observed:** 1 commit scanned, approximately 151 bytes, 261 ms, 1 simulated leak found and exit code 1.

The default Gitleaks finding exit code is 1; execution errors can also produce nonzero exit codes, so always interpret the accompanying log. Exit code 0 means the scanner completed without findings under its configured rules.

### 4.2 Generate a JSON findings report

```powershell
gitleaks git . --redact=100 --report-format json --report-path evidence/gitleaks-initial.json
```

**Why:** Generates structured evidence for triage, remediation tracking and audit review. JSON reports can contain contextual information; keep this raw report private regardless of redaction.

### 4.3 Extract non-secret fields for investigation

The initial command entered during the lab was:

```powershell
Get-Content .\evidence\gitleaks-initial.json -Raw | ConvertFrom-Json | Select-Object RuleID, Description, File, StartLine, Commit
```

**Observed:** The selected fields were blank. Windows PowerShell 5.1 can pass the converted JSON array as a single object in this pipeline.

Corrected command, provided during troubleshooting:

```powershell
$findings = Get-Content .\evidence\gitleaks-initial.json -Raw | ConvertFrom-Json
$findings | Select-Object RuleID, Description, File, StartLine, Commit
```

**Why:** Separating JSON parsing and property selection allows the array items to be enumerated without displaying the actual token value. The correction was provided in the walkthrough; a separate output screenshot for it was not supplied.

### 4.4 Investigate the finding

| Attribute | Observed value |
|---|---|
| Rule ID | github-pat |
| File | app/config.js |
| Line | 5 |
| Original commit | 174f668 |
| Author | BonTech Security |
| Entropy | 5.071928 |
| Credential value in scanner output | Redacted |
| Credential validity | Fabricated; no actual access |
| Risk if legitimate | Unauthorized repository access, depending on token permissions |

**Technical interpretation:** Entropy describes the apparent unpredictability of the matched string; it does not prove that a credential is genuine or valid. Rule matches require context and analyst triage.

**Acceptance criteria:** Scanner identifies the intended finding and records the affected file, line, commit and detection rule.

## 5. Phase 4A — Remediate and reassess

### 5.1 Remove the hardcoded value

In VS Code, replace application source with:

```javascript
const appName = "BonTech Application";

const apiKey = process.env.BONTECH_API_KEY;
```

Save the file.

**Why:** The source now references external configuration rather than embedding the secret. In a production environment, use an approved secrets manager or workload identity and avoid exposing secrets through logs, process environments or deployment configuration.

No real environment variable value was required to complete this static-scanning lab.

### 5.2 Scan current application files

```powershell
gitleaks dir app --verbose --redact=100
$LASTEXITCODE
```

**Why:** Scans the current contents of the application directory independently of historical commits.

**Observed:** Approximately 87 bytes scanned in 5.52 ms; 0 leaks; exit code 0.

### 5.3 Commit the remediation

```powershell
git add app/config.js
git commit -m "Remediate hardcoded credential exposure"
```

**Why:** Records the corrective action through version control.

**Observed:** Remediation commit `75895b1`.

### 5.4 Scan Git history again

```powershell
gitleaks git . --verbose --redact=100
```

**Why:** Determines whether the original finding remains in earlier commits after the source code is corrected.

**Observed:** 2 commits scanned, approximately 194 bytes, 274 ms, 1 historical leak found.

**Key lesson:** Removing a credential from its current file does not remove it from Git history or invalidate the credential. For a real exposure, revoke or rotate the credential, assess activity and coordinate history cleanup if appropriate.

**Acceptance criteria:** Current application has no detected secrets; historical exposure remains demonstrable in the private original lab.

## 6. Phase 4B — Automate prevention

### 6.1 Create the versioned Git hook

```powershell
mkdir .githooks
$hook = @'
#!/bin/sh
echo "BonTech: Running automated secret detection..."
exec gitleaks git --pre-commit --staged --redact=100 --verbose
'@

$path = Join-Path (Get-Location).Path ".githooks\pre-commit"

[System.IO.File]::WriteAllText($path, ($hook -replace "`r`n","`n") + "`n")
```

**Why:** A Git pre-commit hook runs automatically before a normal commit is finalized. The shell script calls Gitleaks against staged changes, masks findings and propagates the scanner exit code. The PowerShell file-writing command uses LF line endings for shell compatibility.

| Component | Function |
|---|---|
| `#!/bin/sh` | Selects the shell interpreter used by Git. |
| `echo` | Displays an explicit security-control execution message. |
| `exec` | Replaces the hook process with Gitleaks and propagates its return status. |
| `--pre-commit --staged` | Targets staged changes rather than rescanning all historical commits. |

### 6.2 Activate the hook and verify it

```powershell
git config core.hooksPath .githooks
git config --get core.hooksPath
git add --chmod=+x .githooks/pre-commit
git commit -m "Implement automated secret detection control"
```

**Why:** Sets the directory Git searches for hooks in this repository, verifies that setting, and stages the script with the executable Git file mode. The clean commit serves as the positive control.

**Observed:** Hooks path `.githooks`, executable mode `100755`, 0 findings, commit `bdf6ea7` accepted; scan time 169 ms.

### 6.3 Intentionally attempt an unsafe commit

The actual lab created a one-line JavaScript file containing the same fabricated token using Set-Content. To reproduce that command without publishing a raw token-shaped string in this guide:

```powershell
$demo = 'gh' + 'p_' + 'aB3dE5fG' + '7hJ9kL2m' + 'N4pQ6rS8' + 'tU1vW3xY' + '5zA7'
('const apiKey = "{0}";' -f $demo) | Set-Content app/prevention-test.js
git add app/prevention-test.js
git commit -m "Test automated security prevention"
$LASTEXITCODE
git log --oneline -3
```

**Why:** The negative control verifies that a staged secret is detected automatically, and Git rejects the commit rather than merely logging a warning.

**Observed:** 1 finding, rule github-pat, file app/prevention-test.js, line 1, 182 ms, exit code 1. The latest successful commit remained `bdf6ea7`; the unsafe test commit was absent from the log.

### 6.4 Remove the rejected test file

```powershell
git restore --staged app/prevention-test.js
Remove-Item app/prevention-test.js
gitleaks dir app --verbose --redact=100
```

**Why:** Unstages the rejected file, removes it from disk and verifies the current application is clean under the scanner's rules.

**Observed:** Approximately 87 bytes scanned in 6.98 ms, 0 leaks.

**Acceptance criteria:** Clean commit succeeds; unsafe commit is rejected, verified by exit code and unchanged history; test file is removed.

## 7. Phase 5 — Validate and publish

### 7.1 Enforce portable line endings for hooks

```powershell
Set-Content -Path .gitattributes -Value ".githooks/* text eol=lf" -Encoding ascii
git add .gitattributes
git commit -m "Enforce compatible Git hook line endings"
```

**Why:** Windows Git may otherwise convert LF to CRLF during checkout. Explicit attributes preserve the hook's expected line endings. The original terminal displayed an LF-to-CRLF warning; the final published attributes file was independently verified.

### 7.2 Prepare a fresh publication repository

Run these commands from the original lab repository. If the destination already exists, stop rather than mixing files or history.

```powershell
$publish = "$HOME\BonTech-DevSecOps-Secret-Detection-Publish"
New-Item -ItemType Directory -Path $publish -ErrorAction Stop
Copy-Item app,.githooks,.gitattributes -Destination $publish -Recurse
cd $publish
git init -b main
```

**Why:** Creates a new repository using the remediated source, hook and attributes, without copying the original .git directory or raw evidence report. The original laboratory remains private for future review.

### 7.3 Configure the publication repository

```powershell
git config user.name "BonTech Security"
git config user.email "lab@bontech.example"
git config core.hooksPath .githooks
git config --get core.hooksPath
git add app .gitattributes
git add --chmod=+x .githooks/pre-commit
git commit -m "Secure DevSecOps secret prevention implementation"
```

**Why:** Each repository has independent local configuration. The hook must be activated again; the staged executable mode is preserved in version control. The initial clean commit establishes a new history.

**Observed:** Root commit `3539415`, 3 files committed, 8 insertions, hook ran and found no leaks.

### 7.4 Validate current files and the sanitized history

```powershell
gitleaks dir app --verbose --redact=100
gitleaks git . --verbose --redact=100
git status
```

The final history scan was repeated with:

```powershell
gitleaks git . --redact=100
```

**Why:** Confirms the absence of detected findings in the scoped application and published history before sending the repository to GitHub.

**Observed:** Application scan: 87 bytes in 27.8 ms, 0 leaks. History scan: 1 commit, 235 bytes in 417 ms, 0 leaks. Repeat history scan: 431 ms, 0 leaks. Working tree clean.

### 7.5 Create the remote repository and upload the clean implementation

A new public GitHub repository was created with an initial leading hyphen in its actual name. Use the exact URL below; the original unsafe lab must not be pushed.

```powershell
cd "$HOME\BonTech-DevSecOps-Secret-Detection-Publish"
git remote add origin https://github.com/BonTechLabs/-BonTech-DevSecOps-Secret-Detection.git
git remote -v
git push -u origin main
```

**Why:** Changes into the clean publication repository, establishes its remote, verifies fetch and push addresses, and uploads the local main branch while setting its upstream tracking branch.

**Observed:** Git Credential Manager requested browser authentication. After signing in and authorizing the connection, a repeated push succeeded. A later push reported everything up-to-date.

Do not record or share authentication secrets. If authentication is requested, pause recording and use the normal GitHub sign-in process.

### 7.6 Documentation and synchronization

The first push did not contain a README. The README was subsequently created and verified directly on GitHub, with commit `9b2418f`. The playbook is a subsequent documentation addition.

A local README workflow was suggested but not verified as executed:

```powershell
code .
# After saving README.md in VS Code:
git add README.md
git commit -m "Add professional security implementation documentation"
gitleaks git . --redact=100
```

Because documentation was added remotely, the appropriate post-lab synchronization command is:

```powershell
git pull --ff-only origin main
git status
```

**Why:** Fetches and fast-forwards the local branch to the updated remote without silently creating a merge commit. This post-lab synchronization is recommended; its execution has not been verified.

Optional current validation after synchronization:

```powershell
gitleaks git . --verbose --redact=100
$LASTEXITCODE
```

The verified zero-leak measurements above precede the documentation-only additions. Run this scan to confirm the newly synchronized history under the installed detection rules.

## 8. Evidence and results

| Test / metric | Recorded outcome |
|---|---|
| Initial simulated exposure | 1 finding |
| Initial rule / location | github-pat; app/config.js, line 5 |
| Initial history scan | 1 commit; 261 ms |
| JSON report | Generated in private lab |
| Current remediation scan | 0 leaks; exit 0; 5.52 ms |
| Post-remediation historical scan | 1 finding; 2 commits; 274 ms |
| Clean pre-commit test | Accepted; 0 leaks; 169 ms |
| Unsafe pre-commit test | Rejected; 1 leak; exit 1; 182 ms |
| Cleanup application scan | 0 leaks; 6.98 ms |
| Sanitized application scan | 0 leaks; 27.8 ms |
| Sanitized history scan before documentation | 0 leaks; 417 ms |
| Original lab commits | 174f668, 75895b1, bdf6ea7 |
| Published clean root commit | 3539415 |
| Remote upload | Successful; main tracks origin/main |
| README | Added directly on GitHub and verified |

All measurements are from screenshots and user-confirmed outcomes; times are small-lab execution measurements, not enterprise benchmarks.

## 9. Troubleshooting

| Symptom | Cause / resolution |
|---|---|
| git or code not recognized immediately after install | The existing PowerShell session had not recognized updated PATH entries or the tool was not yet installed. Install the missing tool and reopen PowerShell. |
| Gitleaks installation rejected from Administrator PowerShell | Package operation was associated with user scope. Open regular PowerShell and retry. |
| Entering scanner output as a command | The text Secret: REDACTED is output, not an executable command. It produced CommandNotFoundException and did not invalidate the scan. |
| Selected JSON report fields blank | Parse the JSON into a variable, then enumerate that variable with Select-Object. |
| LF/CRLF warning | Use .gitattributes with LF for Git hook files. |
| Scanner says 0 commits scanned during a pre-commit test | The hook is scanning staged changes rather than existing commits; examine bytes scanned and findings. |
| Hook is present but not running in another clone | Ensure Gitleaks is installed and run git config core.hooksPath .githooks in that clone. |
| Remote push prompts for authentication | Complete normal browser sign-in using Git Credential Manager; pause recording while authenticating. |
| README absent from first push | Documentation was not committed locally. README was subsequently added remotely; pull the update locally. |

## 10. Interview and operational reference

**What is the difference between Git and GitHub?** Git is a distributed version control tool; GitHub hosts repositories and provides collaboration and security features.

**What is shift-left security?** Introducing security checks earlier in the development lifecycle so issues can be discovered before deployment or publication.

**What is secret scanning?** Automated inspection of source, configuration or history to find potential credentials using detection rules and other signals.

**Why scan Git history?** A value removed from the current file can still exist in prior commits and other copies.

**What is a pre-commit hook?** A command or script that Git runs before creating a normal commit; a nonzero result can reject the commit.

**What is the difference between detective, corrective and preventive controls in this lab?** The scanner identifies exposure, the remediation removes it from current code, and the automated hook prevents detected new secrets from being committed.

**What would you do if a real credential was exposed?** Revoke or rotate it, assess access scope, investigate logs for misuse, preserve appropriate private evidence and coordinate removal of exposed history if needed.

**Does this lab enforce CI/CD security or prevent every leak?** No. The local hook can be bypassed, scanners have false positives and false negatives, and this lab did not implement central enforcement. Enterprise environments should additionally require server-side push protection, mandatory CI/CD scanning, protected branches and central secret management.

### Professional recording closing statement

This lab demonstrates how automated credential detection, remediation and preventive security checks can be integrated into a Git-based development workflow. The controls were validated with both positive and negative tests, and a sanitized repository was prepared for public publication.

### References

- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [Git hooks](https://git-scm.com/docs/githooks)
- [GitHub secret security](https://docs.github.com/en/code-security/secret-scanning)
- [GitHub — add a local repository](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)

**Author:** Bonaventure Tamuyeh — BonTechLabs.
