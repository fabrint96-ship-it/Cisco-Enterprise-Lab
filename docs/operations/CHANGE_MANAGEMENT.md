# CHANGE_MANAGEMENT.md

# Change Management

## Purpose

This document defines the change management process for Cisco Enterprise Lab.

Its purpose is to ensure that every infrastructure modification is planned, documented, implemented, verified and recorded in a consistent and reproducible manner.

Following a structured change process minimizes configuration errors, simplifies troubleshooting and maintains an accurate history of the laboratory's evolution.

---

# Objectives

The change management process has the following objectives:

* Ensure every change has a clear purpose.
* Minimize the risk of service disruption.
* Preserve laboratory stability.
* Maintain complete documentation.
* Ensure every change can be verified.
* Guarantee that every significant modification can be recovered if necessary.
* Maintain a complete version history using Git.

---

# Scope

This policy applies to every significant change made within Cisco Enterprise Lab, including:

* Router configurations
* Switch configurations
* Network topology
* IP addressing
* VLAN implementation
* Routing protocols
* Security configurations
* Network services
* Documentation
* Scripts
* Repository structure

Minor documentation corrections that do not affect technical content are excluded from the formal change workflow.

---

# Change Categories

## Standard Change

Routine, low-risk changes that follow an established procedure.

Examples:

* Updating interface descriptions
* Creating a new VLAN following the existing design
* Adding a static route
* Updating documentation after implementation

---

## Major Change

Changes that affect multiple devices or significantly modify the laboratory architecture.

Examples:

* Introducing a new routing protocol
* Redesigning the IP addressing plan
* Changing the network topology
* Implementing a new security architecture
* Adding new infrastructure devices

Major changes require additional planning and a verified backup before implementation.

---

## Emergency Change

Changes required to restore laboratory functionality after an unexpected failure.

Examples:

* Recovering from accidental configuration deletion
* Restoring device connectivity
* Recovering from failed configuration changes

Emergency changes should be documented immediately after the laboratory has been stabilized.

---

# Change Lifecycle

Every significant change follows the same lifecycle.

## 1. Request

Clearly define:

* Objective
* Reason
* Expected outcome
* Devices affected

---

## 2. Planning

Before implementation:

* Review current documentation.
* Identify affected devices.
* Identify dependencies.
* Assess risks.
* Define a rollback strategy.

---

## 3. Backup

Before modifying any device:

* Save the running configuration.
* Save the startup configuration.
* Export configuration backups if required.
* Verify that backups are readable.

No major change should begin without a valid backup.

---

## 4. Implementation

Perform the planned configuration changes.

Implementation should follow the documented procedure and avoid introducing unrelated modifications.

---

## 5. Verification

After implementation, verify that the change behaves as expected.

Typical verification activities include:

* Interface status verification
* Connectivity testing
* Routing verification
* VLAN verification
* Service validation
* Security validation

No change is considered complete until successful verification has been performed.

---

## 6. Documentation

Update every affected document.

Documentation should describe:

* What changed
* Why the change was made
* Devices affected
* Verification performed
* Any operational impact

Documentation must always reflect the current state of the laboratory.

---

## 7. Version Control

Record the completed change using Git.

Each commit should:

* Represent a logical unit of work.
* Use a meaningful commit message.
* Correspond to the current episode whenever possible.

---

## 8. Validation

The episode concludes only after confirming that:

* The implementation is successful.
* Documentation is complete.
* Backups exist.
* Git history is updated.
* The laboratory remains operational.

---

# Rollback Procedure

If a change produces unexpected results:

1. Stop further modifications.
2. Identify the affected devices.
3. Restore the latest verified configuration.
4. Verify normal operation.
5. Document the incident.
6. Analyze the root cause before attempting the change again.

---

# Documentation Requirements

Every significant change should document:

* Date
* Episode
* Objective
* Devices affected
* Configuration summary
* Verification performed
* Backup status
* Rollback procedure (if applicable)

---

# Git Integration

Infrastructure changes and documentation changes are managed together.

Each completed episode should produce:

* Updated documentation
* Updated configuration exports
* Updated backups
* A Git commit representing the completed work

---

# Best Practices

The following practices apply throughout the project:

* Never make undocumented configuration changes.
* Never perform major changes without a backup.
* Validate every implementation before proceeding.
* Keep configuration changes focused on a single objective.
* Avoid combining unrelated modifications into one change.
* Keep documentation synchronized with the infrastructure.

---

# Responsibilities

The project administrator is responsible for:

* Planning changes
* Performing backups
* Implementing configurations
* Validating results
* Updating documentation
* Maintaining repository history

---

# Success Criteria

The change management process is considered successful when:

* Every significant infrastructure modification is documented.
* Every change is reproducible.
* Every implementation can be verified.
* Every configuration can be restored from backup.
* Documentation accurately reflects the current laboratory state.
* Git history provides a complete record of infrastructure evolution.

---

# References

* BACKUP_POLICY.md
* DISASTER_RECOVERY.md
* MAINTENANCE.md
* LAB_STANDARDS.md
* DOCUMENTATION_STANDARD.md
* VERSIONING.md

---

# Change History

| Version | Date    | Description                       |
| ------- | ------- | --------------------------------- |
| v0.1.0  | 2026-08 | Initial change management policy. |
