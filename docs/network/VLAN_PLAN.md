# VLAN_PLAN.md

# VLAN Plan

## Purpose

This document defines the Virtual Local Area Network (VLAN) architecture used throughout Cisco Enterprise Lab.

The VLAN design provides logical network segmentation, improves security, simplifies management and creates a scalable foundation for all future laboratory exercises.

This document serves as the authoritative reference for VLAN numbering, naming, IP subnet allocation and intended usage.

---

# Design Objectives

The VLAN architecture has been designed to achieve the following objectives:

* Separate network traffic by function.
* Improve network security.
* Simplify network administration.
* Support enterprise best practices.
* Provide scalability for future laboratory expansion.
* Maintain consistent addressing and naming conventions.

---

# Design Principles

The following principles apply to every VLAN implemented within the laboratory.

* One IPv4 subnet per VLAN.
* One default gateway per VLAN.
* Descriptive VLAN names.
* Consistent VLAN numbering.
* Reserved VLAN ranges for future growth.
* Native VLAN isolated from user traffic.
* Unused switch ports assigned to an isolated VLAN.
* Inter-VLAN communication controlled by Layer 3 routing and ACLs.

---

# VLAN Allocation

| VLAN ID | VLAN Name  | IPv4 Network    | Default Gateway | Purpose                 | Status  |
| ------: | ---------- | --------------- | --------------- | ----------------------- | ------- |
|      10 | MANAGEMENT | 192.168.10.0/24 | 192.168.10.1    | Device management       | Planned |
|      20 | USERS      | 192.168.20.0/24 | 192.168.20.1    | User workstations       | Planned |
|      30 | SERVERS    | 192.168.30.0/24 | 192.168.30.1    | Infrastructure services | Planned |
|      40 | GUEST      | 192.168.40.0/24 | 192.168.40.1    | Guest devices           | Planned |
|      99 | NATIVE     | N/A             | N/A             | Native trunk VLAN       | Planned |
|     999 | BLACKHOLE  | N/A             | N/A             | Unused switch ports     | Planned |

---

# VLAN Descriptions

## VLAN 10 — MANAGEMENT

### Purpose

Dedicated management network used exclusively for infrastructure administration.

### Typical Devices

* Routers
* Switches
* Management workstation
* Future infrastructure devices

### Characteristics

* Administrative access only.
* SSH management.
* Highest security level.
* No end-user traffic.

---

## VLAN 20 — USERS

### Purpose

Primary network for user devices.

### Typical Devices

* Desktop computers
* Laptops
* Test clients
* Virtual machines

### Characteristics

* General user traffic.
* Internet access through the enterprise router.
* Access to authorized internal services.

---

## VLAN 30 — SERVERS

### Purpose

Dedicated network for infrastructure services.

### Typical Devices

* DHCP Server
* DNS Server
* Syslog Server
* Monitoring systems
* File servers
* Virtual servers

### Characteristics

* Restricted access.
* Enterprise services.
* Centralized infrastructure.

---

## VLAN 40 — GUEST

### Purpose

Isolated network for guest devices.

### Characteristics

* Limited connectivity.
* No administrative access.
* No direct access to management or server networks unless explicitly configured.

---

## VLAN 99 — NATIVE

### Purpose

Native VLAN used exclusively for IEEE 802.1Q trunk links.

### Design Rules

* No end devices connected.
* Reserved for trunk operation.
* Never used for user traffic.

---

## VLAN 999 — BLACKHOLE

### Purpose

Security VLAN for unused switch interfaces.

### Characteristics

* No Layer 3 gateway.
* No network services.
* Administratively disabled ports whenever possible.

---

# VLAN Numbering Strategy

The laboratory follows a structured numbering scheme.

| VLAN Range | Usage                                          |
| ---------- | ---------------------------------------------- |
| 1          | Default VLAN (not used for production traffic) |
| 10–49      | Production VLANs                               |
| 50–89      | Reserved for future laboratory expansion       |
| 90–98      | Reserved                                       |
| 99         | Native VLAN                                    |
| 100–998    | Future enterprise services                     |
| 999        | Blackhole VLAN                                 |

---

# Reserved VLANs

The following VLAN IDs are reserved for future releases.

| VLAN ID | Planned Usage            |
| ------: | ------------------------ |
|      50 | Voice                    |
|      60 | Wireless                 |
|      70 | IoT                      |
|      80 | Security                 |
|      90 | DMZ                      |
|     100 | Infrastructure Expansion |

These assignments may evolve as the laboratory grows.

---

# Inter-VLAN Routing

Inter-VLAN communication will be implemented during future releases.

The initial routing architecture will use:

* Router-on-a-Stick
* IEEE 802.1Q encapsulation
* Layer 3 gateways hosted on R1

Future releases may incorporate multilayer switching if additional hardware becomes available.

---

# Security Policies

The following security policies apply to the VLAN architecture.

## Management VLAN

* SSH only.
* Administrative devices only.
* Restricted access.

---

## Native VLAN

* Reserved exclusively for trunk links.
* No user devices.
* No application traffic.

---

## Blackhole VLAN

* All unused switch interfaces assigned to VLAN 999.
* Interfaces administratively shut down whenever possible.

---

## Access Ports

* One VLAN per access port.
* No dynamic trunk negotiation unless required for laboratory exercises.

---

## Trunk Links

* Explicit trunk configuration.
* Allowed VLAN list configured manually.
* Native VLAN explicitly defined.

---

# Future Expansion

The VLAN architecture has been designed to support additional technologies including:

* Voice VLANs
* Wireless infrastructure
* Guest wireless access
* IoT segmentation
* Server farms
* Security zones
* DMZ environments
* Laboratory-specific VLANs

No structural redesign should be required as the laboratory expands.

---

# Verification

Future implementation episodes will verify:

* VLAN creation
* VLAN assignment
* Access port configuration
* Trunk configuration
* Native VLAN operation
* Inter-VLAN communication
* Security policies
* Connectivity tests

Verification procedures will be documented in the corresponding laboratory episodes.

---

# References

* Cisco Enterprise Lab Documentation
* IEEE 802.1Q Standard
* Cisco Enterprise Campus Design Best Practices

---

# Change History

| Version | Date    | Description                           |
| ------- | ------- | ------------------------------------- |
| v0.1.0  | 2026-08 | Initial VLAN architecture and design. |
