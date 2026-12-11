# RPMS Maintenance Runbook — MNT-01

**Maintenance ID:** MNT-01  
**Document ID:** DOC-06-MNT  
**Version:** V-1.0  
**Responsible role in report:** Abhinash / assigned administrator  
**Frequency in report:** Daily  
**Status:** Planned procedure — not yet executed

## Purpose

The project report assigns Abhinash / the assigned administrator to create and verify database backups daily. This runbook records the proposed steps for a future working database.

## Preconditions

- A project database exists in a controlled environment.
- The team has agreed on the database platform and backup location.
- An authorized administrator has access to the backup process.
- Backup files are stored in a restricted location and are not committed to the public GitHub repository.

## Planned daily procedure

1. Confirm the database environment and date.
2. Run the approved database backup command or platform backup process.
3. Confirm that the backup job completed without an error.
4. Check that the backup file exists, has a plausible non-zero size, and is stored in the approved restricted location.
5. Record the date, environment, backup filename/reference, result, and administrator.
6. Periodically perform a restore test in a separate test environment, as required by NFR-06.
7. Record restore-test results and any defect or corrective action.

## Backup log template

| Date | Environment | Backup reference (no secrets) | Backup result | Verification result | Administrator | Notes |
|---|---|---|---|---|---|---|
| [Actual date] | [Environment] | [Restricted reference] | Not run | Not run | [Name/role] | |

## Safety and privacy

- Never upload database dumps, passwords, access tokens, or real personal/payment data to the public repository.
- Use sample data for the student project.
- Do not claim a backup exists until the process has actually run.
- Do not record a successful restore unless a restore test has actually been performed.

## Current project status

The RPMS report describes a proposed system and does not establish that a working database is available. Therefore, this document is a planned procedure only. The daily backup log remains empty until a database exists and the team performs the task.