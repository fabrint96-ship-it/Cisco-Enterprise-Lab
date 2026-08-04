# SOFTWARE_INVENTORY.md

# Software Inventory

## Purpose

This document provides a complete inventory of all software used to build, manage, document, maintain and expand Cisco Enterprise Lab.

It serves as the authoritative reference for the operating systems, networking software, administration tools, documentation utilities and future technologies used throughout the project.

---

# Inventory Scope

This inventory includes:

* Operating systems
* Cisco operating systems
* Administration software
* Development tools
* Documentation tools
* Network analysis tools
* Backup and file transfer utilities
* Automation software
* Virtualization software
* Future software planned for laboratory expansion

---

# Operating Systems

## Management Workstation

| Software   | Version | Purpose                           | Status |
| ---------- | ------- | --------------------------------- | ------ |
| Windows 11 | Current | Laboratory management workstation | Active |

---

## Cisco Operating Systems

| Device | Operating System   | Version                  | Status |
| ------ | ------------------ | ------------------------ | ------ |
| R1     | Cisco IOS XE       | 16.6.4                   | Active |
| R2     | Cisco IOS          | 15.x                     | Active |
| SW1    | Cisco Catalyst IOS | Device Installed Version | Active |
| SW2    | Cisco Catalyst IOS | Device Installed Version | Active |

> The exact switch IOS versions will be documented after collecting the output of `show version` during the Base Configuration episode.

---

# Device Administration Software

| Software         | Purpose                             | Status |
| ---------------- | ----------------------------------- | ------ |
| PuTTY            | Console and SSH administration      | Active |
| Windows Terminal | PowerShell and Git terminal         | Active |
| PowerShell       | Local administration and automation | Active |

---

# Development Tools

| Software           | Purpose                              | Status |
| ------------------ | ------------------------------------ | ------ |
| Visual Studio Code | Documentation and project management | Active |
| Git                | Version control                      | Active |
| GitHub             | Remote repository hosting            | Active |

---

# Documentation Tools

| Software               | Purpose                 | Status  |
| ---------------------- | ----------------------- | ------- |
| Markdown               | Technical documentation | Active  |
| draw.io (diagrams.net) | Network diagrams        | Planned |
| PDF Viewer             | Documentation review    | Active  |

---

# Network Analysis Tools

| Software         | Purpose                              | Status  |
| ---------------- | ------------------------------------ | ------- |
| Wireshark        | Packet capture and protocol analysis | Planned |
| Nmap             | Network discovery and auditing       | Planned |
| Angry IP Scanner | Network scanning                     | Planned |

---

# File Transfer and Backup

| Software | Purpose                               | Status  |
| -------- | ------------------------------------- | ------- |
| Tftpd64  | Configuration backup and IOS transfer | Planned |
| WinSCP   | SCP/SFTP file transfer                | Planned |

---

# Automation

The following software may be incorporated as the laboratory evolves.

| Software   | Purpose                   | Status  |
| ---------- | ------------------------- | ------- |
| Python     | Network automation        | Planned |
| Ansible    | Infrastructure automation | Planned |
| Cisco APIs | Device automation         | Planned |

---

# Virtualization

Future laboratory releases may incorporate virtualization technologies.

| Software           | Purpose                      | Status  |
| ------------------ | ---------------------------- | ------- |
| VirtualBox         | Virtual machines             | Planned |
| VMware Workstation | Virtual infrastructure       | Planned |
| Proxmox VE         | Enterprise virtualization    | Planned |
| Docker             | Containerized services       | Planned |
| GNS3               | Network emulation            | Planned |
| EVE-NG             | Enterprise network emulation | Planned |

---

# Future Enterprise Software

Depending on future laboratory requirements, additional software may be introduced, including:

* LibreNMS
* Zabbix
* Grafana
* Prometheus
* Graylog
* Cisco Packet Tracer
* Cisco Modeling Labs (CML)
* Microsoft Visio

Any new software incorporated into the laboratory must be documented in this inventory before becoming part of the official project.

---

# Software Standards

The following standards apply to all software used within Cisco Enterprise Lab:

* Only officially supported software should be used whenever possible.
* All software must be documented before being introduced into the laboratory.
* Software versions should be recorded when they are relevant to reproducibility.
* Free and open-source software is preferred when it satisfies the project requirements.
* Administrative software should be kept up to date.
* Laboratory documentation must remain compatible with the software versions listed in this inventory.

---

# Maintenance

This inventory shall be updated whenever:

* A new administration tool is introduced.
* A Cisco IOS or IOS XE version changes.
* A new virtualization platform is added.
* New automation tools are incorporated.
* Existing software is removed from the project.

---

# Inventory Summary

| Category                     | Items |
| ---------------------------- | ----: |
| Operating Systems            |     5 |
| Administration Tools         |     3 |
| Development Tools            |     3 |
| Documentation Tools          |     3 |
| Network Analysis Tools       |     3 |
| Backup & File Transfer Tools |     2 |
| Automation Tools             |     3 |
| Virtualization Platforms     |     6 |
| Planned Enterprise Tools     |     7 |

---

# References

* Cisco IOS Documentation
* Cisco IOS XE Documentation
* Git Documentation
* GitHub Documentation
* PuTTY Documentation
* Microsoft Windows Documentation

---

# Change History

| Version | Date    | Description                                          |
| ------- | ------- | ---------------------------------------------------- |
| v0.1.0  | 2026-08 | Initial software inventory for Cisco Enterprise Lab. |
