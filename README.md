# README.md

# Cisco Enterprise Lab

> **A professional enterprise networking laboratory built with real Cisco hardware, documented and version-controlled using industry best practices.**

---

# Overview

Cisco Enterprise Lab is a long-term infrastructure project focused on designing, implementing, documenting and maintaining a professional enterprise networking laboratory using physical Cisco networking equipment.

Unlike a traditional certification lab, this project documents the complete infrastructure lifecycle—from project planning and architecture to implementation, verification, maintenance and troubleshooting—following professional engineering and operational practices.

The repository combines practical networking experience, structured technical documentation and version control to create a reusable enterprise laboratory suitable for continuous learning, experimentation and portfolio presentation.

---

# Project Objectives

The primary objectives of Cisco Enterprise Lab are:

* Build a complete enterprise networking laboratory using physical Cisco devices.
* Develop practical networking skills beyond certification theory.
* Learn enterprise routing, switching, security and network services.
* Apply structured engineering and operational methodologies.
* Maintain comprehensive technical documentation.
* Version every infrastructure change using Git and GitHub.
* Create a professional portfolio demonstrating enterprise networking experience.

---

# Laboratory Hardware

## Routers

| Hostname | Model          | Operating System    | Role                      |
| -------- | -------------- | ------------------- | ------------------------- |
| R1       | Cisco ISR4221  | Cisco IOS XE 16.6.4 | Primary Enterprise Router |
| R2       | Cisco 2951 ISR | Cisco IOS 15.x      | Secondary Router          |

---

## Switches

| Hostname | Model                       | Role                    |
| -------- | --------------------------- | ----------------------- |
| SW1      | Cisco Catalyst 2960+48PST-S | Primary Access Switch   |
| SW2      | Cisco Catalyst 2960S-24PS-L | Secondary Access Switch |

---

## Management Workstation

* Windows 11
* Visual Studio Code
* PuTTY
* Git
* GitHub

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
│   ├── architecture/
│   ├── inventory/
│   ├── labs/
│   ├── network/
│   ├── operations/
│   ├── security/
│   └── standards/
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

# Documentation

The repository contains complete technical documentation covering every aspect of the laboratory.

## Project Documentation

* Project Vision
* Project Scope
* Product Principles
* Roadmap
* Glossary
* Project Information

---

## Technical Documentation

* Laboratory Architecture
* Standards
* Naming Conventions
* Device Inventory
* Software Inventory
* Cable Inventory
* Network Topology
* IP Addressing Plan
* VLAN Plan
* Routing Plan
* Services Plan
* Security Policies
* Operational Procedures
* Git Workflow
* Versioning Strategy

---

## Laboratory Documentation

Each laboratory episode includes:

* Objectives
* Theory
* Design
* Implementation
* Verification
* Troubleshooting
* Evidence
* Configuration Backup
* Documentation
* Validation

---

# Development Methodology

The project follows an episode-based development model.

Every episode follows the same workflow:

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

An episode is considered complete only after all stages have been successfully completed.

---

# Technologies

Current and planned technologies include:

## Enterprise Switching

* VLAN
* Trunking
* Spanning Tree Protocol (STP)
* Rapid Spanning Tree Protocol (RSTP)
* EtherChannel

---

## Enterprise Routing

* IPv4
* IPv6
* Static Routing
* Default Routing
* Floating Static Routes
* OSPF
* Inter-VLAN Routing

---

## Network Services

* DHCP
* NAT
* NTP
* Syslog
* SNMP

---

## Security

* SSH
* Access Control Lists (ACL)
* Port Security
* DHCP Snooping
* Dynamic ARP Inspection
* BPDU Guard
* Administrative Security

---

## Infrastructure Management

* Configuration Management
* Backup Procedures
* Disaster Recovery
* Technical Documentation
* Git Version Control

---

# Repository Workflow

The project follows a Git Flow branching strategy.

| Branch      | Purpose                 |
| ----------- | ----------------------- |
| `main`      | Stable releases         |
| `develop`   | Active development      |
| `feature/*` | New laboratory features |
| `release/*` | Release preparation     |
| `hotfix/*`  | Critical fixes          |

Every significant infrastructure change is documented, verified and committed before being merged.

---

# Roadmap

The project evolves through progressive releases.

| Release | Description                    |
| ------- | ------------------------------ |
| v0.1.0  | Foundation                     |
| v0.2.0  | Base Configuration             |
| v0.3.0  | Enterprise Switching           |
| v0.4.0  | Enterprise Routing             |
| v0.5.0  | Enterprise Services            |
| v0.6.0  | Enterprise Security            |
| v0.7.0  | Enterprise Troubleshooting     |
| v1.0.0  | Complete Enterprise Laboratory |

---

# Long-Term Vision

Cisco Enterprise Lab is intended to become a fully documented enterprise networking environment capable of demonstrating real-world infrastructure administration skills.

Future releases may include:

* Wireless Networking
* High Availability
* Firewall Integration
* VPN Technologies
* AAA
* TACACS+
* RADIUS
* Network Automation with Python
* Ansible
* Monitoring Platforms
* Virtualization
* Hybrid Enterprise Infrastructure

---

# Project Status

| Item                       | Status      |
| -------------------------- | ----------- |
| Foundation                 | In Progress |
| Repository Structure       | Completed   |
| Documentation Structure    | Completed   |
| Core Documentation         | Completed   |
| Architecture Documentation | Completed   |
| Inventory Documentation    | Completed   |
| Network Documentation      | Completed   |
| Security Documentation     | Completed   |
| Operations Documentation   | Completed   |
| Standards Documentation    | Completed   |
| EP-01                      | Pending     |

---

# Author

**Fabricio Torres**

---

# License

This project is licensed under the MIT License.

---

# Acknowledgements

This laboratory is intended exclusively for educational, research and professional development purposes.

Cisco®, IOS® and IOS XE® are trademarks of Cisco Systems, Inc.

---

# Change History

| Version | Date    | Description                    |
| ------- | ------- | ------------------------------ |
| v0.1.0  | 2026-08 | Initial project documentation. |
