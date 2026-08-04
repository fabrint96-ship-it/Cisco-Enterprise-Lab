Perfecto. A partir de este punto seguiré tu formato habitual: **documentos completos, listos para copiar al archivo, sin añadir mejoras ni cambiar la metodología**.

---

# DEVICE_INVENTORY.md

# Device Inventory

## Purpose

This document provides a complete inventory of all physical networking equipment used in Cisco Enterprise Lab.

The inventory serves as the authoritative reference for identifying, managing, maintaining and expanding the laboratory infrastructure.

Every physical device incorporated into the laboratory must be recorded in this document.

---

# Inventory Summary

| Category                | Quantity |
| ----------------------- | -------: |
| Routers                 |        2 |
| Switches                |        2 |
| Management Workstations |        1 |
| Console Cables          |        1 |
| Ethernet Patch Cables   |        8 |
| Total Network Devices   |        4 |

---

# Network Devices

## R1

| Property          | Value                      |
| ----------------- | -------------------------- |
| Hostname          | R1                         |
| Manufacturer      | Cisco                      |
| Model             | ISR4221                    |
| Device Type       | Integrated Services Router |
| Operating System  | Cisco IOS XE               |
| Software Version  | 16.6.4                     |
| Primary Role      | Enterprise Router          |
| Management Method | Console / SSH              |
| Current Status    | Operational                |

### Responsibilities

* Enterprise routing
* Inter-VLAN routing
* Network services
* DHCP
* NAT
* ACL
* SSH management

---

## R2

| Property          | Value                                   |
| ----------------- | --------------------------------------- |
| Hostname          | R2                                      |
| Manufacturer      | Cisco                                   |
| Model             | 2951 ISR                                |
| Device Type       | Integrated Services Router              |
| Operating System  | Cisco IOS                               |
| Software Version  | 15.x                                    |
| Primary Role      | Secondary Router and Routing Laboratory |
| Management Method | Console / SSH                           |
| Current Status    | Operational                             |

### Responsibilities

* Static routing
* Dynamic routing
* Routing laboratory
* Enterprise routing scenarios
* Routing redundancy exercises

---

## SW1

| Property          | Value                 |
| ----------------- | --------------------- |
| Hostname          | SW1                   |
| Manufacturer      | Cisco                 |
| Model             | Catalyst 2960+48PST-S |
| Device Type       | Layer 2 Switch        |
| Operating System  | Cisco Catalyst IOS    |
| Primary Role      | Primary Access Switch |
| Management Method | Console / SSH         |
| Current Status    | Operational           |

### Responsibilities

* VLAN implementation
* Trunk links
* Access ports
* Layer 2 switching
* STP
* EtherChannel

---

## SW2

| Property          | Value                   |
| ----------------- | ----------------------- |
| Hostname          | SW2                     |
| Manufacturer      | Cisco                   |
| Model             | Catalyst 2960S-24PS-L   |
| Device Type       | Layer 2 Switch          |
| Operating System  | Cisco Catalyst IOS      |
| Primary Role      | Secondary Access Switch |
| Management Method | Console /SSH            |
| Current Status    | Operational             |

### Responsibilities

* Secondary switching
* VLAN implementation
* Trunk links
* STP
* EtherChannel
* Redundancy laboratory

---

# Management Workstation

| Property          | Value                     |
| ----------------- | ------------------------- |
| Device Type       | Personal Computer         |
| Operating System  | Windows 11                |
| Primary Purpose   | Laboratory Administration |
| Terminal Emulator | PuTTY                     |
| IDE               | Visual Studio Code        |
| Version Control   | Git                       |
| Remote Repository | GitHub                    |

### Responsibilities

* Device configuration
* Documentation
* SSH administration
* Console administration
* Backup management
* Version control
* Project development

---

# Device Naming

| Device                | Hostname |
| --------------------- | -------- |
| Cisco ISR4221         | R1       |
| Cisco 2951 ISR        | R2       |
| Catalyst 2960+48PST-S | SW1      |
| Catalyst 2960S-24PS-L | SW2      |

---

# Current Laboratory Topology

The current laboratory contains:

* Two enterprise routers.
* Two enterprise switches.
* One management workstation.

The infrastructure is sufficient to implement:

* Enterprise switching
* Enterprise routing
* Inter-VLAN routing
* Routing protocols
* Network services
* Enterprise security
* Troubleshooting laboratories

---

# Device Status

| Device | Status      | Notes                                     |
| ------ | ----------- | ----------------------------------------- |
| R1     | Operational | Factory reset and ready for configuration |
| R2     | Operational | Factory reset and ready for configuration |
| SW1    | Operational | Factory reset and ready for configuration |
| SW2    | Operational | Factory reset and ready for configuration |

---

# Planned Hardware Expansion

The current architecture supports future integration of additional devices without structural modifications.

Potential future hardware includes:

* Additional Cisco routers
* Additional Cisco switches
* Cisco Wireless Access Points
* Cisco Firewall appliances
* Windows Server
* Linux Server
* NAS storage
* Raspberry Pi
* VMware or Proxmox virtualization host

New devices will be added to this inventory when incorporated into the laboratory.

---

# Inventory Maintenance

The inventory must be updated whenever:

* A device is added.
* A device is removed.
* Hardware is replaced.
* Device information changes.
* Software versions are upgraded.

Maintaining an accurate inventory is considered mandatory for the long-term management of Cisco Enterprise Lab.

---

# References

* PROJECT_INFO.md
* LAB_ARCHITECTURE.md
* SOFTWARE_INVENTORY.md
* CABLE_INVENTORY.md

---

# Change History

| Version | Date    | Description               |
| ------- | ------- | ------------------------- |
| v0.1.0  | 2026-08 | Initial device inventory. |
