# DOCUMENTATION_STANDARD.md

# Documentation Standard

## Purpose

This document defines the documentation standards used throughout Cisco Enterprise Lab.

Its purpose is to ensure that every document within the repository is consistent, professional, maintainable and easy to understand throughout the lifetime of the project.

These standards apply to all technical documentation, operational procedures, architecture documents, laboratory guides and project records.

---

# Scope

This standard applies to every document stored in the project repository, including but not limited to:

* Project documentation
* Architecture documentation
* Network documentation
* Security documentation
* Operational procedures
* Laboratory guides
* Inventory documents
* Standards
* Policies
* Design documents
* Future documentation introduced into the project

---

# Documentation Language

The official language of the project is **English**.

Technical terminology should follow Cisco documentation and industry best practices whenever possible.

Spanish may be used only during discussions or explanations outside the repository.

---

# File Format

All documentation shall use:

* Markdown (`.md`)
* UTF-8 encoding
* Unix line endings (LF) whenever possible
* Plain text without proprietary formatting

---

# Document Naming

Project documentation follows the following naming conventions.

## Root Documents

Root project documents use uppercase letters with underscores.

Examples:

```text
README.md
PROJECT_VISION.md
PROJECT_SCOPE.md
PRODUCT_PRINCIPLES.md
ROADMAP.md
CHANGELOG.md
PROJECT_INFO.md
```

---

## Documentation Documents

Documents stored inside `docs/` also use uppercase letters with underscores.

Examples:

```text
LAB_ARCHITECTURE.md
NETWORK_TOPOLOGY.md
DEVICE_INVENTORY.md
SECURITY_POLICY.md
BACKUP_POLICY.md
```

---

## Directories

Directory names use lowercase.

Examples:

```text
docs
backups
configs
network
security
operations
inventory
```

---

# Standard Document Structure

Every document should follow the same logical structure whenever applicable.

```text
Title

Purpose

Scope

Main Content

References (optional)

Change History
```

Not every document requires every section, but the overall organization should remain consistent.

---

# Writing Style

Documentation should be:

* Clear
* Concise
* Accurate
* Consistent
* Professional
* Easy to maintain

Avoid:

* Ambiguous language
* Unnecessary repetition
* Personal opinions
* Informal expressions
* Unexplained abbreviations

---

# Formatting Rules

## Headings

Use Markdown headings consistently.

```text
# Title

## Section

### Subsection
```

Heading levels should not be skipped.

---

## Paragraphs

* Keep paragraphs focused on a single topic.
* Separate major ideas using headings.
* Prefer shorter paragraphs over excessively long blocks of text.

---

## Lists

Use unordered lists when order is not important.

Example:

* Router
* Switch
* Firewall

Use numbered lists when describing procedures.

Example:

1. Backup the configuration.
2. Apply the change.
3. Verify the implementation.

---

## Tables

Use Markdown tables whenever structured information improves readability.

Examples include:

* Device inventories
* VLAN assignments
* IP addressing plans
* Hardware specifications
* Release history

---

## Code Blocks

Configuration examples and commands shall always use fenced code blocks.

Example:

````text
```text
show running-config
```
````

Language identifiers should be used whenever appropriate.

Examples:

* `text`
* `bash`
* `powershell`

---

# Diagrams

The standard diagram tool for the project is **draw.io**.

Whenever possible, each diagram should be stored as:

* Editable Draw.io source
* PNG export
* PDF export (optional)

Diagrams belong in the `diagrams/` directory.

---

# Screenshots

Screenshots should only be included when they provide information that cannot be represented effectively in text.

Requirements:

* High resolution
* Cropped to relevant content
* No unnecessary desktop elements
* Descriptive filename

Example:

```text
EP-03-show-vlan-brief.png
```

Screenshots shall be stored inside the `evidence/` directory.

---

# Command Outputs

Command outputs included in documentation should:

* Preserve formatting
* Be complete whenever practical
* Clearly identify the originating device
* Exclude sensitive information when necessary

Example:

```text
R1# show ip interface brief
```

---

# References

Whenever external references are included:

* Prefer official Cisco documentation.
* Use official vendor documentation whenever possible.
* Avoid outdated or unofficial technical sources.

---

# Version Control

Documentation evolves together with the infrastructure.

Every significant documentation update shall be committed to Git.

Documentation must never lag behind the implemented laboratory configuration.

---

# Review Process

Before completing an episode, verify that:

* Documentation matches the implemented configuration.
* Device names are correct.
* IP addresses are consistent.
* Tables are updated.
* Diagrams reflect the current topology.
* References remain valid.

---

# Documentation Quality Checklist

Every completed document should satisfy the following checklist:

* Clear purpose defined.
* Appropriate scope described.
* Accurate technical content.
* Consistent formatting.
* Correct grammar and spelling.
* Meaningful headings.
* Updated Change History.
* No placeholder text.
* No obsolete information.

---

# Documentation Maintenance

Documentation should be updated whenever:

* A new feature is implemented.
* Network topology changes.
* Hardware is added or removed.
* Configuration standards change.
* Operational procedures are modified.
* Security policies are updated.

Documentation is considered part of the infrastructure and shall be maintained with the same level of care as device configurations.

---

# Compliance

All documentation within Cisco Enterprise Lab shall comply with this standard.

New documents introduced during future releases should follow the same structure and conventions unless a documented exception is approved.

---

# References

* Cisco Technical Documentation Guidelines
* Markdown Guide
* Git Documentation
* GitHub Documentation

---

# Change History

| Version | Date    | Description                                              |
| ------- | ------- | -------------------------------------------------------- |
| v0.1.0  | 2026-08 | Initial documentation standard for Cisco Enterprise Lab. |
