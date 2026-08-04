# DISASTER_RECOVERY.md

# Disaster Recovery

## Purpose

This document defines the disaster recovery strategy for Cisco Enterprise Lab.

Its purpose is to establish standardized procedures for restoring the laboratory after configuration loss, hardware replacement, software corruption or accidental misconfiguration.

The objective is to minimize recovery time while preserving the integrity of the laboratory, its documentation and its version history.

---

# Scope

This policy applies to:

* Cisco routers
* Cisco switches
* Management workstation
* Configuration backups
* Documentation
* Git repository
* Laboratory diagrams
* Network evidence

---

# Recovery Objectives

The disaster recovery process is designed to achieve the following objectives:

* Restore laboratory operation as quickly as possible.
* Prevent permanent configuration loss.
* Preserve documentation integrity.
* Restore validated configurations.
* Maintain project continuity.
* Minimize downtime during laboratory sessions.

---

# Recovery Priorities

Recovery operations shall follow this priority order.

| Priority | Component              |
| -------- | ---------------------- |
| 1        | Project Documentation  |
| 2        | Configuration Backups  |
| 3        | Core Router (R1)       |
| 4        | Secondary Router (R2)  |
| 5        | Primary Switch (SW1)   |
| 6        | Secondary Switch (SW2) |
| 7        | Laboratory Evidence    |
| 8        | Optional Components    |

Documentation is always recovered first because it contains the procedures required to restore the infrastructure.

---

# Disaster Scenarios

The following scenarios are considered within the scope of the laboratory.

---

## Scenario 1 — Accidental Configuration Change

### Description

A configuration error causes unexpected behavior while the device remains accessible.

### Recovery Procedure

1. Identify the incorrect configuration.
2. Compare the running configuration with the latest documented version.
3. Restore the affected commands manually or replace the configuration using the latest validated backup.
4. Verify the device.
5. Save the corrected configuration.
6. Update documentation if required.

---

## Scenario 2 — Startup Configuration Loss

### Description

The startup configuration is deleted or becomes unavailable.

### Recovery Procedure

1. Access the device through the console.
2. Enter privileged EXEC mode.
3. Restore the latest startup configuration from the backup repository.
4. Verify the running configuration.
5. Save the configuration.
6. Validate connectivity.

---

## Scenario 3 — Factory Reset

### Description

The device has been erased or returned to factory defaults.

### Recovery Procedure

1. Connect using the console cable.
2. Perform the initial configuration.
3. Restore the latest validated configuration.
4. Verify interfaces.
5. Verify routing and switching functionality.
6. Save the configuration.
7. Update documentation if necessary.

---

## Scenario 4 — Incorrect IOS Configuration

### Description

A configuration change prevents normal operation although the operating system remains functional.

### Recovery Procedure

1. Access the console.
2. Enter privileged EXEC mode.
3. Correct or replace the configuration.
4. Verify system operation.
5. Save the configuration.

---

## Scenario 5 — Password Recovery

### Description

Administrative credentials have been lost.

### Recovery Procedure

1. Connect through the console.
2. Perform the Cisco password recovery procedure appropriate for the device model.
3. Restore administrative credentials.
4. Verify access.
5. Save the configuration.
6. Record the maintenance activity.

---

## Scenario 6 — IOS Corruption

### Description

The operating system image is damaged or unavailable.

### Recovery Procedure

1. Access ROMMON or Boot Loader.
2. Verify available storage.
3. Transfer a valid IOS image using an approved recovery method.
4. Configure the correct boot variable.
5. Reload the device.
6. Restore the latest configuration.
7. Verify normal operation.

---

## Scenario 7 — Hardware Replacement

### Description

A router or switch must be replaced.

### Recovery Procedure

1. Install the replacement hardware.
2. Verify hardware compatibility.
3. Install the correct IOS version if necessary.
4. Restore the latest validated configuration.
5. Verify interfaces.
6. Validate connectivity.
7. Update the hardware inventory.

---

## Scenario 8 — Repository Recovery

### Description

The local project repository becomes unavailable.

### Recovery Procedure

1. Install Git.
2. Clone the GitHub repository.
3. Verify repository integrity.
4. Restore local documentation.
5. Continue development.

---

## Scenario 9 — Management Workstation Failure

### Description

The administration computer is unavailable.

### Recovery Procedure

1. Prepare another workstation.
2. Install required software.
3. Clone the GitHub repository.
4. Install PuTTY and supporting tools.
5. Verify console and SSH access.
6. Continue laboratory operation.

---

# Recovery Resources

The following resources are required during recovery operations:

* Console cable
* Ethernet patch cables
* Management workstation
* Latest configuration backups
* GitHub repository
* Cisco IOS images (when available)
* Laboratory documentation

---

# Recovery Verification

After every recovery procedure the following checks shall be completed.

## Device Verification

* Device boots correctly.
* Hostname is correct.
* Interfaces are operational.
* Startup configuration is present.
* Running configuration is correct.
* SSH access is functional.

---

## Network Verification

* Interfaces are up.
* VLANs operate correctly.
* Routing functions correctly.
* Management connectivity is restored.
* Required services are operational.

---

## Documentation Verification

Confirm that:

* Recovery actions are documented.
* Inventory remains accurate.
* Configuration backups are updated if changes were made.
* Git repository reflects the current laboratory state.

---

# Recovery Documentation

Every recovery operation should record:

* Date
* Device affected
* Incident description
* Root cause
* Recovery actions
* Verification performed
* Final outcome

This information should be stored in the laboratory journal and committed to the repository when applicable.

---

# Roles and Responsibilities

| Role                     | Responsibility                       |
| ------------------------ | ------------------------------------ |
| Laboratory Administrator | Execute recovery procedures          |
| Project Documentation    | Record recovery activities           |
| Git Repository           | Preserve documentation history       |
| Configuration Backups    | Provide validated restoration points |

---

# Disaster Recovery Principles

The laboratory follows these recovery principles:

* Documentation before restoration.
* Backup before modification.
* Verify every recovery action.
* Preserve configuration history.
* Maintain reproducibility.
* Keep documentation synchronized with the infrastructure.

---

# Success Criteria

A recovery operation is considered successful when:

* The affected device is fully operational.
* All required services function correctly.
* Connectivity has been restored.
* Documentation has been updated.
* Backups remain valid.
* The laboratory returns to a validated operational state.

---

# References

* BACKUP_POLICY.md
* CHANGE_MANAGEMENT.md
* MAINTENANCE.md
* Cisco Product Documentation
* Git Documentation

---

# Change History

| Version | Date    | Description                       |
| ------- | ------- | --------------------------------- |
| v0.1.0  | 2026-08 | Initial disaster recovery policy. |
