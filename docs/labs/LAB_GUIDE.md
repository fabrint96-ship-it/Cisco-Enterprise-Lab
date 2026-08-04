# LAB_GUIDE.md

# Laboratory Guide

## Purpose

This document defines how practical laboratory exercises are planned, executed, documented and validated throughout Cisco Enterprise Lab.

Its purpose is to ensure that every laboratory episode follows the same methodology, produces reproducible results and maintains professional documentation standards.

This guide applies to every laboratory episode from EP-01 onwards.

---

# Scope

This guide covers:

* Laboratory preparation
* Episode workflow
* Configuration standards
* Verification procedures
* Evidence collection
* Backup procedures
* Documentation requirements
* Validation process

---

# Laboratory Objectives

Every laboratory exercise should achieve one or more of the following objectives:

* Learn a networking technology.
* Implement a Cisco feature.
* Validate a network design.
* Practice troubleshooting.
* Improve operational procedures.
* Produce professional documentation.

The objective of every laboratory is practical understanding rather than simply completing a configuration.

---

# Laboratory Workflow

Every episode shall follow the same workflow.

## 1. Objectives

Define what the laboratory intends to accomplish.

Example:

* Configure SSH.
* Configure VLANs.
* Configure OSPF.
* Configure DHCP.

Objectives should be measurable and verifiable.

---

## 2. Theory

Review the concepts required before implementation.

Theory should explain:

* How the technology works.
* Why it is used.
* Where it is commonly deployed.
* Advantages.
* Limitations.

---

## 3. Design

Before configuring any device, define:

* Network topology.
* Device roles.
* IP addressing.
* VLAN allocation.
* Routing strategy.
* Security considerations.

Configuration should never begin without a design.

---

## 4. Implementation

Perform the configuration using Cisco IOS or IOS XE.

During implementation:

* Configure one feature at a time.
* Save intermediate progress when appropriate.
* Avoid introducing multiple unrelated changes simultaneously.

---

## 5. Verification

Every implemented feature must be verified.

Verification includes:

* Command output.
* Functional testing.
* Connectivity testing.
* Configuration review.

Typical verification commands include:

* show running-config
* show startup-config
* show version
* show interfaces status
* show interfaces
* show ip interface brief
* show ip route
* show vlan brief
* show spanning-tree
* show etherchannel summary
* show access-lists
* show ip ospf neighbor

Only relevant commands should be executed for each episode.

---

## 6. Troubleshooting

If a problem occurs:

* Identify the symptoms.
* Determine the probable cause.
* Apply corrective actions.
* Verify the solution.
* Record the incident.

Every significant issue should be documented for future reference.

---

## 7. Evidence Collection

Evidence demonstrates that the implementation works correctly.

Acceptable evidence includes:

* Console output.
* SSH session output.
* Ping results.
* Traceroute results.
* Screenshots.
* Configuration files.
* Network diagrams.

Evidence should be stored inside the appropriate episode folder within the `evidence/` directory.

---

## 8. Backup

Before completing an episode:

* Save the running configuration.
* Verify the startup configuration.
* Export configuration files.
* Store backups in the corresponding device directory.

Backups provide a recovery point for future work.

---

## 9. Documentation

Every episode must update the project documentation.

Documentation should include:

* Objectives achieved.
* Design decisions.
* Configuration summary.
* Verification results.
* Issues encountered.
* Lessons learned.

The documentation must accurately reflect the current laboratory state.

---

## 10. Git Commit

Only validated work should be committed.

Every commit should:

* Have a meaningful message.
* Represent a complete unit of work.
* Include documentation updates.
* Include configuration backups when appropriate.

Example:

```text
EP-03: Implement VLAN configuration on SW1 and SW2
```

---

## 11. Validation

An episode is complete only when:

* Objectives achieved.
* Configuration verified.
* Documentation updated.
* Evidence collected.
* Backups created.
* Git commit completed.

---

# Laboratory Preparation Checklist

Before starting a laboratory session:

* Verify all devices power on correctly.
* Connect the console cable.
* Confirm access to the management workstation.
* Review the objectives.
* Review the previous episode.
* Verify available backups.

---

# Laboratory Completion Checklist

Before closing a laboratory session:

* Save configurations.
* Verify functionality.
* Export configuration backups.
* Organize evidence.
* Update documentation.
* Commit changes to Git.
* Push changes to GitHub when appropriate.

---

# Laboratory Rules

The following rules apply to all episodes:

* Only one episode should be developed at a time.
* Do not skip verification.
* Do not modify multiple technologies simultaneously without documentation.
* Maintain configuration consistency across devices.
* Always preserve working backups.
* Documentation is mandatory.
* Every implementation must be reproducible.

---

# Directory Usage

Laboratory files should be organized as follows:

```text
labs/
├── EP-00/
├── EP-01/
├── EP-02/
├── ...
```

Evidence should be stored separately:

```text
evidence/
├── EP-00/
├── EP-01/
├── EP-02/
├── ...
```

Configuration backups should be stored by device:

```text
backups/
├── R1/
├── R2/
├── SW1/
└── SW2/
```

---

# Expected Deliverables

Each completed laboratory episode should produce:

* Updated documentation.
* Configuration backups.
* Verification outputs.
* Network evidence.
* Git commit.
* Updated laboratory journal.

---

# References

* PROJECT_VISION.md
* PRODUCT_PRINCIPLES.md
* PROJECT_SCOPE.md
* LAB_ARCHITECTURE.md
* LAB_STANDARDS.md
* GIT_WORKFLOW.md

---

# Change History

| Version | Date    | Description               |
| ------- | ------- | ------------------------- |
| v0.1.0  | 2026-08 | Initial laboratory guide. |
