# VERSIONING.md

# Versioning

## Purpose

This document defines the versioning strategy used throughout Cisco Enterprise Lab.

The objective is to provide a clear, predictable and consistent method for versioning the project, its releases and all major development milestones.

Versioning ensures traceability, simplifies project management and allows every implementation stage to be identified and reproduced.

---

# Versioning Strategy

Cisco Enterprise Lab follows **Semantic Versioning (SemVer)**.

Format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
v1.2.3
```

---

# Version Components

## MAJOR

The **MAJOR** version changes when incompatible architectural or structural modifications are introduced.

Typical examples include:

* Major redesign of the laboratory architecture.
* Repository reorganization affecting compatibility.
* Complete replacement of the networking design.
* Significant infrastructure changes.

Examples:

```text
v1.0.0
v2.0.0
```

---

## MINOR

The **MINOR** version increases whenever new functionality or a new project milestone is completed while maintaining compatibility with previous releases.

In Cisco Enterprise Lab, every major implementation stage corresponds to a new MINOR release.

Examples:

```text
v0.2.0
v0.3.0
v0.4.0
```

---

## PATCH

The **PATCH** version is used for corrections that do not introduce new functionality.

Examples include:

* Documentation improvements.
* Typographical corrections.
* Diagram updates.
* Small configuration fixes.
* Repository maintenance.

Examples:

```text
v0.2.1
v0.2.2
v0.3.5
```

---

# Current Release Plan

| Release | Name                       | Status      |
| ------- | -------------------------- | ----------- |
| v0.1.0  | Foundation                 | In Progress |
| v0.2.0  | Base Configuration         | Planned     |
| v0.3.0  | Enterprise Switching       | Planned     |
| v0.4.0  | Enterprise Routing         | Planned     |
| v0.5.0  | Enterprise Services        | Planned     |
| v0.6.0  | Enterprise Security        | Planned     |
| v0.7.0  | Enterprise Troubleshooting | Planned     |
| v1.0.0  | Enterprise Laboratory      | Planned     |

---

# Episode Numbering

Development is organized into Episodes (EP).

Each episode represents a complete implementation milestone.

Format:

```text
EP-00
EP-01
EP-02
...
EP-09
```

Episode numbers are permanent and are never reused.

---

# Release Rules

A release is considered complete only when all of the following conditions have been satisfied:

* All planned objectives have been implemented.
* Configuration has been verified.
* Troubleshooting has been completed.
* Documentation has been updated.
* Configuration backups have been generated.
* Evidence has been collected.
* Git history has been updated.
* Final validation has been successfully completed.

---

# Patch Releases

Patch releases are intended exclusively for maintenance.

Typical patch updates include:

* Documentation corrections.
* Configuration refinements.
* Inventory updates.
* Diagram improvements.
* Repository cleanup.

Patch releases shall not introduce new laboratory functionality.

---

# Git Tags

Every official release should be identified using a Git tag.

Examples:

```text
v0.1.0
v0.2.0
v0.3.0
v1.0.0
```

Tags provide permanent reference points for reproducing previous project states.

---

# Branch Relationship

The versioning strategy aligns with the Git workflow.

| Branch    | Version State                                  |
| --------- | ---------------------------------------------- |
| main      | Latest stable release                          |
| develop   | Next planned release                           |
| feature/* | Development of individual features or episodes |
| release/* | Release preparation                            |
| hotfix/*  | Critical corrections to stable releases        |

---

# Documentation Versioning

Documentation evolves together with the project.

Every significant documentation update shall:

* Preserve consistency with the implemented infrastructure.
* Update the corresponding Change History section.
* Be committed together with related configuration changes whenever applicable.

---

# Configuration Versioning

Configuration files exported from Cisco devices are versioned together with the project.

Each episode stores its own configuration snapshot.

Example:

```text
configs/
└── R1/
    ├── EP-01/
    │   ├── running-config.txt
    │   └── startup-config.txt
    ├── EP-02/
    └── ...
```

This approach provides complete traceability of infrastructure evolution.

---

# Version Lifecycle

Every release follows the same lifecycle:

```text
Planning
    ↓
Implementation
    ↓
Verification
    ↓
Troubleshooting
    ↓
Documentation
    ↓
Backup
    ↓
Validation
    ↓
Git Tag
    ↓
Release
```

---

# Versioning Principles

The project follows these principles:

* Use Semantic Versioning consistently.
* Maintain backward compatibility whenever possible.
* Version infrastructure, documentation and configurations together.
* Keep release history traceable.
* Never modify released versions without incrementing the appropriate version number.

---

# References

* Semantic Versioning Specification 2.0.0
* Git Documentation
* GitHub Documentation

---

# Change History

| Version | Date    | Description                  |
| ------- | ------- | ---------------------------- |
| v0.1.0  | 2026-08 | Initial versioning strategy. |
