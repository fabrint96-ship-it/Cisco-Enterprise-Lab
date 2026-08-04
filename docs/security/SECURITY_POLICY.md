# SECURITY_POLICY.md

# Security Policy

## Purpose

This document defines the security baseline for Cisco Enterprise Lab.

Its purpose is to establish the minimum security requirements that every device, configuration and laboratory implementation must follow throughout the project.

The policy provides a consistent security framework while maintaining an environment suitable for learning, experimentation and professional infrastructure practices.

---

# Scope

This policy applies to:

* All Cisco routers.
* All Cisco switches.
* The management workstation.
* All administrative access methods.
* All laboratory configurations.
* All future infrastructure components incorporated into the project.

Every implementation performed during the project shall comply with this policy unless an episode explicitly requires a temporary exception for educational purposes.

---

# Security Objectives

Cisco Enterprise Lab is designed to achieve the following security objectives:

* Protect administrative access.
* Protect device configurations.
* Reduce unnecessary attack surface.
* Promote secure operational practices.
* Maintain configuration consistency.
* Preserve laboratory availability.
* Ensure configuration recoverability.
* Support future enterprise security technologies.

---

# Security Principles

The laboratory follows the following security principles.

## Security by Default

Every device shall be deployed using secure default configurations.

Security controls should be enabled from the beginning rather than added after deployment.

---

## Least Privilege

Administrative access shall be granted only to the level required to perform the intended task.

Future role-based access implementations should minimize unnecessary privileges.

---

## Defense in Depth

Security shall be implemented using multiple complementary controls rather than relying on a single protection mechanism.

Examples include:

* Authentication
* Secure management protocols
* Layer 2 protection
* Layer 3 filtering
* Configuration backups
* Operational procedures

---

## Configuration Consistency

Equivalent devices shall follow identical security standards whenever possible.

Consistency simplifies:

* Administration
* Troubleshooting
* Documentation
* Auditing
* Maintenance

---

## Verification Before Completion

Every security configuration must be verified before an episode is considered complete.

Verification shall include appropriate Cisco IOS verification commands and functional testing.

---

## Backup Before Change

Before applying significant configuration changes:

* Running configuration shall be saved.
* Startup configuration shall be backed up.
* Configuration exports shall be archived in the repository.

---

# Administrative Security

Administrative access shall comply with the following requirements.

## Local Authentication

Devices shall use locally configured administrative accounts unless another authentication mechanism is intentionally implemented during a specific laboratory episode.

---

## Privileged Access

Privileged EXEC mode shall be protected using:

* `enable secret`

The legacy `enable password` command shall not be used except for demonstration purposes.

---

## Password Protection

Administrative credentials shall comply with the project password policy.

Passwords should:

* Contain at least twelve characters.
* Include uppercase letters.
* Include lowercase letters.
* Include numbers.
* Include special characters.

---

## Password Storage

Project documentation shall never contain real passwords.

Only encrypted Cisco password hashes or placeholder credentials may appear within exported configurations or documentation.

---

# Remote Management

Remote device administration shall follow these standards.

## Approved Protocols

* SSH Version 2

---

## Restricted Protocols

The following protocols shall not be used unless explicitly required by a laboratory exercise:

* Telnet
* HTTP (unencrypted management)

---

## Session Management

Administrative sessions should:

* Require authentication.
* Display a login banner.
* Automatically terminate after inactivity.
* Be performed using secure protocols.

---

# Device Hardening

Every Cisco device shall be hardened according to the following baseline.

Minimum configuration includes:

* Unique hostname.
* Disable unnecessary services.
* Disable DNS lookup when not required.
* Configure secure administrative access.
* Configure encrypted privileged access.
* Configure login banner.
* Configure inactivity timeout.
* Save configuration after successful validation.

Additional hardening measures may be introduced in later releases.

---

# Layer 2 Security

The following technologies will be incorporated progressively into the laboratory.

* Port Security
* BPDU Guard
* Root Guard
* DHCP Snooping
* Dynamic ARP Inspection
* Storm Control
* Native VLAN isolation
* Unused port protection

These controls shall be documented and validated before deployment.

---

# Layer 3 Security

Layer 3 protection will progressively include:

* Standard ACLs
* Extended ACLs
* Infrastructure filtering
* Secure routing practices
* NAT security considerations

Future technologies will be documented as they are introduced.

---

# Management Security

The management network shall be logically separated from user traffic whenever possible.

Administrative protocols should include:

* SSH
* SCP
* SNMPv3
* Syslog
* NTP

Unencrypted management protocols shall be avoided.

---

# Logging and Monitoring

As the laboratory evolves, management services will include:

* Centralized Syslog
* Time synchronization through NTP
* SNMP monitoring
* Configuration version history using Git

Monitoring data should be retained for troubleshooting and operational verification.

---

# Configuration Management

Security-related configuration changes shall follow the project workflow.

Every change should include:

1. Design.
2. Implementation.
3. Verification.
4. Documentation.
5. Backup.
6. Git commit.

No security implementation is considered complete until all stages have been completed.

---

# Physical Security

The laboratory equipment should remain under the control of the project owner.

Recommended practices include:

* Prevent unauthorized physical access.
* Protect console cables when not in use.
* Maintain adequate ventilation.
* Avoid accidental disconnection of power or network cables.

---

# Future Security Technologies

Future releases may incorporate:

* AAA
* TACACS+
* RADIUS
* Public Key Authentication
* IPv6 Security
* Control Plane Protection
* Secure Management VLAN
* VPN Technologies
* Firewall Integration
* Cisco Identity Services concepts

These technologies will be implemented according to the project roadmap.

---

# Compliance

Every completed episode shall verify compliance with this policy.

If a laboratory exercise intentionally violates one or more security recommendations for educational purposes, the deviation shall be:

* Clearly documented.
* Limited to the scope of the exercise.
* Removed before the episode is finalized.

---

# Review

This policy shall be reviewed whenever:

* A major release is completed.
* New enterprise technologies are introduced.
* Security requirements significantly change.
* The laboratory architecture evolves.

---

# References

* Cisco Enterprise Lab documentation.
* Cisco Secure Configuration Guides.
* Cisco IOS Security Configuration Guide.
* NIST Cybersecurity Framework (conceptual reference).
* CIS Controls (conceptual reference).

---

# Change History

| Version | Date    | Description              |
| ------- | ------- | ------------------------ |
| v0.1.0  | 2026-08 | Initial security policy. |
