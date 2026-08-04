# NAMING_CONVENTIONS.md

# Naming Conventions

## Purpose

This document defines the naming conventions used throughout Cisco Enterprise Lab.

Consistent naming improves readability, simplifies troubleshooting, facilitates documentation and ensures long-term maintainability. Every device, file, directory, branch, document and laboratory artifact must follow these conventions.

---

# Scope

These conventions apply to:

* Network devices
* Interfaces
* VLANs
* Documentation
* Repository structure
* Configuration files
* Backup files
* Evidence
* Diagrams
* Git branches
* Releases
* Laboratory episodes

---

# General Principles

The following principles apply throughout the project:

* Use clear and descriptive names.
* Avoid unnecessary abbreviations.
* Keep naming consistent across the repository.
* Prefer simplicity over complexity.
* Use English for all names.
* Do not include spaces in file or directory names.
* Maintain the same naming style throughout the project.

---

# Device Naming

Each physical device has a permanent hostname.

| Device                      | Hostname |
| --------------------------- | -------- |
| Cisco ISR4221               | R1       |
| Cisco 2951 ISR              | R2       |
| Cisco Catalyst 2960+48PST-S | SW1      |
| Cisco Catalyst 2960S-24PS-L | SW2      |

Future devices should continue the same sequence.

Examples:

```text
R3
R4
SW3
SW4
FW1
AP1
SRV1
```

---

# Interface Naming

Cisco interface names always use the official Cisco notation.

Examples:

```text
GigabitEthernet0/0/0

GigabitEthernet0/1

FastEthernet0/24

Vlan1

Loopback0

Port-channel1
```

Interface descriptions should always be configured whenever the interface has a permanent purpose.

Example:

```text
Connection to SW1

Management Network

Trunk to R1
```

---

# VLAN Naming

VLAN names should clearly describe their purpose.

Examples:

| VLAN ID | Name       |
| ------- | ---------- |
| 10      | MANAGEMENT |
| 20      | USERS      |
| 30      | SERVERS    |
| 40      | VOICE      |
| 50      | GUEST      |
| 99      | NATIVE     |

Names must be written in uppercase.

---

# IP Address Documentation

Networks should be documented using CIDR notation.

Examples:

```text
192.168.10.0/24

10.0.0.0/30

172.16.0.0/16
```

Individual devices should be referenced by hostname whenever possible.

Example:

```text
R1
192.168.10.1/24
```

---

# Repository Naming

Repository names use **PascalCase separated by hyphens**.

Example:

```text
Cisco-Enterprise-Lab
```

---

# Directory Naming

Directories use lowercase.

Examples:

```text
docs

configs

backups

labs

network

security

operations

scripts

images

evidence
```

Directory names should remain short and descriptive.

---

# Documentation File Naming

Primary project documents use uppercase letters with underscores.

Examples:

```text
README.md

PROJECT_VISION.md

PROJECT_SCOPE.md

PRODUCT_PRINCIPLES.md

ROADMAP.md

PROJECT_INFO.md

CHANGELOG.md

GLOSSARY.md
```

Technical documentation follows the same convention.

Examples:

```text
LAB_ARCHITECTURE.md

LAB_STANDARDS.md

NAMING_CONVENTIONS.md

DEVICE_INVENTORY.md

NETWORK_TOPOLOGY.md

SECURITY_POLICY.md
```

---

# Laboratory Episode Naming

Episodes use the following format:

```text
EP-00

EP-01

EP-02

EP-03
```

Episode directories follow the same naming convention.

Example:

```text
labs/

EP-00/

EP-01/

EP-02/
```

---

# Release Naming

The project follows Semantic Versioning.

Format:

```text
vMAJOR.MINOR.PATCH
```

Examples:

```text
v0.1.0

v0.2.0

v0.5.0

v1.0.0
```

---

# Git Branch Naming

The following branch names are used throughout the project.

Main branches:

```text
main

develop
```

Feature branches:

```text
feature/base-configuration

feature/vlan

feature/ospf

feature/security
```

Release branches:

```text
release/v0.2.0

release/v1.0.0
```

Hotfix branches:

```text
hotfix/ssh-fix

hotfix/readme
```

Branch names use lowercase with hyphens.

---

# Backup Naming

Backups are organized by device and episode.

Example:

```text
backups/

R1/

EP-01/

running-config.txt

startup-config.txt
```

---

# Configuration Naming

Configuration exports use descriptive filenames.

Examples:

```text
running-config.txt

startup-config.txt

show-version.txt

show-ip-route.txt

show-vlan.txt

show-spanning-tree.txt
```

---

# Evidence Naming

Evidence is organized by episode.

Example:

```text
evidence/

EP-01/

console-login.png

show-version.png

ping-test.png

ssh-session.png
```

Filenames should clearly describe the captured evidence.

---

# Diagram Naming

Network diagrams should use descriptive names.

Examples:

```text
physical-topology.drawio

logical-topology.drawio

vlan-topology.drawio

routing-topology.drawio
```

When exporting:

```text
physical-topology.pdf

logical-topology.png
```

---

# Script Naming

Scripts use lowercase with hyphens.

Examples:

```text
backup-config.ps1

restore-config.ps1

generate-report.py

collect-show-output.py
```

---

# Commit Message Naming

Commit messages should be short, descriptive and written in English.

Examples:

```text
Create Foundation documentation

Add base configuration template

Implement VLAN configuration

Configure OSPF between R1 and R2

Update network topology documentation

Fix SSH configuration
```

---

# Naming Rules Summary

| Element        | Convention                      |
| -------------- | ------------------------------- |
| Devices        | R1, R2, SW1, SW2                |
| Interfaces     | Official Cisco interface names  |
| VLAN Names     | UPPERCASE                       |
| Directories    | lowercase                       |
| Main Documents | UPPERCASE_WITH_UNDERSCORES.md   |
| Episodes       | EP-00, EP-01, EP-02             |
| Releases       | Semantic Versioning (v0.1.0)    |
| Git Branches   | lowercase with hyphens          |
| Scripts        | lowercase with hyphens          |
| Evidence       | Descriptive lowercase filenames |
| Diagrams       | descriptive-lowercase.drawio    |

---

# Compliance

All future project components must comply with the naming conventions defined in this document.

Consistency is considered mandatory throughout the lifecycle of Cisco Enterprise Lab.

---

# References

* PROJECT_INFO.md
* LAB_STANDARDS.md
* Git Documentation
* Cisco Enterprise Documentation Guidelines

---

# Change History

| Version | Date    | Description                          |
| ------- | ------- | ------------------------------------ |
| v0.1.0  | 2026-08 | Initial naming conventions document. |
