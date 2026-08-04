# IP_ADDRESSING_PLAN.md

# IP Addressing Plan

## Purpose

This document defines the IPv4 addressing scheme used throughout Cisco Enterprise Lab.

The addressing plan provides a structured, scalable and easy-to-manage network addressing model that supports all laboratory scenarios developed during the project.

The design follows enterprise networking best practices while remaining simple enough for learning and troubleshooting.

---

# Design Principles

The addressing plan follows these principles:

* Use only RFC1918 private IPv4 address space.
* Allocate one subnet per VLAN.
* Reserve dedicated subnets for point-to-point WAN links.
* Maintain consistent default gateway addressing.
* Leave sufficient space for future expansion.
* Keep the addressing scheme simple and predictable.

---

# IPv4 Address Space

The laboratory uses the following private address ranges.

| Purpose                  | Address Space  |
| ------------------------ | -------------- |
| LAN Networks             | 192.168.0.0/16 |
| Point-to-Point WAN Links | 10.0.0.0/24    |

---

# LAN Networks

## VLAN 10 – Management

| Property          | Value           |
| ----------------- | --------------- |
| Network           | 192.168.10.0/24 |
| Subnet Mask       | 255.255.255.0   |
| Default Gateway   | 192.168.10.1    |
| Broadcast Address | 192.168.10.255  |
| Usable Hosts      | 254             |

### Intended Devices

* Routers
* Switches
* Management Workstation
* Future infrastructure devices

---

## VLAN 20 – Users

| Property          | Value           |
| ----------------- | --------------- |
| Network           | 192.168.20.0/24 |
| Subnet Mask       | 255.255.255.0   |
| Default Gateway   | 192.168.20.1    |
| Broadcast Address | 192.168.20.255  |
| Usable Hosts      | 254             |

### Intended Devices

* Desktop computers
* Laptops
* End-user devices

---

## VLAN 30 – Servers

| Property          | Value           |
| ----------------- | --------------- |
| Network           | 192.168.30.0/24 |
| Subnet Mask       | 255.255.255.0   |
| Default Gateway   | 192.168.30.1    |
| Broadcast Address | 192.168.30.255  |
| Usable Hosts      | 254             |

### Intended Devices

* DHCP Server
* Syslog Server
* NTP Server
* Monitoring Server
* Future application servers

---

## VLAN 40 – Guest

| Property          | Value           |
| ----------------- | --------------- |
| Network           | 192.168.40.0/24 |
| Subnet Mask       | 255.255.255.0   |
| Default Gateway   | 192.168.40.1    |
| Broadcast Address | 192.168.40.255  |
| Usable Hosts      | 254             |

### Intended Devices

* Guest devices
* Temporary clients

---

# Reserved VLAN Networks

The following subnets are reserved for future laboratory expansion.

| VLAN | Network         | Purpose  |
| ---- | --------------- | -------- |
| 50   | 192.168.50.0/24 | Reserved |
| 60   | 192.168.60.0/24 | Reserved |
| 70   | 192.168.70.0/24 | Reserved |
| 80   | 192.168.80.0/24 | Reserved |
| 90   | 192.168.90.0/24 | Reserved |

---

# WAN Addressing

Point-to-point connections use /30 subnets.

| Link   | Network      | Mask            | Host A    | Host B    |
| ------ | ------------ | --------------- | --------- | --------- |
| WAN-01 | 10.0.0.0/30  | 255.255.255.252 | 10.0.0.1  | 10.0.0.2  |
| WAN-02 | 10.0.0.4/30  | 255.255.255.252 | 10.0.0.5  | 10.0.0.6  |
| WAN-03 | 10.0.0.8/30  | 255.255.255.252 | 10.0.0.9  | 10.0.0.10 |
| WAN-04 | 10.0.0.12/30 | 255.255.255.252 | 10.0.0.13 | 10.0.0.14 |

Additional WAN links will continue sequentially within the 10.0.0.0/24 range.

---

# Address Allocation Standards

The following addressing convention applies to every subnet.

| Address     | Purpose                |
| ----------- | ---------------------- |
| .1          | Default Gateway        |
| .2 – .20    | Infrastructure Devices |
| .21 – .49   | Network Services       |
| .50 – .99   | Static Hosts           |
| .100 – .199 | DHCP Pool              |
| .200 – .239 | Reserved               |
| .240 – .254 | Future Expansion       |

---

# Infrastructure Addressing

## Routers

| Device | Management IP |
| ------ | ------------- |
| R1     | 192.168.10.1  |
| R2     | 192.168.10.2  |

---

## Switches

| Device | Management IP |
| ------ | ------------- |
| SW1    | 192.168.10.11 |
| SW2    | 192.168.10.12 |

---

## Management Workstation

| Device                | Address                                     |
| --------------------- | ------------------------------------------- |
| Windows Management PC | 192.168.10.100 (Static or DHCP Reservation) |

---

# DHCP Allocation

DHCP pools will begin at:

| VLAN       | DHCP Range                      |
| ---------- | ------------------------------- |
| Management | Reserved (normally static)      |
| Users      | 192.168.20.100 – 192.168.20.199 |
| Servers    | Static addressing               |
| Guest      | 192.168.40.100 – 192.168.40.199 |

---

# Future IPv6 Plan

IPv6 will be introduced in a later release.

Reserved documentation sections:

* Global Unicast Addressing
* Link-Local Addressing
* SLAAC
* DHCPv6
* OSPFv3

---

# Design Rationale

This addressing plan was selected because it:

* Is easy to understand.
* Is simple to troubleshoot.
* Separates network functions by VLAN.
* Supports future expansion without renumbering.
* Reflects common enterprise addressing practices.
* Provides predictable gateway and infrastructure addressing.

---

# References

* RFC 1918 — Address Allocation for Private Internets
* Cisco Enterprise Campus Design Guidelines

---

# Change History

| Version | Date    | Description                   |
| ------- | ------- | ----------------------------- |
| v0.1.0  | 2026-08 | Initial IPv4 addressing plan. |
