# LAB_ARCHITECTURE.md

# Laboratory Architecture

## Purpose

This document defines the logical, physical and operational architecture of Cisco Enterprise Lab.

It describes the overall structure of the laboratory, the responsibilities assigned to each infrastructure component, the architectural layers and the design principles that govern the entire project.

This document serves as the architectural reference for every future implementation within the laboratory.

---

# Architecture Objectives

The architecture has been designed to achieve the following objectives:

* Provide a realistic enterprise networking environment.
* Support practical learning using physical Cisco equipment.
* Maintain a modular and scalable infrastructure.
* Simplify maintenance and troubleshooting.
* Ensure configuration consistency.
* Support future laboratory expansion.
* Maintain comprehensive technical documentation.

---

# Architectural Principles

The laboratory architecture follows the principles defined in **PRODUCT_PRINCIPLES.md**.

The architecture has been designed around the following concepts:

* Simplicity
* Modularity
* Scalability
* Standardization
* Security
* Reproducibility
* Maintainability
* Documentation First

---

# Laboratory Overview

Cisco Enterprise Lab is a physical networking laboratory composed of enterprise Cisco routers, enterprise Cisco switches and a dedicated management workstation.

The infrastructure reproduces the network architecture typically found within a small or medium-sized enterprise.

Every component has a clearly defined responsibility and may be expanded without requiring architectural redesign.

---

# Physical Architecture

The physical infrastructure currently consists of the following equipment.

## Enterprise Routers

| Hostname | Model          | Primary Role                  |
| -------- | -------------- | ----------------------------- |
| R1       | Cisco ISR4221  | Enterprise Edge Router        |
| R2       | Cisco 2951 ISR | Enterprise Routing Laboratory |

---

## Enterprise Switches

| Hostname | Model                       | Primary Role            |
| -------- | --------------------------- | ----------------------- |
| SW1      | Cisco Catalyst 2960+48PST-S | Primary Access Switch   |
| SW2      | Cisco Catalyst 2960S-24PS-L | Secondary Access Switch |

---

## Management Workstation

The management workstation is responsible for:

* Local console access
* SSH administration
* Documentation
* Configuration management
* Version control
* Backup management
* Laboratory administration

Operating System:

* Windows 11

Primary software:

* Visual Studio Code
* Git
* GitHub
* PuTTY

---

# Logical Architecture

The laboratory follows a layered architecture.

```text
                    Management Workstation
                             │
                    Console / SSH Access
                             │
                ┌────────────┴────────────┐
                │                         │
              Router R1               Router R2
                │                         │
                └────────────┬────────────┘
                             │
                    Enterprise Switching
                  ┌──────────┴──────────┐
                  │                     │
                 SW1──────────────────SW2
```

The logical topology will evolve during future releases as additional technologies are introduced.

---

# Architectural Layers

The laboratory is divided into independent functional layers.

---

## Layer 1 — Physical Infrastructure

Responsibilities:

* Cisco hardware
* Ethernet cabling
* Console connections
* Physical topology
* Hardware inventory

Primary components:

* Routers
* Switches
* Management workstation
* Ethernet cables
* Console cables

---

## Layer 2 — Enterprise Switching

Responsibilities:

* VLAN implementation
* Trunk configuration
* Layer 2 segmentation
* Spanning Tree
* Rapid Spanning Tree
* EtherChannel

Primary devices:

* SW1
* SW2

---

## Layer 3 — Enterprise Routing

Responsibilities:

* IPv4 routing
* IPv6 routing
* Static routing
* Dynamic routing
* Inter-VLAN routing
* Default routing

Primary devices:

* R1
* R2

---

## Layer 4 — Network Services

Responsibilities:

* DHCP
* NAT
* SSH
* NTP
* Syslog
* SNMP

These services provide enterprise functionality for the laboratory.

---

## Layer 5 — Security

Responsibilities:

* Administrative security
* Secure remote management
* Port Security
* DHCP Snooping
* Dynamic ARP Inspection
* BPDU Guard
* Access Control Lists

Security is implemented progressively throughout the project.

---

## Layer 6 — Operations

Responsibilities:

* Backup procedures
* Recovery procedures
* Configuration management
* Operational documentation
* Maintenance procedures

Operational procedures ensure that every laboratory implementation can be maintained and restored consistently.

---

## Layer 7 — Documentation

Responsibilities:

* Technical documentation
* Network diagrams
* Hardware inventory
* Software inventory
* Configuration archive
* Laboratory journal
* Troubleshooting documentation
* Change history

Documentation represents the current state of the infrastructure.

---

# Device Responsibilities

## R1 — Enterprise Edge Router

Primary responsibilities:

* Main enterprise router
* Inter-VLAN routing
* WAN simulation
* NAT
* DHCP
* Dynamic routing
* Enterprise services

---

## R2 — Enterprise Routing Platform

Primary responsibilities:

* Multi-router laboratories
* Static routing
* Dynamic routing
* Routing redundancy
* Enterprise routing scenarios

---

## SW1 — Primary Access Switch

Primary responsibilities:

* User access
* VLAN implementation
* Trunk configuration
* Layer 2 services
* Enterprise switching laboratories

---

## SW2 — Secondary Access Switch

Primary responsibilities:

* Redundant switching
* Inter-switch connectivity
* Layer 2 laboratories
* EtherChannel
* STP validation

---

# Management Architecture

All infrastructure administration follows a dedicated management model.

Supported management methods:

* Console
* SSH

Telnet is disabled by default unless explicitly required for educational purposes.

The management workstation is the central administration point for the entire laboratory.

---

# Documentation Architecture

Documentation is organized into dedicated domains.

| Directory    | Responsibility                  |
| ------------ | ------------------------------- |
| architecture | Laboratory architecture         |
| inventory    | Hardware and software inventory |
| labs         | Laboratory documentation        |
| network      | Network design                  |
| operations   | Operational procedures          |
| security     | Security documentation          |
| standards    | Project standards               |

Each domain contains documentation related to a single technical area.

---

# Configuration Management

Configuration files are managed separately from backups.

## Configurations

Purpose:

* Documentation
* Version history
* Configuration comparison

Location:

```text
configs/
```

---

## Backups

Purpose:

* Device restoration
* Disaster recovery

Location:

```text
backups/
```

---

# Evidence Management

Laboratory validation evidence is stored independently from documentation.

Evidence includes:

* Console output
* Verification commands
* Ping tests
* Screenshots
* Photographs
* Network diagrams

Location:

```text
evidence/
```

---

# Scalability

The architecture has been designed for long-term expansion.

Future infrastructure may include:

* Additional routers
* Additional switches
* Wireless infrastructure
* Firewalls
* Virtual machines
* Servers
* Network monitoring systems
* Automation platforms

No architectural redesign should be required to integrate new components.

---

# Architectural Constraints

The current architecture is based on the following constraints:

* Physical Cisco hardware availability.
* Home laboratory environment.
* Incremental implementation methodology.
* Git-based version control.
* Documentation maintained alongside the infrastructure.

---

# Success Criteria

The laboratory architecture will be considered successful when it provides:

* A modular infrastructure.
* Clear separation of responsibilities.
* Consistent documentation.
* Scalable network design.
* Reproducible laboratory scenarios.
* Professional operational organization.
* Long-term maintainability.

---

# References

* PROJECT_VISION.md
* PRODUCT_PRINCIPLES.md
* PROJECT_SCOPE.md
* ROADMAP.md
* Cisco Enterprise Documentation
* Cisco Validated Designs (CVD)

---

# Change History

| Version | Date    | Description                      |
| ------- | ------- | -------------------------------- |
| v0.1.0  | 2026-08 | Initial laboratory architecture. |
