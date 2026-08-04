# PROJECT_SCOPE.md

# Project Scope

## Purpose

This document defines the scope of Cisco Enterprise Lab.

Its purpose is to establish clear functional and technical boundaries, ensuring that every implementation aligns with the project's objectives and long-term vision.

The scope also serves as a reference for planning future releases and evaluating new technologies before they are incorporated into the laboratory.

---

# Project Overview

Cisco Enterprise Lab is a long-term enterprise networking laboratory built using physical Cisco networking equipment.

The project focuses on designing, implementing, documenting and maintaining a professional laboratory that reproduces the infrastructure and operational practices commonly found in enterprise environments.

The laboratory is intended for learning, experimentation, technical validation and portfolio development.

---

# Project Objectives

The primary objectives of Cisco Enterprise Lab are:

* Build a complete enterprise networking laboratory using physical Cisco hardware.
* Develop practical networking skills through structured implementation.
* Produce professional technical documentation.
* Apply industry-standard operational procedures.
* Maintain infrastructure using version control.
* Create reproducible laboratory scenarios.
* Build a professional networking portfolio.

---

# Functional Scope

The project includes the implementation and documentation of enterprise networking technologies.

## Network Infrastructure

* Cisco enterprise routers
* Cisco enterprise switches
* Physical Ethernet infrastructure
* Management workstation
* Console and remote administration

---

## Switching

* VLAN implementation
* Trunk links
* Spanning Tree Protocol (STP)
* Rapid Spanning Tree (RSTP)
* EtherChannel
* Layer 2 troubleshooting

---

## Routing

* IPv4
* IPv6
* Static Routing
* Default Routing
* Floating Static Routes
* Inter-VLAN Routing
* OSPF

---

## Network Services

* SSH
* DHCP
* NAT
* NTP
* Syslog
* SNMP

---

## Security

* Administrative security
* Access Control Lists (ACL)
* Port Security
* DHCP Snooping
* Dynamic ARP Inspection
* BPDU Guard
* Secure device management

---

## Operations

* Configuration backups
* Change management
* Disaster recovery
* Maintenance procedures
* Configuration verification

---

## Documentation

The project includes complete documentation for:

* Laboratory architecture
* Hardware inventory
* Software inventory
* Cable inventory
* Network topology
* IP addressing
* VLAN design
* Routing design
* Security policies
* Operational procedures
* Standards
* Laboratory guides
* Configuration history

---

## Evidence

Each laboratory episode includes:

* Verification commands
* Configuration exports
* Screenshots
* Connectivity tests
* Backup files
* Technical documentation

---

# Technical Scope

The project covers the following technical areas:

* Enterprise Switching
* Enterprise Routing
* Infrastructure Security
* Network Services
* Device Management
* Infrastructure Documentation
* Configuration Management
* Network Troubleshooting

Future releases may extend the project with additional technologies while preserving the established architecture.

---

# Out of Scope

The following items are outside the scope of Cisco Enterprise Lab.

## Production Networks

The laboratory is designed exclusively for educational, testing and demonstration purposes.

It is not intended to operate as a production environment.

---

## Commercial Services

The project does not include:

* Customer deployments
* Commercial support services
* Managed network services
* Production change management

---

## Non-Cisco Infrastructure

The primary focus is Cisco enterprise networking.

Third-party devices may only be incorporated if they provide educational value and do not alter the project's objectives.

---

## Cloud Infrastructure

Public cloud networking platforms are not included in the initial releases.

Future integration may be evaluated if it supports enterprise networking objectives.

---

# Constraints

The project operates under the following constraints.

## Hardware Availability

Implementation depends on the physical networking equipment available in the laboratory.

---

## Budget

Laboratory expansion is performed progressively according to available resources.

---

## Physical Environment

The laboratory is deployed within a home environment using professional networking equipment.

---

## Development Methodology

The project follows an episode-based methodology.

Each episode must be fully implemented, verified, documented and validated before the next episode begins.

---

# Assumptions

The project assumes that:

* Cisco hardware is operational.
* The management workstation is available.
* GitHub is used as the primary remote repository.
* Documentation remains synchronized with the infrastructure.
* Configuration backups are maintained.
* Every implementation is verified before completion.

---

# Deliverables

The project produces the following deliverables.

## Infrastructure

* Operational Cisco enterprise laboratory
* Configured routers and switches
* Enterprise network services

---

## Documentation

* Technical documentation
* Network diagrams
* Architecture documentation
* Security documentation
* Operational procedures
* Standards documentation

---

## Configuration Management

* Running configurations
* Startup configurations
* Configuration backups
* Configuration history

---

## Laboratory Evidence

* Verification outputs
* Console captures
* Connectivity tests
* Screenshots
* Validation records

---

# Success Criteria

Cisco Enterprise Lab will be considered successful when it provides:

* A fully operational enterprise networking laboratory.
* Complete and accurate technical documentation.
* Reproducible laboratory exercises.
* Professional infrastructure management practices.
* Complete version history.
* Practical experience using real Cisco equipment.
* A portfolio suitable for technical interviews and professional development.

---

# Scope Governance

Any future technology, feature or architectural change must be evaluated against this scope before implementation.

Changes shall preserve the project's objectives, architecture, documentation standards and long-term vision.

---

# References

* PROJECT_VISION.md
* PRODUCT_PRINCIPLES.md
* ROADMAP.md
* LAB_ARCHITECTURE.md

---

# Change History

| Version | Date    | Description            |
| ------- | ------- | ---------------------- |
| v0.1.0  | 2026-08 | Initial project scope. |
