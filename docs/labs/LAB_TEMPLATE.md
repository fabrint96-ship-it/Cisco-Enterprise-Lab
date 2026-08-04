# LAB_TEMPLATE.md

# Laboratory Template

## Purpose

This document defines the standard template used for every laboratory episode in Cisco Enterprise Lab.

All practical exercises, implementations and validation procedures must follow this structure to ensure consistency, reproducibility and professional documentation throughout the project.

---

# Episode Information

| Field   | Value                             |
| ------- | --------------------------------- |
| Episode | EP-XX                             |
| Title   |                                   |
| Release |                                   |
| Status  | Planned / In Progress / Completed |
| Date    |                                   |
| Author  | Fabricio Torres                   |

---

# Objectives

Describe the goals of the laboratory.

Example:

* Configure VLANs.
* Configure trunk links.
* Configure SSH.
* Verify connectivity.
* Export configuration backups.

---

# Scope

Describe exactly what is included in this laboratory.

Also specify any technologies intentionally excluded.

---

# Prerequisites

List every requirement before starting.

Example:

* Previous episode completed.
* Factory default configuration applied.
* Console access available.
* Backup of previous configuration completed.
* Required cables connected.

---

# Hardware

| Device      | Model | Hostname |
| ----------- | ----- | -------- |
| Router      |       |          |
| Router      |       |          |
| Switch      |       |          |
| Switch      |       |          |
| Workstation |       |          |

---

# Software

| Software           | Version |
| ------------------ | ------- |
| Cisco IOS          |         |
| Cisco IOS XE       |         |
| PuTTY              |         |
| Visual Studio Code |         |
| Git                |         |

---

# Topology

## Physical Topology

Insert or reference the physical network diagram.

---

## Logical Topology

Insert or reference the logical network diagram.

---

# Network Design

Describe the planned network design.

Include:

* VLANs
* IP addressing
* Routing
* Services
* Security
* Device roles

---

# Theory

Explain the concepts required before implementation.

Include references when appropriate.

---

# Implementation Plan

List every task in execution order.

Example:

1. Configure hostnames.
2. Configure passwords.
3. Configure SSH.
4. Configure interfaces.
5. Configure VLANs.
6. Verify configuration.

---

# Configuration

Document every configuration applied during the laboratory.

Separate configurations by device.

---

## Device: R1

### Commands

```text
```

### Notes

---

## Device: R2

### Commands

```text
```

### Notes

---

## Device: SW1

### Commands

```text
```

### Notes

---

## Device: SW2

### Commands

```text
```

### Notes

---

# Verification

Record every verification command executed.

## Device Verification

Example commands:

```text
show version
show running-config
show startup-config
show interfaces status
show interfaces description
show ip interface brief
show ip route
show vlan brief
show spanning-tree
show etherchannel summary
show cdp neighbors
show inventory
show clock
```

---

## Functional Tests

Record every functional test performed.

Example:

| Test               | Expected Result | Result | Status |
| ------------------ | --------------- | ------ | ------ |
| SSH Login          | Successful      |        | ☐      |
| VLAN Connectivity  | Successful      |        | ☐      |
| Inter-VLAN Routing | Successful      |        | ☐      |
| Ping Test          | Successful      |        | ☐      |

---

# Troubleshooting

Document every issue encountered.

## Problem

Describe the issue.

---

## Cause

Explain the root cause.

---

## Solution

Describe the corrective actions.

---

## Verification After Resolution

Explain how the solution was validated.

---

# Evidence

Store all supporting evidence.

Examples:

* Console captures
* SSH sessions
* Screenshots
* Network diagrams
* Configuration exports
* Ping results

Evidence location:

```text
evidence/
└── EP-XX/
```

---

# Backup

Document all backups created.

## Configuration Backup

| Device | Running Config | Startup Config |
| ------ | -------------- | -------------- |
| R1     | ☐              | ☐              |
| R2     | ☐              | ☐              |
| SW1    | ☐              | ☐              |
| SW2    | ☐              | ☐              |

Backup location:

```text
backups/
└── Device/
    └── EP-XX/
```

---

# Documentation Updated

Record every document modified during the laboratory.

Example:

* README.md
* CHANGELOG.md
* LAB_JOURNAL.md
* DEVICE_INVENTORY.md
* NETWORK_TOPOLOGY.md

---

# Git

## Branch

```text
feature/ep-xx-description
```

---

## Commit Message

```text
EP-XX: Short description of the implementation
```

---

## Pull Request

Record the Pull Request reference if applicable.

---

# Validation Checklist

## Preparation

* [ ] Objectives defined
* [ ] Scope documented
* [ ] Prerequisites completed
* [ ] Hardware verified

---

## Implementation

* [ ] Configuration completed
* [ ] Commands documented
* [ ] Verification executed

---

## Documentation

* [ ] Documentation updated
* [ ] Evidence collected
* [ ] Backup created

---

## Version Control

* [ ] Git status verified
* [ ] Commit created
* [ ] Push completed

---

## Completion

* [ ] Laboratory objectives achieved
* [ ] Validation successful
* [ ] Episode completed

---

# Lessons Learned

Summarize the most important concepts learned during the laboratory.

Include:

* Technical knowledge acquired.
* Configuration techniques.
* Troubleshooting experience.
* Best practices identified.

---

# References

List all references used during the laboratory.

Examples:

* Cisco Official Documentation
* Cisco Configuration Guides
* RFC Documents
* Internal Project Documentation

---

# Change History

| Version | Date    | Description                  |
| ------- | ------- | ---------------------------- |
| v0.1.0  | 2026-08 | Initial laboratory template. |
