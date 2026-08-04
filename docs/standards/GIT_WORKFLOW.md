# GIT_WORKFLOW.md

# Git Workflow

## Purpose

This document defines the Git workflow used throughout Cisco Enterprise Lab.

Its objective is to ensure that every infrastructure change, configuration update and documentation improvement is tracked consistently, making the project reproducible, maintainable and easy to collaborate on.

---

# Workflow Overview

Cisco Enterprise Lab follows a simplified Git Flow model.

The project uses long-lived branches for stable and development work, while feature, release and hotfix branches are created temporarily when required.

```text
main
  │
  ├─────────────── Stable Releases
  │
develop
  │
  ├── feature/ep-00-foundation
  ├── feature/ep-01-base-configuration
  ├── feature/ep-02-management
  ├── feature/...
  │
release/v0.x.x
  │
hotfix/<name>
```

---

# Branch Strategy

## main

The **main** branch contains only stable and validated releases.

Rules:

* Always deployable.
* Protected branch.
* No direct development.
* Only receives validated releases or hotfixes.

---

## develop

The **develop** branch is the primary development branch.

Rules:

* Receives completed feature branches.
* Represents the next planned release.
* Must remain stable enough for testing.

---

## feature/*

Feature branches are used to develop individual episodes or isolated improvements.

Naming convention:

```text
feature/ep-00-foundation
feature/ep-01-base-configuration
feature/ep-03-switching
feature/ospf-lab
feature/documentation-update
```

Rules:

* Created from `develop`.
* Focus on a single objective.
* Deleted after merging.

---

## release/*

Release branches prepare a new project version.

Naming convention:

```text
release/v0.2.0
release/v0.3.0
release/v1.0.0
```

Purpose:

* Final validation.
* Documentation review.
* Bug fixes.
* Release preparation.

After approval:

* Merge into `main`.
* Merge back into `develop`.

---

## hotfix/*

Hotfix branches correct critical problems discovered after a release.

Naming convention:

```text
hotfix/backup-policy
hotfix/security-fix
hotfix/documentation
```

Rules:

* Created from `main`.
* Merged into both `main` and `develop`.

---

# Episode Development Workflow

Every episode follows the same lifecycle.

## Step 1 — Synchronize Repository

```bash
git checkout develop
git pull origin develop
```

---

## Step 2 — Create Feature Branch

Example:

```bash
git checkout -b feature/ep-03-switching
```

---

## Step 3 — Implement Changes

Typical activities include:

* Configure Cisco devices.
* Update documentation.
* Export configurations.
* Create diagrams.
* Capture evidence.

---

## Step 4 — Verify

Before committing:

* Verify configurations.
* Validate connectivity.
* Review documentation.
* Confirm backups.

---

## Step 5 — Review Repository Status

```bash
git status
```

Resolve any unexpected or temporary files before continuing.

---

## Step 6 — Stage Changes

Stage the required files.

```bash
git add .
```

Alternatively, stage specific files when appropriate.

---

## Step 7 — Commit

Commit messages should be short, descriptive and written in the imperative mood.

Examples:

```text
EP-00: Complete Foundation documentation

EP-01: Configure base settings on all devices

EP-02: Configure management network

EP-03: Implement VLANs and trunk links

EP-05: Configure OSPF between R1 and R2
```

Commit example:

```bash
git commit -m "EP-01: Configure base settings on all devices"
```

---

## Step 8 — Push Feature Branch

```bash
git push origin feature/ep-03-switching
```

---

## Step 9 — Merge into develop

After validation:

```bash
git checkout develop
git merge feature/ep-03-switching
```

Push the updated branch:

```bash
git push origin develop
```

---

## Step 10 — Delete Feature Branch

Local:

```bash
git branch -d feature/ep-03-switching
```

Remote:

```bash
git push origin --delete feature/ep-03-switching
```

---

# Release Workflow

When all planned episodes for a release are complete:

Create the release branch:

```bash
git checkout develop
git checkout -b release/v0.3.0
```

Perform:

* Final testing.
* Documentation review.
* Backup verification.
* Version updates.

Merge into `main`:

```bash
git checkout main
git merge release/v0.3.0
git push origin main
```

Merge back into `develop`:

```bash
git checkout develop
git merge release/v0.3.0
git push origin develop
```

Delete the release branch.

---

# Repository Rules

The following rules apply throughout the project:

* Every episode must end with a commit.
* Documentation and implementation must always remain synchronized.
* Configuration backups must be exported before major changes.
* Validation must be completed before merging.
* Experimental work should remain inside feature branches.
* Never rewrite published Git history unless absolutely necessary.

---

# Commit Message Convention

Recommended format:

```text
EP-XX: Short description
```

Examples:

```text
EP-00: Complete Foundation documentation
EP-01: Configure SSH and local authentication
EP-02: Configure management VLAN
EP-03: Configure EtherChannel
EP-04: Configure Router-on-a-Stick
EP-05: Implement OSPF
EP-06: Configure NTP and Syslog
EP-07: Configure Port Security
EP-08: Complete troubleshooting scenarios
EP-09: Final enterprise deployment
```

For maintenance tasks:

```text
Docs: Update architecture documentation
Fix: Correct IP addressing plan
Chore: Reorganize repository structure
```

---

# Pull Request Guidelines

Each Pull Request should include:

* Objective.
* Summary of changes.
* Devices affected.
* Documentation updated.
* Verification completed.
* Related episode.

---

# Version Tags

Stable releases should be tagged.

Examples:

```text
v0.1.0
v0.2.0
v0.3.0
v1.0.0
```

Tags must always reference commits on the `main` branch.

---

# Best Practices

* Commit frequently with meaningful changes.
* Keep commits focused on a single logical task.
* Validate configurations before committing.
* Update documentation together with implementation.
* Keep the repository clean and organized.
* Review changes before pushing.
* Protect the `main` branch from direct development.

---

# Change History

| Version | Date    | Description                      |
| ------- | ------- | -------------------------------- |
| v0.1.0  | 2026-08 | Initial Git workflow definition. |
