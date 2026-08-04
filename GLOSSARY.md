# GLOSSARY.md

# Glossary

## Purpose

This glossary defines the terminology used throughout **Cisco Enterprise Lab**.

Its purpose is to provide a common vocabulary for networking concepts, Cisco technologies, project documentation, operational procedures and version control used within this repository.

Definitions are concise, technically accurate and aligned with Cisco documentation whenever possible.

---

# A

## AAA

**Authentication, Authorization and Accounting.** A security framework used to control administrative access, user permissions and activity logging.

---

## ACL

**Access Control List.** A set of permit and deny rules used to filter network traffic.

---

## Administrative Distance (AD)

A value used by Cisco routers to determine the preferred routing source when multiple routes to the same destination exist.

---

## ARP

**Address Resolution Protocol.** Resolves IPv4 addresses into MAC addresses within the local network.

---

## Access Port

A switch port assigned to a single VLAN.

---

# B

## Backup

A copy of a device configuration or project documentation used to restore the laboratory to a known operational state.

---

## BPDU

**Bridge Protocol Data Unit.** Control messages exchanged by switches participating in the Spanning Tree Protocol.

---

## BPDU Guard

A Layer 2 security feature that disables a switch port if unexpected BPDUs are received.

---

## Broadcast Domain

A logical network segment in which broadcast traffic is propagated to all connected devices.

---

# C

## Catalyst

Cisco's family of enterprise Ethernet switches.

---

## Cisco IOS

Cisco Internetwork Operating System used by many Cisco routers and switches.

---

## Cisco IOS XE

Cisco's modular operating system used by modern enterprise routers and switches.

---

## Configuration Register

A router parameter that controls the boot process and startup behavior.

---

## Console Port

A physical interface used for direct local administration of a Cisco device.

---

## Crossover Cable

An Ethernet cable historically used to directly connect similar devices. Modern Cisco devices typically support Auto-MDIX, eliminating the need for crossover cables in most scenarios.

---

# D

## Default Gateway

The router interface used by hosts to reach networks outside their local subnet.

---

## DHCP

**Dynamic Host Configuration Protocol.** Automatically assigns IP configuration to network devices.

---

## DNS

**Domain Name System.** Resolves domain names into IP addresses.

---

## Duplex

The communication mode of an Ethernet interface.

Possible values:

* Half Duplex
* Full Duplex

---

# E

## Enterprise Network

A business network designed to provide reliable, secure and scalable connectivity.

---

## EtherChannel

Cisco technology that combines multiple physical Ethernet links into a single logical interface.

---

## Evidence

Artifacts collected to verify successful implementation, including screenshots, command outputs and connectivity tests.

---

# F

## Factory Reset

The process of restoring a device to its default configuration.

---

## Feature Branch

A Git branch used to develop a specific laboratory episode or functionality.

---

## Foundation

The initial release of Cisco Enterprise Lab responsible for preparing the repository, project structure and documentation.

---

# G

## Git

A distributed version control system used to manage the complete history of the project.

---

## GitHub

The remote platform hosting the project repository.

---

## Gateway

A network device that forwards traffic between different networks.

---

# H

## Hostname

The unique name assigned to a network device.

---

## Hotfix

A Git branch created to apply an urgent correction to a stable release.

---

# I

## Interface

A physical or logical connection used by a network device to send and receive traffic.

---

## IOS

See **Cisco IOS**.

---

## IOS XE

See **Cisco IOS XE**.

---

## IPv4

Internet Protocol version 4.

---

## IPv6

Internet Protocol version 6.

---

# L

## Layer 2

The Data Link layer of the OSI model.

Responsible for switching and MAC addressing.

---

## Layer 3

The Network layer of the OSI model.

Responsible for routing and logical addressing.

---

## Least Privilege

A security principle stating that users should receive only the permissions required to perform their tasks.

---

## Lab Episode (EP)

A self-contained implementation stage within Cisco Enterprise Lab.

Each episode includes planning, implementation, verification, documentation, backup and validation.

---

# M

## MAC Address

A unique hardware identifier assigned to a network interface.

---

## Management Network

A dedicated network used exclusively for infrastructure administration.

---

## Markdown

The lightweight markup language used for all project documentation.

---

## MOTD Banner

A message displayed before user authentication.

---

# N

## NAT

**Network Address Translation.** Translates private IP addresses into public addresses or between different address spaces.

---

## Native VLAN

The VLAN used for untagged traffic on an IEEE 802.1Q trunk.

---

## NTP

**Network Time Protocol.** Synchronizes the clocks of network devices.

---

# O

## OSPF

**Open Shortest Path First.** A link-state dynamic routing protocol widely used in enterprise networks.

---

## OSI Model

A seven-layer conceptual model used to describe network communications.

---

# P

## Patch Cable

An Ethernet cable used to interconnect network devices.

---

## Port Security

A Cisco Layer 2 security feature that restricts the MAC addresses allowed on a switch port.

---

## Pull Request

A GitHub mechanism used to review and merge changes into another branch.

---

# R

## Repository

The complete version-controlled project stored in Git.

---

## ROMMON

**ROM Monitor.** A low-level recovery environment available on Cisco routers for password recovery, software recovery and troubleshooting.

---

## Router-on-a-Stick

An inter-VLAN routing design using a single router interface configured with multiple subinterfaces.

---

## Routing Table

A table maintained by a router containing known network destinations and forwarding information.

---

## RSTP

**Rapid Spanning Tree Protocol.** An enhanced version of STP providing faster convergence.

---

# S

## Semantic Versioning

A versioning convention using the format:

Major.Minor.Patch

Example:

```
v1.2.0
```

---

## SSH

**Secure Shell.** An encrypted protocol used for secure remote administration.

---

## Startup Configuration

The configuration stored in non-volatile memory and loaded during device startup.

---

## Running Configuration

The active configuration currently executing in device memory.

---

## STP

**Spanning Tree Protocol.** A Layer 2 protocol used to prevent switching loops.

---

## Subnet

A logical subdivision of an IP network.

---

## Switch

A Layer 2 network device responsible for forwarding Ethernet frames based on MAC addresses.

---

## Syslog

A standard protocol used for centralized event logging.

---

# T

## Telnet

An unencrypted protocol used for remote administration.

Its use is discouraged except for educational demonstrations.

---

## Topology

The physical or logical arrangement of devices and connections within a network.

---

## Trunk

A switch port capable of carrying traffic for multiple VLANs simultaneously.

---

# V

## Validation

The final verification confirming that all objectives of a laboratory episode have been successfully completed.

---

## Version Control

The process of tracking changes to project files using Git.

---

## VLAN

**Virtual Local Area Network.** A logical segmentation of a Layer 2 network.

---

## VTP

**VLAN Trunking Protocol.** A Cisco protocol used to distribute VLAN information between switches.

---

## VTY

**Virtual Teletype Lines.** Virtual terminal lines used for remote administrative access.

---

# W

## Workstation

The administrative computer used to manage Cisco Enterprise Lab.

---

## WAN

**Wide Area Network.** A network that connects geographically separated locations.

---

# Change History

| Version | Date    | Description       |
| ------- | ------- | ----------------- |
| v0.1.0  | 2026-08 | Initial glossary. |
