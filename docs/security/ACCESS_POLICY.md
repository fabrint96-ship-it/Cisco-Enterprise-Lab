# ACCESS_POLICY.md

# Access Policy

## Purpose

This document defines the administrative access policies for Cisco Enterprise Lab.

Its purpose is to establish standardized procedures for accessing, managing and protecting all network devices throughout the laboratory.

These policies ensure consistency, improve security and provide a foundation for future enterprise authentication mechanisms.

---

# Scope

This policy applies to:

* All Cisco routers.
* All Cisco switches.
* The management workstation.
* Local console access.
* Remote administrative access.
* Future infrastructure components integrated into the laboratory.

Every laboratory implementation shall comply with this policy unless an episode explicitly requires a different configuration for educational purposes.

---

# Access Principles

Administrative access throughout the laboratory shall follow the following principles:

* Secure by default.
* Least privilege.
* Authentication before authorization.
* Local management before remote management.
* Standardized configuration.
* Full traceability through documentation and version control.

---

# Authorized Access Methods

The following administrative access methods are approved.

| Access Method  | Status     | Notes                                             |
| -------------- | ---------- | ------------------------------------------------- |
| Console        | Approved   | Primary recovery and initial configuration method |
| SSH Version 2  | Approved   | Standard remote management protocol               |
| Telnet         | Restricted | Used only for specific educational demonstrations |
| Web Management | Disabled   | Not used unless explicitly required               |
| AUX Port       | Disabled   | Not used in the laboratory                        |

---

# Administrative Access Order

When managing a device, the preferred order is:

1. SSH
2. Console
3. Recovery Mode (ROMMON or Boot Loader, when required)

Telnet should never be selected when SSH is available.

---

# Administrative Accounts

Every device shall contain at least one local administrative account.

Minimum requirements:

* Unique username.
* Privilege level 15 for the primary administrator.
* Secure password.
* Encrypted password storage whenever supported.

Future releases may introduce additional accounts with different privilege levels for demonstration purposes.

---

# Privileged EXEC Access

Privileged EXEC mode shall be protected using:

* `enable secret`

The `enable password` command shall not be used except when comparing legacy and modern configurations during dedicated laboratory exercises.

---

# Authentication

During the initial releases, authentication is performed locally using the device configuration.

Future releases may integrate:

* AAA
* TACACS+
* RADIUS

These technologies will be documented before implementation.

---

# Remote Access Requirements

Remote administrative access shall satisfy the following requirements:

* SSH Version 2.
* Local authentication.
* Secure passwords.
* Login banner displayed before authentication.
* Automatic session timeout after inactivity.
* VTY lines restricted to SSH.

---

# Console Access Requirements

Console sessions shall include:

* Local authentication.
* Session timeout.
* Logging synchronization.
* Standard administrative configuration.

Console access is considered the primary recovery mechanism for all infrastructure devices.

---

# Physical Access

The laboratory owner is responsible for controlling physical access to all equipment.

Physical access includes:

* Routers.
* Switches.
* Console cables.
* Management workstation.
* Configuration backups.

Equipment should remain disconnected from unauthorized users whenever possible.

---

# Session Management

Administrative sessions should follow these operational practices:

* Log out after completing administrative tasks.
* Avoid leaving privileged sessions unattended.
* Save configurations after verified changes.
* Record significant modifications through Git commits.

---

# Access Logging

Although the initial releases do not implement centralized logging, future versions may record administrative events using:

* Syslog.
* AAA Accounting.
* TACACS+ Accounting.
* RADIUS Accounting.

---

# Emergency Access

If remote administration becomes unavailable:

1. Use the console connection.
2. Recover administrative access.
3. Verify the running configuration.
4. Restore the latest backup if necessary.
5. Document the incident within the project.

---

# Future Enhancements

Future releases may include:

* AAA Authentication
* TACACS+
* RADIUS
* Public Key Authentication
* Role-Based Access Control (RBAC)
* Multi-factor Authentication (MFA) concepts
* Centralized identity management

These technologies will be introduced progressively following the project roadmap.

---

# Compliance

An implementation is considered compliant with this policy when:

* SSH is configured correctly.
* Telnet is disabled unless required by the current laboratory exercise.
* Administrative accounts follow the password policy.
* Privileged EXEC mode is protected using `enable secret`.
* Session timeout is configured.
* Login banners are displayed.
* Administrative access has been verified successfully.

---

# References

* SECURITY_POLICY.md
* PASSWORD_POLICY.md
* LAB_STANDARDS.md
* Cisco IOS Security Configuration Guide

---

# Change History

| Version | Date    | Description                                    |
| ------- | ------- | ---------------------------------------------- |
| v0.1.0  | 2026-08 | Initial version of the Access Policy document. |
