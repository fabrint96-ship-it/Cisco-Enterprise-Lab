# CONTRIBUTING.md

# Contributing

## Purpose

This document defines the contribution process for Cisco Enterprise Lab.

Although the project is currently maintained by a single author, it follows professional software and infrastructure engineering practices. Every change to the repository must be planned, implemented, verified, documented and version controlled.

The purpose of this document is to ensure consistency, maintainability and traceability throughout the project's lifecycle.

---

# Project Philosophy

Cisco Enterprise Lab is developed using an episode-based methodology.

Each episode represents a complete implementation milestone and includes:

1. Objectives
2. Theory
3. Design
4. Implementation
5. Verification
6. Troubleshooting
7. Evidence
8. Documentation
9. Backup
10. Git Commit
11. Validation

No contribution is considered complete until every phase has been successfully finished.

---

# Repository Workflow

The project uses the following Git branching strategy.

| Branch      | Purpose                                        |
| ----------- | ---------------------------------------------- |
| `main`      | Stable production-ready branch                 |
| `develop`   | Main development branch                        |
| `feature/*` | Development of individual features or episodes |
| `release/*` | Release preparation                            |
| `hotfix/*`  | Critical fixes for released versions           |

All development work should begin in a feature branch and follow the project's release workflow.

---

# Contribution Workflow

Every contribution should follow these steps:

1. Understand the objective.
2. Review the existing documentation.
3. Create or update the appropriate feature branch.
4. Implement the required changes.
5. Verify the implementation.
6. Update the documentation.
7. Export configuration backups if required.
8. Commit the changes.
9. Merge into the appropriate branch.
10. Validate the completed work.

---

# Documentation Requirements

Documentation is considered part of every implementation.

Whenever infrastructure changes are introduced, the corresponding documentation must also be updated.

Depending on the nature of the change, this may include:

* Project documentation
* Architecture documentation
* Inventory
* Network documentation
* Security documentation
* Operational procedures
* Laboratory journal
* Changelog

Documentation must always reflect the current state of the laboratory.

---

# Configuration Standards

All device configurations should follow the standards defined in:

* LAB_STANDARDS.md
* NAMING_CONVENTIONS.md
* SECURITY_POLICY.md

Configuration consistency is mandatory throughout the project.

---

# Verification Requirements

Before submitting any contribution, verify that:

* Device configuration is correct.
* Connectivity has been tested where applicable.
* Verification commands have been executed.
* Documentation has been updated.
* Required backups have been created.

Changes that have not been verified must not be considered complete.

---

# Backup Requirements

Configuration backups are required:

* Before significant configuration changes.
* At the end of every completed episode.
* Before factory reset procedures.
* Before software upgrades.

Backup files shall be stored in the appropriate device directory under the `backups/` folder.

---

# Commit Message Guidelines

Commit messages should be concise, descriptive and follow a consistent format.

Examples:

```text
EP-01: Configure base settings on all devices
```

```text
EP-03: Implement VLAN configuration
```

```text
EP-05: Configure OSPF between R1 and R2
```

```text
Docs: Update network topology documentation
```

Avoid generic commit messages such as:

* Update
* Fix
* Changes
* Test

---

# Pull Requests

If collaboration is introduced in the future, every Pull Request should include:

* Purpose of the change.
* Summary of implemented modifications.
* Devices affected.
* Verification performed.
* Documentation updated.
* Backup status.

Only validated Pull Requests should be merged.

---

# Coding and Documentation Style

Documentation should:

* Be written in English.
* Use Markdown.
* Follow the project documentation standard.
* Be technically accurate.
* Be concise and easy to maintain.

Configuration examples should:

* Preserve Cisco IOS formatting.
* Clearly identify the target device.
* Include explanations when appropriate.

---

# Repository Organization

Contributors should not:

* Rename project directories without justification.
* Remove historical documentation.
* Delete backup files unless obsolete.
* Commit temporary or generated files.
* Introduce undocumented changes.

Repository organization should always remain consistent with the project architecture.

---

# Quality Standards

Every completed contribution should satisfy the following requirements:

* Objective completed.
* Configuration verified.
* Documentation updated.
* Backup created when required.
* Evidence collected.
* Git history maintained.
* Repository remains organized.

---

# Future Contributors

Although Cisco Enterprise Lab is currently a personal project, its documentation and workflow have been designed so that additional contributors can participate in the future without changing the project structure.

Every contributor is expected to follow the standards defined throughout this repository.

---

# References

* README.md
* PROJECT_VISION.md
* PRODUCT_PRINCIPLES.md
* LAB_STANDARDS.md
* DOCUMENTATION_STANDARD.md
* GIT_WORKFLOW.md

---

# Change History

| Version | Date    | Description                                               |
| ------- | ------- | --------------------------------------------------------- |
| v0.1.0  | 2026-08 | Initial contribution guidelines for Cisco Enterprise Lab. |
