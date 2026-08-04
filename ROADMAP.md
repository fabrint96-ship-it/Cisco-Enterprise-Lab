# ROADMAP.md

# Roadmap

## Purpose

This document defines the long-term development plan for **Cisco Enterprise Lab**.

The roadmap provides a structured sequence of releases and development episodes (EP), ensuring that the laboratory evolves progressively while maintaining technical consistency, comprehensive documentation and professional engineering practices.

Each episode represents a complete implementation milestone and must be fully documented, verified and version controlled before the next episode begins.

---

# Development Strategy

The laboratory follows an **episode-based incremental development model**.

Every episode includes:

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

An episode is considered complete only after all phases have been successfully finished.

---

# Release Roadmap

## Release v0.1.0 — Foundation

### EP-00 — Foundation

**Objectives**

* Create the GitHub repository.
* Initialize the local project.
* Define the project architecture.
* Create the project structure.
* Create the documentation structure.
* Write the initial documentation.
* Define project standards.
* Validate the Foundation release.

**Deliverables**

* Project repository.
* Documentation framework.
* Project standards.
* Initial inventory.
* Architecture documentation.

---

## Release v0.2.0 — Base Infrastructure

### EP-01 — Base Configuration

**Objectives**

* Configure hostnames.
* Configure administrative accounts.
* Configure secure passwords.
* Configure SSH.
* Configure console access.
* Configure VTY access.
* Configure login banners.
* Configure management settings.
* Save and verify configurations.

**Deliverables**

* Secure baseline configuration for all devices.

---

### EP-02 — Management Network

**Objectives**

* Design the management network.
* Configure management interfaces.
* Configure management VLAN.
* Configure remote administration.
* Verify secure management connectivity.

**Deliverables**

* Operational management network.

---

## Release v0.3.0 — Enterprise Switching

### EP-03 — VLAN Implementation

**Objectives**

* Create VLANs.
* Configure access ports.
* Configure trunk ports.
* Verify VLAN communication.

**Deliverables**

* Operational VLAN infrastructure.

---

### EP-04 — Layer 2 Services

**Objectives**

* Configure Rapid Spanning Tree.
* Configure EtherChannel.
* Configure native VLAN.
* Secure unused ports.
* Verify Layer 2 redundancy.

**Deliverables**

* Enterprise Layer 2 switching environment.

---

## Release v0.4.0 — Enterprise Routing

### EP-05 — Inter-VLAN Routing

**Objectives**

* Configure Router-on-a-Stick.
* Configure inter-VLAN communication.
* Verify routing between VLANs.

**Deliverables**

* Operational inter-VLAN routing.

---

### EP-06 — Static Routing

**Objectives**

* Configure static routes.
* Configure default routes.
* Configure floating static routes.
* Verify routing tables.

**Deliverables**

* Static routing infrastructure.

---

### EP-07 — Dynamic Routing

**Objectives**

* Configure OSPF.
* Advertise networks.
* Verify neighbor relationships.
* Validate routing convergence.

**Deliverables**

* Enterprise dynamic routing.

---

## Release v0.5.0 — Network Services

### EP-08 — DHCP

**Objectives**

* Configure DHCP pools.
* Configure excluded addresses.
* Verify client addressing.

**Deliverables**

* Centralized DHCP service.

---

### EP-09 — NAT

**Objectives**

* Configure Static NAT.
* Configure Dynamic NAT.
* Configure PAT.
* Verify address translation.

**Deliverables**

* Operational NAT services.

---

### EP-10 — Infrastructure Services

**Objectives**

* Configure NTP.
* Configure Syslog.
* Configure SNMP.
* Configure logging.
* Verify service operation.

**Deliverables**

* Enterprise management services.

---

## Release v0.6.0 — Enterprise Security

### EP-11 — Layer 2 Security

**Objectives**

* Configure Port Security.
* Configure BPDU Guard.
* Configure Root Guard.
* Configure Storm Control.

**Deliverables**

* Protected switching infrastructure.

---

### EP-12 — Infrastructure Protection

**Objectives**

* Configure DHCP Snooping.
* Configure Dynamic ARP Inspection.
* Configure IP Source Guard.
* Verify security operation.

**Deliverables**

* Protected access layer.

---

### EP-13 — Access Control

**Objectives**

* Configure Standard ACLs.
* Configure Extended ACLs.
* Verify traffic filtering.

**Deliverables**

* Secure traffic control.

---

## Release v0.7.0 — Enterprise Operations

### EP-14 — Backup and Restore

**Objectives**

* Export configurations.
* Restore configurations.
* Validate backup procedures.

**Deliverables**

* Operational backup strategy.

---

### EP-15 — Monitoring

**Objectives**

* Monitor device health.
* Verify logs.
* Monitor interfaces.
* Verify network operation.

**Deliverables**

* Operational monitoring procedures.

---

### EP-16 — Troubleshooting

**Objectives**

* Diagnose Layer 1 issues.
* Diagnose Layer 2 issues.
* Diagnose Layer 3 issues.
* Diagnose security incidents.
* Apply structured troubleshooting.

**Deliverables**

* Troubleshooting methodology.

---

## Release v1.0.0 — Enterprise Laboratory

### EP-17 — Final Enterprise Deployment

**Objectives**

* Validate complete laboratory.
* Review documentation.
* Review inventory.
* Verify backups.
* Verify architecture.
* Produce Release v1.0.0.

**Deliverables**

* Complete enterprise networking laboratory.
* Stable Release v1.0.0.
* Complete technical documentation.

---

# Future Releases

After Release **v1.0.0**, the laboratory may continue evolving with additional enterprise technologies.

Possible future topics include:

* IPv6 Enterprise Networking
* Wireless LAN (WLAN)
* High Availability
* HSRP
* VRRP
* GLBP
* GRE Tunnels
* VPN Technologies
* AAA
* RADIUS
* TACACS+
* QoS
* Multicast
* Network Automation
* Python
* Ansible
* REST APIs
* NETCONF
* RESTCONF
* Cisco DNA Center
* Network Monitoring Platforms
* Virtualization
* GNS3
* EVE-NG
* Hybrid Physical and Virtual Laboratories

Future releases will follow the same methodology established during Foundation.

---

# Release Summary

| Release | Description           | Status      |
| ------- | --------------------- | ----------- |
| v0.1.0  | Foundation            | In Progress |
| v0.2.0  | Base Infrastructure   | Planned     |
| v0.3.0  | Enterprise Switching  | Planned     |
| v0.4.0  | Enterprise Routing    | Planned     |
| v0.5.0  | Network Services      | Planned     |
| v0.6.0  | Enterprise Security   | Planned     |
| v0.7.0  | Enterprise Operations | Planned     |
| v1.0.0  | Enterprise Laboratory | Planned     |

---

# Success Criteria

The roadmap will be considered successfully completed when:

* Every planned episode has been implemented.
* Every episode has been technically verified.
* Every episode has complete documentation.
* Every configuration has been backed up.
* Every implementation has been committed to Git.
* The laboratory operates as a complete enterprise networking environment using physical Cisco equipment.

---

# Change History

| Version | Date    | Description              |
| ------- | ------- | ------------------------ |
| v0.1.0  | 2026-08 | Initial project roadmap. |
