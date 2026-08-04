# PROJECT_INFO.md

# Project Information

## Purpose

This document provides the official technical and administrative information for Cisco Enterprise Lab.

It serves as the central reference for the project's identity, current status, development environment, hardware inventory, software stack, repository information and project standards.

---

# General Information

| Property             | Value                            |
| -------------------- | -------------------------------- |
| Project Name         | Cisco Enterprise Lab             |
| Project Type         | Enterprise Networking Laboratory |
| Current Release      | v0.1.0                           |
| Current Episode      | EP-00 — Foundation               |
| Development Status   | In Development                   |
| Primary Language     | English                          |
| Documentation Format | Markdown                         |
| License              | MIT License                      |
| Versioning           | Semantic Versioning              |

---

# Project Overview

Cisco Enterprise Lab is a long-term infrastructure project focused on designing, implementing, documenting and maintaining a professional enterprise networking laboratory built with physical Cisco networking equipment.

The project combines practical networking experience with professional documentation, version control and structured implementation methodologies.

Rather than serving only as a certification laboratory, the project aims to simulate the complete lifecycle of an enterprise network, including planning, deployment, operation, maintenance, troubleshooting and continuous improvement.

---

# Development Environment

## Management Workstation

| Component         | Value              |
| ----------------- | ------------------ |
| Operating System  | Windows 11         |
| IDE               | Visual Studio Code |
| Terminal Emulator | PuTTY              |
| Version Control   | Git                |
| Remote Repository | GitHub             |

---

## Project Location

```text
D:\Proyectos\Cisco-Enterprise-Lab
```

---

# Repository Information

| Property           | Value                |
| ------------------ | -------------------- |
| Repository Name    | Cisco-Enterprise-Lab |
| Repository Type    | Public               |
| Default Branch     | main                 |
| Development Branch | develop              |
| Hosting Platform   | GitHub               |

---

# Hardware Inventory

## Routers

| Hostname | Manufacturer | Model    | Operating System    | Status      |
| -------- | ------------ | -------- | ------------------- | ----------- |
| R1       | Cisco        | ISR4221  | Cisco IOS XE 16.6.4 | Operational |
| R2       | Cisco        | 2951 ISR | Cisco IOS 15.x      | Operational |

---

## Switches

| Hostname | Manufacturer | Model                 | Status      |
| -------- | ------------ | --------------------- | ----------- |
| SW1      | Cisco        | Catalyst 2960+48PST-S | Operational |
| SW2      | Cisco        | Catalyst 2960S-24PS-L | Operational |

---

# Software Inventory

## Operating Systems

* Windows 11
* Cisco IOS XE 16.6.4
* Cisco IOS 15.x

---

## Administration Tools

* Visual Studio Code
* PuTTY
* Git
* GitHub

---

## Documentation Tools

* Markdown
* draw.io

---

# Laboratory Components

The laboratory currently consists of:

* Two Cisco enterprise routers.
* Two Cisco enterprise switches.
* One Windows management workstation.
* Console connectivity.
* Ethernet network infrastructure.
* Technical documentation.
* Version-controlled repository.

Future hardware and software additions will be incorporated without modifying the overall project architecture.

---

# Repository Structure

```text
Cisco-Enterprise-Lab/
│
├── .github/
├── backups/
├── configs/
├── diagrams/
├── docs/
├── evidence/
├── images/
├── labs/
├── scripts/
│
├── README.md
├── PROJECT_VISION.md
├── PROJECT_SCOPE.md
├── PRODUCT_PRINCIPLES.md
├── ROADMAP.md
├── GLOSSARY.md
├── PROJECT_INFO.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
└── .gitattributes
```

---

# Documentation Structure

The documentation is organized into the following sections:

* Architecture
* Inventory
* Laboratory Guides
* Network Design
* Operations
* Security
* Standards

This organization separates responsibilities and improves long-term maintainability.

---

# Development Methodology

Cisco Enterprise Lab follows an episode-based development methodology.

Each episode includes:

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

An episode is completed only after every stage has been successfully finished.

---

# Version Control

The project uses Git as its version control system.

Branch strategy:

* main
* develop
* feature/*
* release/*
* hotfix/*

Every infrastructure modification, documentation update and configuration backup is tracked through Git history.

---

# Documentation Standards

Project documentation follows these standards:

* English language.
* Markdown format.
* Consistent document structure.
* Technical accuracy.
* Version history included in every document.

---

# Project Objectives

The primary objectives of Cisco Enterprise Lab are:

* Build a professional enterprise networking laboratory.
* Develop practical experience using real Cisco hardware.
* Learn enterprise networking technologies progressively.
* Maintain complete technical documentation.
* Apply professional operational procedures.
* Version infrastructure changes using Git.
* Create a reusable technical portfolio.

---

# Current Project Status

## Release

**v0.1.0 — Foundation**

## Completed

* Repository created.
* Local project initialized.
* Project structure created.
* Documentation structure created.
* Foundation documentation in progress.

## Next Milestone

**EP-01 — Base Configuration**

The next episode will implement the baseline configuration for all laboratory devices, including hostnames, administrative accounts, secure remote access and initial hardening.

---

# References

* Cisco Systems Documentation
* Cisco IOS Documentation
* Cisco IOS XE Documentation
* Git Documentation
* GitHub Documentation

---

# Author

**Fabricio Torres**

---

# Change History

| Version | Date    | Description                           |
| ------- | ------- | ------------------------------------- |
| v0.1.0  | 2026-08 | Initial project information document. |
