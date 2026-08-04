# CABLE_INVENTORY.md

# Cable Inventory

## Purpose

This document provides a complete inventory of the cables and physical connectivity accessories used in Cisco Enterprise Lab.

Maintaining an accurate cable inventory simplifies laboratory planning, equipment installation, troubleshooting and future expansion.

The inventory should be updated whenever cables are added, replaced or removed.

---

# Inventory Overview

| Category              | Quantity | Status      |
| --------------------- | -------: | ----------- |
| Console Cables        |        1 | Operational |
| Ethernet Patch Cables |        8 | Operational |
| Power Cables          |        4 | Operational |

---

# Console Cables

Console cables are used for the initial configuration, recovery and local administration of Cisco devices.

| Item                       | Specification                | Quantity | Purpose                  | Status      |
| -------------------------- | ---------------------------- | -------: | ------------------------ | ----------- |
| USB to RJ-45 Console Cable | USB-A to Cisco RJ-45 Console |        1 | Local console management | Operational |

### Usage

* Initial device configuration
* Password recovery
* ROMMON access
* Bootloader access
* Emergency recovery
* Local administration

---

# Ethernet Patch Cables

Ethernet patch cables provide Layer 1 connectivity between networking devices.

| Item                 | Category | Length | Quantity | Purpose                 | Status      |
| -------------------- | -------- | ------ | -------: | ----------------------- | ----------- |
| Ethernet Patch Cable | Cat6     | Mixed  |        8 | Network interconnection | Operational |

### Typical Connections

* Router ↔ Switch
* Switch ↔ Switch
* PC ↔ Switch
* Router ↔ Router
* Test devices

---

# Power Cables

Power cables supply electrical power to the laboratory equipment.

| Item              | Quantity | Purpose                               | Status      |
| ----------------- | -------: | ------------------------------------- | ----------- |
| Cisco Power Cable |        4 | Power supply for routers and switches | Operational |

---

# Current Laboratory Capacity

The available cabling supports the current laboratory hardware:

| Device                 |             Connections Required |
| ---------------------- | -------------------------------: |
| Router R1              |         1–2 Ethernet connections |
| Router R2              |         1–2 Ethernet connections |
| Switch SW1             |    Multiple Ethernet connections |
| Switch SW2             |    Multiple Ethernet connections |
| Management Workstation | Console and Ethernet connections |

The current cable inventory is sufficient for the initial laboratory topology.

---

# Cabling Standards

The following standards apply throughout the laboratory:

* Use Cat6 cables for all copper Ethernet connections.
* Avoid unnecessary cable length.
* Route cables to minimize clutter.
* Do not place cables under excessive tension.
* Avoid sharp bends.
* Disconnect cables by holding the connector, not the cable.
* Replace damaged cables immediately.
* Verify physical connectivity before troubleshooting higher network layers.

---

# Maintenance

Cable inspections should include:

* Connector condition
* Cable insulation
* Locking tab integrity
* Visible damage
* Proper operation after installation

Damaged cables should be removed from service and replaced.

---

# Future Expansion

The laboratory may incorporate additional connectivity hardware, including:

* Additional Cat6 patch cables
* Cat6a patch cables
* Fiber optic patch cables
* SFP transceivers
* DAC (Direct Attach Copper) cables
* Fiber cleaning tools
* Cable labels
* Cable management accessories
* Rack patch panels

These items will be added to this inventory as the laboratory evolves.

---

# Inventory Update Procedure

The inventory shall be updated whenever:

* New cables are purchased.
* Existing cables are replaced.
* Damaged cables are removed.
* New equipment requires additional cabling.
* Laboratory topology changes significantly.

---

# Responsibilities

The project owner is responsible for:

* Maintaining an accurate inventory.
* Ensuring all cables remain operational.
* Recording inventory changes.
* Verifying cable availability before implementing new laboratory scenarios.

---

# References

* DEVICE_INVENTORY.md
* LAB_ARCHITECTURE.md
* NETWORK_TOPOLOGY.md

---

# Change History

| Version | Date    | Description              |
| ------- | ------- | ------------------------ |
| v0.1.0  | 2026-08 | Initial cable inventory. |
