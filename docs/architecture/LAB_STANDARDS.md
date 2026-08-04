# LAB_STANDARDS.md

# Laboratory Standards

## Purpose

This document defines the technical, operational and documentation standards that govern Cisco Enterprise Lab.

These standards establish a consistent way of designing, implementing, documenting, validating and maintaining the laboratory throughout its entire lifecycle.

Every episode, configuration, document and infrastructure change must comply with the standards defined in this document.

---

# Scope

These standards apply to:

* All Cisco routers
* All Cisco switches
* The management workstation
* Network documentation
* Configuration management
* Git repositories
* Laboratory procedures
* Future hardware and technologies incorporated into the project

---

# General Standards

## Enterprise Mindset

The laboratory shall be treated as a production-quality enterprise infrastructure, even though it is intended for education and experimentation.

Every implementation must prioritize:

* Consistency
* Maintainability
* Simplicity
* Security
* Documentation
* Reproducibility

---

## Documentation First

No implementation is considered complete until the corresponding documentation has been updated.

Documentation is part of the deliverable and not an optional activity.

---

## Incremental Development

The laboratory evolves progressively.

Every new feature must build upon previously validated infrastructure.

No episode may depend on undocumented or unverified configurations.

---

# Configuration Standards

## Hostnames

Every network device must have a unique hostname.

Approved hostnames:

| Device                      | Hostname |
| --------------------------- | -------- |
| Cisco ISR4221               | R1       |
| Cisco 2951 ISR              | R2       |
| Cisco Catalyst 2960+48PST-S | SW1      |
| Cisco Catalyst 2960S-24PS-L | SW2      |

---

## Configuration Consistency

All devices providing similar functionality shall follow the same configuration standards whenever technically possible.

Examples include:

* Administrative users
* Password policies
* SSH configuration
* Console configuration
* VTY configuration
* Banner configuration
* Interface descriptions
* Logging configuration

---

## Configuration Quality

Configurations should be:

* Clean
* Readable
* Consistent
* Secure
* Fully verified

Unused or obsolete configuration statements should be removed whenever possible.

---

# Security Standards

## Administrative Access

Remote administration must use SSH.

Telnet is prohibited except when explicitly required for educational purposes.

---

## Authentication

Administrative access shall use authenticated local user accounts unless another authentication mechanism is being studied.

---

## Password Management

Passwords should:

* Be sufficiently complex.
* Avoid dictionary words.
* Avoid personal information.
* Be changed when necessary.

Actual passwords must never be committed to public documentation.

---

## Principle of Least Privilege

Whenever applicable, access permissions should be limited to the minimum privileges required.

---

# Network Standards

## VLAN Design

VLAN numbering must remain consistent throughout the project.

Reserved VLAN IDs should not be reused for unrelated purposes.

---

## IP Addressing

IP addressing shall follow documented addressing plans.

Random addressing schemes are not permitted.

---

## Routing

Routing configurations must be documented and validated before being considered complete.

---

## Interface Descriptions

Important interfaces should include meaningful descriptions identifying the connected device or purpose.

Example:

```text
description Connection to SW1
```

---

# Documentation Standards

## Language

All documentation shall be written in English.

---

## Format

Markdown (`.md`) is the standard documentation format.

---

## Writing Style

Documentation should be:

* Technical
* Clear
* Concise
* Consistent
* Objective

Marketing language and unnecessary repetition should be avoided.

---

## Document Structure

Every document should include, when applicable:

* Title
* Purpose
* Scope
* Main Content
* References
* Change History

---

# Verification Standards

Every implementation must include verification.

Typical verification methods include:

* show commands
* ping
* traceroute
* SSH connectivity
* VLAN verification
* routing verification
* service validation

Implementation without verification is considered incomplete.

---

# Troubleshooting Standards

Whenever practical, each episode should include troubleshooting scenarios.

The troubleshooting process should:

1. Identify the problem.
2. Analyze the cause.
3. Apply the solution.
4. Verify the resolution.
5. Document the outcome.

---

# Backup Standards

Backups are mandatory.

A backup should be created:

* Before significant configuration changes.
* At the end of every episode.
* Before major upgrades.

Backups must be stored under:

```text
backups/<device>/EP-XX/
```

---

# Configuration Archive Standards

Exported configurations must be stored separately from backups.

Directory:

```text
configs/<device>/EP-XX/
```

Typical files:

* running-config.txt
* startup-config.txt

---

# Evidence Standards

Every episode should produce evidence demonstrating successful implementation.

Examples:

* Console output
* Verification commands
* Connectivity tests
* Screenshots
* Photographs of the physical laboratory
* Updated diagrams

Evidence must be stored under:

```text
evidence/EP-XX/
```

---

# Git Standards

Git is the official version control system.

Repository workflow:

* main
* develop
* feature/*
* release/*
* hotfix/*

Every completed episode should conclude with a meaningful commit.

Commit messages should clearly describe the completed work.

---

# Laboratory Episode Standards

Each episode shall follow this workflow:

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

An episode is complete only after every stage has been finished.

---

# Change Management

Significant infrastructure changes should:

* Be planned.
* Be documented.
* Be implemented.
* Be verified.
* Be backed up.
* Be committed to Git.

---

# Quality Standards

The laboratory should always maintain:

* Accurate documentation.
* Reproducible configurations.
* Consistent naming.
* Professional organization.
* Traceable history.
* Stable infrastructure.

---

# Compliance

Every future release, episode and implementation within Cisco Enterprise Lab shall comply with the standards defined in this document.

These standards serve as the reference framework for maintaining consistency throughout the entire project lifecycle.

---

# References

* Cisco Enterprise Lab documentation
* Cisco IOS and Cisco IOS XE documentation
* Git documentation
* GitHub documentation

---

# Change History

| Version | Date    | Description                            |
| ------- | ------- | -------------------------------------- |
| v0.1.0  | 2026-08 | Initial laboratory standards document. |
