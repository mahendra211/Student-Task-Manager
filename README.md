# 🎓 Student Task Manager

<div align="center">

### Organize Smarter. Study Better. Achieve More.

A modern, lightweight and responsive academic productivity platform
designed to simplify student task management.

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-in_development-orange?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**Academic Project | Version Control | Software Engineering**

[Overview](#-project-overview) •
[Features](#-planned-features) •
[Architecture](#-system-architecture) •
[Installation](#-installation) •
[Roadmap](#-development-roadmap)

</div>

---

## 📖 Project Overview

Student Task Manager is a browser-based productivity application
designed to help students organize academic responsibilities,
manage deadlines, prioritize assignments, and monitor their progress.

Beyond its functional objectives, this project serves as a practical
implementation of modern software development practices using
Git and GitHub.

## 🎯 Project Objectives

- Develop a functional and responsive productivity application.
- Understand distributed version-control systems.
- Implement structured branching and merging strategies.
- Practice professional commit conventions.
- Manage software development through GitHub Issues.
- Implement pull requests and code review workflows.
- Demonstrate continuous integration and deployment.
- Maintain comprehensive technical documentation.

## ⚠️ Problem Statement

Students frequently struggle to manage multiple assignments,
examinations, deadlines, and personal responsibilities.

Traditional task management methods can be inefficient,
unorganized, and difficult to maintain.

This project proposes a centralized, lightweight, and accessible
digital solution for academic task management.

## ✨ Planned Features

| Feature             | Description                          | Status  |
| ------------------- | ------------------------------------ | ------- |
| Task Creation       | Create academic and personal tasks   | Planned |
| Task Editing        | Update existing task information     | Planned |
| Task Deletion       | Remove unnecessary tasks             | Planned |
| Task Completion     | Track completed activities           | Planned |
| Priority Management | Assign low, medium, or high priority | Planned |
| Search and Filter   | Find and organize tasks              | Planned |
| Deadline Tracking   | Monitor assignment deadlines         | Planned |
| Local Storage       | Persist data across browser sessions | Planned |
| Dark Mode           | Switch between visual themes         | Planned |
| Dashboard           | Display productivity statistics      | Planned |
| Responsive Design   | Support desktop and mobile devices   | Planned |

## 🛠️ Technology Stack

| Technology        | Responsibility                           |
| ----------------- | ---------------------------------------- |
| HTML5             | Semantic application structure           |
| CSS3              | Styling, animation and responsive layout |
| JavaScript ES6+   | Application logic and DOM manipulation   |
| Local Storage API | Client-side data persistence             |
| Git               | Distributed version control              |
| GitHub            | Remote repository and collaboration      |
| GitHub Actions    | Planned automated validation             |
| GitHub Pages      | Planned website deployment               |

## 🏗️ System Architecture

The proposed application follows a lightweight client-side
architecture without requiring a dedicated backend server.

```mermaid
flowchart TD
    A[Student / User] --> B[Web Interface]
    B --> C[JavaScript Application Logic]
    C --> D[Task Management Module]
    C --> E[Search and Filter Module]
    C --> F[Theme Management Module]
    C --> G[Statistics Module]
    D <--> H[(Browser Local Storage)]
    F <--> H
    D --> G
    G --> B
```

### Architecture Principles

- Separation of concerns
- Modular application logic
- Responsive interface design
- Client-side data persistence
- Maintainable and reusable code

## 📂 Proposed Project Structure

```text
Student-Task-Manager/
│
├── .github/
│   ├── workflows/
│   │   └── ci.yml
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
│
├── assets/
│   ├── images/
│   └── icons/
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── docs/
│   └── screenshots/
│
├── index.html
├── README.md
├── .gitignore
├── LICENSE
├── CHANGELOG.md
└── CONTRIBUTING.md
```

The directory structure will be implemented incrementally
throughout the development process.

## 🌿 Git Branching Strategy

The project adopts a structured feature-based branching model.

```mermaid
gitGraph
    commit id: "Initial setup"
    branch develop
    checkout develop
    commit id: "Application setup"
    branch feature/task-management
    checkout feature/task-management
    commit id: "Task functionality"
    checkout develop
    merge feature/task-management
    branch feature/dark-mode
    checkout feature/dark-mode
    commit id: "Theme support"
    checkout develop
    merge feature/dark-mode
    checkout main
    merge develop tag: "v1.0.0"
```

The diagram represents the planned workflow rather than
the current repository history.

| Branch      | Purpose                           |
| ----------- | --------------------------------- |
| `main`      | Stable production-ready code      |
| `develop`   | Integration and development       |
| `feature/*` | Individual feature implementation |
| `fix/*`     | Bug fixes and corrections         |
| `docs/*`    | Documentation improvements        |

## 📝 Commit Convention

This project follows the Conventional Commits specification.

```text
<type>(<scope>): <description>
```

### Supported Commit Types

| Type     | Purpose                          |
| -------- | -------------------------------- |
| feat     | Introduce a new feature          |
| fix      | Resolve a bug                    |
| docs     | Update documentation             |
| style    | Improve formatting               |
| refactor | Restructure existing code        |
| test     | Add or modify tests              |
| chore    | Perform maintenance tasks        |
| ci       | Configure continuous integration |
| perf     | Improve application performance  |

### Example Commits

```bash
docs: initialize project documentation
feat(tasks): implement task creation
feat(theme): introduce dark mode
fix(storage): resolve task persistence issue
ci: configure automated validation
```

## 💻 Installation

### Prerequisites

- Git
- Modern web browser
- Visual Studio Code

### Local Setup

After the repository and application have been published:

```bash
git clone <repository-url>
cd Student-Task-Manager
```

Open `index.html` in a modern web browser.

Alternatively, use the Live Server extension in Visual Studio Code.

No external dependencies are currently planned.

## 🔄 Development Workflow

```mermaid
flowchart LR
    A[Create Issue] --> B[Create Feature Branch]
    B --> C[Implement Feature]
    C --> D[Test Changes]
    D --> E[Commit Changes]
    E --> F[Push Branch]
    F --> G[Create Pull Request]
    G --> H[Automated Checks]
    H --> I[Review and Merge]
    I --> J[Deploy]
```

## 📚 Git Operations Covered

| Category           | Operations                    |
| ------------------ | ----------------------------- |
| Configuration      | git config                    |
| Initialization     | git init                      |
| Inspection         | git status, git log           |
| Staging            | git add                       |
| Versioning         | git commit                    |
| Comparison         | git diff                      |
| Branching          | git branch, git switch        |
| Integration        | git merge                     |
| Remote Management  | git remote                    |
| Synchronization    | git push, git pull, git fetch |
| Temporary Storage  | git stash                     |
| Recovery           | git revert, git restore       |
| Release Management | git tag                       |

## 🧪 Testing Strategy

The application will be validated through:

- Functional testing
- User interface testing
- Responsive design testing
- Browser compatibility testing
- Local storage validation
- Automated source code checks
- Regression testing

## 🚀 Continuous Integration and Deployment

GitHub Actions will be configured to perform automated
validation when changes are pushed or pull requests are created.

GitHub Pages will be used to host the stable application.

```mermaid
flowchart LR
    A[Developer] --> B[Git Push]
    B --> C[GitHub Repository]
    C --> D[GitHub Actions]
    D --> E{Validation}
    E -->|Passed| F[Eligible for Deployment]
    E -->|Failed| G[Fix Issues]
    G --> A
    F --> H[GitHub Pages]
```

## 🔐 Security and Privacy

- No sensitive credentials will be committed.
- Environment files will be excluded using `.gitignore`.
- Task information will remain in browser local storage.
- User-generated input will be handled safely.
- No external tracking services are currently planned.

Browser local storage is not encrypted and should not
be used to store sensitive personal information.

## 🗺️ Development Roadmap

### Phase 1 — Project Initialization

- [x] Verify Git installation
- [x] Configure Git username and email
- [x] Initialize local repository
- [ ] Create project documentation
- [ ] Configure .gitignore
- [ ] Create initial commit

### Phase 2 — Application Development

- [ ] Design application interface
- [ ] Implement task management
- [ ] Implement search and filtering
- [ ] Implement local storage
- [ ] Add dark and light themes
- [ ] Implement productivity dashboard

### Phase 3 — Advanced Version Control

- [ ] Create remote GitHub repository
- [ ] Implement feature branches
- [ ] Create GitHub Issues
- [ ] Create pull requests
- [ ] Resolve merge conflicts
- [ ] Demonstrate Git stash
- [ ] Demonstrate Git revert

### Phase 4 — Automation and Deployment

- [ ] Configure GitHub Actions
- [ ] Validate application functionality
- [ ] Create version tag v1.0.0
- [ ] Publish GitHub release
- [ ] Deploy through GitHub Pages

### Phase 5 — Academic Documentation

- [ ] Capture implementation screenshots
- [ ] Document Git commands
- [ ] Record commit history
- [ ] Prepare final laboratory report

## 📸 Project Screenshots

Application screenshots and implementation evidence
will be added after development.

## 📦 Release History

| Version | Description                    | Status      |
| ------- | ------------------------------ | ----------- |
| v0.1.0  | Initial project setup          | In Progress |
| v0.5.0  | Core application functionality | Planned     |
| v0.9.0  | Testing and optimization       | Planned     |
| v1.0.0  | First stable release           | Planned     |

## 🤝 Contributing

Contributions should follow the project's branching strategy,
commit conventions, and coding standards.

All proposed changes should be tested before merging.

Detailed contribution guidelines will be provided in
`CONTRIBUTING.md`.

## 🎓 Academic Information

| Field      | Details               |
| ---------- | --------------------- |
| Student    | Mahendra Bikram Singh |
| Program    | BSc. CSIT             |
| Semester   | 5th Semester          |
| Laboratory | Lab 1                 |
| Topic      | Git and GitHub        |
| Instructor | Sujan Khyaju          |

## 👨‍💻 Developer

**Mahendra Bikram Singh**

Computer Science and Information Technology Student

Interested in software engineering, web development,
version control, and modern technologies.

## 📄 License

A project license will be selected and added before
the first stable release.

## 🙏 Acknowledgements

Special thanks to instructor Sujan Khyaju for providing
the opportunity to explore practical version control
and modern software development workflows.

---

<div align="center">

### Built with Code, Creativity and Continuous Learning

**Student Task Manager — Academic Software Engineering Project**

</div>
