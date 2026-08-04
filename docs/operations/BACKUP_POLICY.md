# BACKUP_POLICY.md

# Backup Policy

## Purpose

This document defines the backup strategy used throughout Cisco Enterprise Lab.

Its purpose is to ensure that device configurations, project documentation and supporting files can always be recovered after configuration errors, hardware failures or accidental data loss.

This policy establishes when backups are created, what information must be backed up, where backups are stored and how they are verified.

---

# Scope

This policy applies to:

* Cisco routers
* Cisco switches
* Configuration files
* Project documentation
* Network diagrams
* Laboratory evidence
* Automation scripts
* Git repository

All project contributors must follow this policy.

---

# Backup Objectives

The backup strategy is designed to achieve the following objectives:

* Prevent loss of device configurations.
* Preserve project documentation.
* Maintain historical versions of the infrastructure.
* Support disaster recovery.
* Restore the laboratory to a known operational state.
* Minimize recovery time after failures.

---

# Backup Categories

## 1. Device Configuration Backups

Configuration backups include:

* Running Configuration
* Startup Configuration

These backups represent the operational state of each network device.

---

## 2. Project Documentation Backups

Documentation includes:

* Markdown files
* Architecture documents
* Inventory
* Security documentation
* Operational procedures
* Roadmaps
* Standards
* Laboratory guides

Documentation is protected through Git version control and the remote GitHub repository.

---

## 3. Configuration Archive

Configuration exports stored inside the project repository.

Typical files include:

* running-config.txt
* startup-config.txt

These files are intended for documentation, comparison and version history.

---

## 4. Network Diagrams

Network diagrams include:

* Physical topology
* Logical topology
* Future topology designs

Diagram sources and exported images must be preserved.

---

## 5. Laboratory Evidence

Evidence includes:

* Console screenshots
* Verification command outputs
* Connectivity tests
* Photographs of the laboratory
* Validation records

These files demonstrate successful implementation of each laboratory episode.

---

# Backup Frequency

Backups shall be created according to the following schedule.

| Event                              | Configuration Backup | Git Commit |
| ---------------------------------- | -------------------- | ---------- |
| Before major configuration changes | Required             | Optional   |
| After major configuration changes  | Required             | Required   |
| End of every episode               | Required             | Required   |
| Before IOS upgrades                | Required             | Optional   |
| Before factory reset               | Required             | Optional   |
| Before hardware replacement        | Required             | Optional   |

---

# Backup Locations

## Device Backups

```text
backups/
├── R1/
├── R2/
├── SW1/
└── SW2/
```

Each device stores backups organized by episode.

Example:

```text
backups/
└── R1/
    ├── EP-01/
    │   ├── running-config.txt
    │   └── startup-config.txt
    ├── EP-02/
    └── ...
```

---

## Configuration Archive

```text
configs/
├── R1/
├── R2/
├── SW1/
└── SW2/
```

Configuration archives provide historical configuration snapshots for documentation purposes.

---

## Documentation

All documentation is stored within the project repository.

```text
docs/
```

---

## Git Repository

The complete project is version-controlled using Git.

The remote backup location is GitHub.

---

# Backup Naming Convention

Configuration backups use descriptive filenames.

Examples:

```text
running-config.txt
startup-config.txt
```

Directories identify the episode in which the backup was created.

Example:

```text
backups/
└── SW1/
    └── EP-03/
```

---

# Backup Procedure

The standard backup procedure is:

1. Verify device accessibility.
2. Save the running configuration.
3. Export the running configuration.
4. Export the startup configuration.
5. Store files in the appropriate backup directory.
6. Verify backup integrity.
7. Update documentation if necessary.
8. Commit project changes to Git.

---

# Backup Verification

A backup is considered valid only after verification.

Verification includes:

* File successfully exported.
* File readable.
* Configuration complete.
* Correct episode directory.
* Correct device directory.
* Documentation updated when required.

---

# Recovery Source Priority

If recovery is required, backups shall be restored in the following order:

1. Latest validated configuration backup.
2. Configuration archive.
3. Git repository history.
4. Manual reconstruction using project documentation.

---

# Retention Policy

Configuration backups shall not be deleted unless they are obsolete and have been superseded by a validated backup.

Git history provides permanent historical tracking of project documentation and configuration changes.

---

# Responsibilities

The project maintainer is responsible for:

* Creating backups.
* Verifying backup integrity.
* Maintaining backup organization.
* Updating documentation.
* Committing changes to Git.

---

# Compliance

Every completed laboratory episode must satisfy the following requirements before being considered complete:

* Configuration saved.
* Backup created.
* Backup verified.
* Documentation updated.
* Git commit completed.

---

# References

* DISASTER_RECOVERY.md
* CHANGE_MANAGEMENT.md
* PROJECT_INFO.md

---

# Change History

| Version | Date    | Description            |
| ------- | ------- | ---------------------- |
| v0.1.0  | 2026-08 | Initial backup policy. |
