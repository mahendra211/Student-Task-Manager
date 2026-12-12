# 📘 Git & GitHub — Practical Command Reference

<div align="center">

### Version Control | Repository Management | Professional Workflow

![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)
![PowerShell](https://img.shields.io/badge/PowerShell-Terminal-5391FE?style=for-the-badge&logo=powershell)
![Lab](https://img.shields.io/badge/Lab-01-success?style=for-the-badge)

**Prepared by Mahendra Bikram Singh**

BSc. CSIT | 5th Semester

</div>

---

## 🎯 Objective

To demonstrate practical knowledge of Git and GitHub through
repository initialization, file tracking, staging, committing,
remote repository management and project synchronization.

## 🔄 Git Workflow

```mermaid
flowchart LR
    A[Working Directory] -->|git add| B[Staging Area]
    B -->|git commit| C[Local Repository]
    C -->|git push| D[GitHub Repository]
    D -->|git pull| C
```

---

## 01. Git Installation Verification

```powershell
git --version
```

Displays the installed Git version.

**Installed version:** 2.56.1.windows.1

## 02. Git User Configuration

```powershell
git config --global user.name
git config --global user.email
```

Verifies the configured Git user identity.

**Configured username:** Mahendra Bikram Singh

## 03. Repository Initialization

```powershell
git init -b main
```

Initializes a local Git repository with `main` as its
initial branch.

## 04. Repository Status

```powershell
git status
git status --short
```

Displays the current state of the working directory
and staging area.

| Symbol | Meaning        |
| ------ | -------------- |
| ??     | Untracked file |
| A      | Added file     |
| M      | Modified file  |
| D      | Deleted file   |
| R      | Renamed file   |

## 05. Project Documentation

```powershell
New-Item -ItemType File -Path README.md
code README.md
```

Creates and opens the project documentation file.

## 06. Repository Protection

```powershell
New-Item -ItemType File -Path .gitignore
code .gitignore
```

Creates repository ignore rules to exclude unnecessary
files and reduce accidental exposure of sensitive data.

### Ignore Rule Validation

```powershell
git check-ignore -v .env node_modules/example.js debug.log
```

Identifies the ignore rules matching the specified paths.

## 07. File Staging

```powershell
git add README.md .gitignore
```

Adds selected project files to the Git staging area.

## 08. Staged Change Inspection

```powershell
git diff --cached
git diff --cached --stat
git diff --cached --check
git diff --cached --name-status
```

| Command Option | Purpose                            |
| -------------- | ---------------------------------- |
| --cached       | Inspect staged changes             |
| --stat         | Display change statistics          |
| --check        | Detect whitespace errors           |
| --name-status  | Display filenames and change types |

## 09. Initial Commit

```powershell
git commit -m "docs: initialize project documentation and repository configuration"
```

Records staged changes permanently in the local
repository history.

## 10. Commit History

```powershell
git log
git log --oneline
git log --graph --oneline --decorate --all
```

Displays repository history, commit identifiers
and branch references.

## 11. Commit Inspection

```powershell
git show --stat HEAD
```

Displays information about the latest commit,
including its author, date and file statistics.

## 12. Remote Repository Configuration

```powershell
git remote add origin https://github.com/mahendra211/Student-Task-Manager.git
```

Connects the local repository to the remote GitHub repository.

## 13. Remote Verification

```powershell
git remote -v
```

Displays the configured fetch and push URLs.

## 14. Push to GitHub

```powershell
git push -u origin main
```

Uploads local commits to GitHub and establishes
upstream branch tracking.

## 15. Repository Verification

```powershell
git rev-parse --show-toplevel
git branch --show-current
Get-ChildItem -Force
git status
```

Verifies the local repository location, current branch,
project files and synchronization status.

## 16. Commit Count

```powershell
git rev-list --count HEAD
```

Displays the total number of commits reachable from HEAD.

---

## 📊 Git Command Classification

| Category                | Commands                      |
| ----------------------- | ----------------------------- |
| Configuration           | git config                    |
| Initialization          | git init                      |
| Inspection              | git status, git log, git show |
| Tracking                | git add                       |
| Version Control         | git commit                    |
| Change Analysis         | git diff                      |
| Ignore Validation       | git check-ignore              |
| Remote Management       | git remote                    |
| Synchronization         | git push                      |
| Repository Verification | git rev-parse                 |
| Branch Inspection       | git branch                    |

## 🛡️ Best Practices

- Use descriptive commit messages.
- Review staged changes before committing.
- Never commit passwords or private credentials.
- Maintain appropriate .gitignore rules.
- Keep project documentation updated.
- Verify repository synchronization after pushing.
- Preserve meaningful commit history.

## 📝 Conventional Commit Standards

| Prefix    | Purpose                |
| --------- | ---------------------- |
| docs:     | Documentation changes  |
| feat:     | New features           |
| fix:      | Bug fixes              |
| style:    | Formatting changes     |
| refactor: | Code restructuring     |
| test:     | Testing changes        |
| chore:    | Maintenance            |
| ci:       | Continuous integration |

## 🔗 Repository Information

| Property       | Details              |
| -------------- | -------------------- |
| Repository     | Student-Task-Manager |
| Owner          | mahendra211          |
| Default Branch | main                 |
| Visibility     | Public               |
| Remote Name    | origin               |

[View GitHub Repository](https://github.com/mahendra211/Student-Task-Manager)

## 🎓 Learning Outcomes

- Understanding distributed version control.
- Configuring and initializing Git repositories.
- Managing tracked and untracked files.
- Inspecting staged changes.
- Creating meaningful commits.
- Reviewing repository history.
- Connecting local and remote repositories.
- Publishing project files to GitHub.

## 👨‍💻 Academic Information

| Field      | Details               |
| ---------- | --------------------- |
| Student    | Mahendra Bikram Singh |
| Program    | BSc. CSIT             |
| Semester   | 5th Semester          |
| Laboratory | Lab 1                 |
| Topic      | Git and GitHub        |
| Instructor | Sujan Khyaju          |

---

<div align="center">

### Learn. Track. Commit. Push. Repeat.

**Git & GitHub — Practical Laboratory Documentation**

</div>
