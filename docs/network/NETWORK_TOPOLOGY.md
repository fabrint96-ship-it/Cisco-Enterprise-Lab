# NETWORK_TOPOLOGY.md

# Network Topology

## Purpose

This document defines the physical and logical network topology of Cisco Enterprise Lab.

It describes how all networking devices are interconnected, the role of each component, and the architectural principles followed throughout the project.

The topology is designed to simulate a small-to-medium enterprise network while remaining modular, scalable and easy to maintain.

---

# Scope

This document covers:

* Physical laboratory topology
* Logical network topology
* Device roles
* Network hierarchy
* Future expansion strategy

It does not define IP addressing, VLANs, routing protocols or services. Those topics are documented in their respective design documents.

---

# Design Objectives

The laboratory topology has been designed to satisfy the following objectives:

* Simulate an enterprise network using physical Cisco hardware.
* Provide a reusable environment for CCNA and future CCNP studies.
* Separate switching, routing and management functions.
* Allow progressive expansion without redesigning the infrastructure.
* Simplify troubleshooting by maintaining a clear and consistent architecture.
* Support practical experimentation without affecting the overall design.

---

# Current Laboratory Hardware

## Routers

| Hostname | Model          | Role                                    |
| -------- | -------------- | --------------------------------------- |
| R1       | Cisco ISR4221  | Primary Enterprise Router               |
| R2       | Cisco 2951 ISR | Secondary Router and Routing Laboratory |

---

## Switches

| Hostname | Model                       | Role                    |
| -------- | --------------------------- | ----------------------- |
| SW1      | Cisco Catalyst 2960+48PST-S | Primary Access Switch   |
| SW2      | Cisco Catalyst 2960S-24PS-L | Secondary Access Switch |

---

## Management Workstation

| Device        | Role                                                                      |
| ------------- | ------------------------------------------------------------------------- |
| Windows 11 PC | Laboratory administration, documentation, Git, SSH and console management |

---

# Physical Topology

The laboratory currently consists of two routers, two switches and one management workstation.

```text
                           Management Workstation
                                   Windows 11
                                        │
                         Console / USB / SSH (Future)
                                        │
                    ┌───────────────────┴───────────────────┐
                    │                                       │
              +-----------+                         +-----------+
              |    R1     |=========================|    R2     |
              | ISR4221   |                         |   2951    |
              +-----+-----+                         +-----+-----+
                    |                                     |
                    |                                     |
              +-----+-----+=========================+-----+-----+
              |    SW1    |                         |    SW2    |
              | 2960+48P  |=========================| 2960S-24P |
              +-----------+                         +-----------+
```

**Legend**

* `=` Ethernet connection
* `|` Physical connection
* Console connections are used only for local administration.

---

# Logical Architecture

The laboratory follows a layered enterprise network model.

```text
+------------------------------------------------------------+
|                    Management Layer                        |
|      Documentation • Git • SSH • Console • Backups         |
+------------------------------------------------------------+
|                     Routing Layer                          |
|        Static Routing • OSPF • NAT • ACL • DHCP            |
+------------------------------------------------------------+
|                    Switching Layer                         |
|     VLAN • Trunks • STP • EtherChannel • Port Security     |
+------------------------------------------------------------+
|                  Physical Infrastructure                   |
|       Routers • Switches • Cabling • Workstation           |
+------------------------------------------------------------+
```

Each layer is implemented progressively and independently.

---

# Device Responsibilities

## R1 – Primary Enterprise Router

Responsibilities:

* Enterprise gateway
* Inter-VLAN routing
* DHCP services
* NAT/PAT
* Access Control Lists
* Primary routing experiments
* Enterprise services

---

## R2 – Secondary Router

Responsibilities:

* Dynamic routing laboratory
* Static routing laboratory
* OSPF implementation
* WAN simulations
* Redundancy scenarios
* Advanced routing experiments

---

## SW1 – Primary Access Switch

Responsibilities:

* Access VLANs
* Trunk configuration
* Port Security
* STP root bridge (when applicable)
* Layer 2 laboratory

---

## SW2 – Secondary Access Switch

Responsibilities:

* Additional VLANs
* EtherChannel laboratory
* Redundant switching scenarios
* Secondary STP bridge
* Layer 2 experimentation

---

## Management Workstation

Responsibilities:

* Console access
* SSH administration
* Documentation
* Git version control
* Configuration backups
* Evidence collection
* Diagram creation

---

# Network Hierarchy

The laboratory follows a simplified enterprise hierarchy.

```text
Management
     │
Routing
     │
Switching
     │
End Devices (Future)
```

This hierarchy keeps responsibilities separated and simplifies troubleshooting.

---

# Scalability

The architecture supports future expansion without modifying the existing design.

Future devices may include:

* Additional Cisco routers
* Additional Cisco switches
* Wireless access points
* Cisco ASA or Firepower firewalls
* Windows Server
* Linux servers
* NAS devices
* Virtualization hosts
* Monitoring servers
* Automation servers

These devices can be integrated while preserving the current topology.

---

# Design Principles

The topology follows these principles:

* Modularity
* Simplicity
* Standardization
* Scalability
* Maintainability
* Reproducibility
* Professional documentation
* Separation of responsibilities

---

# Dependencies

This document is complemented by:

* `IP_ADDRESSING_PLAN.md`
* `VLAN_PLAN.md`
* `ROUTING_PLAN.md`
* `SERVICES_PLAN.md`
* `LAB_ARCHITECTURE.md`

Together, these documents define the complete logical design of Cisco Enterprise Lab.

---

# Future Evolution

As the laboratory grows, this topology will evolve to include:

* Additional routing domains
* Redundant paths
* Enterprise security devices
* Wireless infrastructure
* Management networks
* High availability scenarios
* Hybrid physical and virtual environments

The topology will always remain backward compatible with previous releases whenever possible.

---

# References

* Cisco Enterprise Lab Documentation
* Cisco Enterprise Campus Network Design
* Cisco Validated Designs (CVD)

---

# Change History

| Version | Date    | Description                        |
| ------- | ------- | ---------------------------------- |
| v0.1.0  | 2026-08 | Initial network topology document. |
