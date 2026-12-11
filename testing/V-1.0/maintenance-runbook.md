# RPMS Maintenance Runbook — Planned Procedure

**Document ID:** DOC-08-MNT  
**Version:** V-1.0  
**Owner:** Abhinash  
**Status:** Planned procedure only; not executed  
**Project:** Rental Property Management System (RPMS)

## 1. Purpose

This document describes a basic maintenance procedure that could be followed after RPMS has been implemented and a database and test environment are available. It is a coursework planning document. No live system, database, backup, deployment, or maintenance activity is claimed.

## 2. Scope

The planned procedure covers:
- Reviewing a reported issue.
- Recording the issue and its priority.
- Preparing and checking a proposed change.
- Testing the change in a non-production environment.
- Recording approval and deployment details if deployment becomes part of the project.

It does not authorize changes to a live system.

## 3. Roles

| Role | Planned responsibility |
|---|---|
| Reporter / user | Describe the issue and provide the affected feature. |
| Developer / maintainer | Review the issue, prepare a fix, and document the change. |
| Tester | Check the change against the relevant test cases in a test environment. |
| Project reviewer | Review the change record and approve the next project step. |

These are proposed project roles, not named people who have performed maintenance.

## 4. Planned procedure

1. Receive and record the issue with an ID, date, feature, description, and priority.
2. Check whether the issue can be reproduced from the available requirements and test scenario.
3. Identify the affected requirement, user story, design note, and test cases.
4. Prepare the proposed change on a separate development branch.
5. Review the change and check that it does not conflict with other project requirements.
6. Run the relevant tests in a suitable test environment when an executable build is available.
7. Record the actual test evidence and outcome. Do not mark a paper-based assumption as an executed test.
8. Obtain the required review and approval before any deployment.
9. Record the final change, reviewer, date, and any follow-up work.

## 5. Maintenance record template

| Field | Entry |
|---|---|
| Maintenance ID | MNT-XXX |
| Date reported | To be completed when an actual issue is reported |
| Related feature / requirement | To be completed |
| Issue description | To be completed |
| Priority | Low / Medium / High |
| Proposed change | To be completed |
| Related test cases | To be completed |
| Test evidence and result | To be completed after real testing |
| Reviewer / approval | To be completed after review |
| Status | Open / In progress / Reviewed / Closed |

## 6. Safety and evidence notes

- Do not change production data without authorization and a verified backup.
- Keep a record of the files and requirements changed.
- Protect tenant, owner, and payment information.
- Record only tests that were actually performed as executed tests.
- If no build or environment is available, document the work as a proposal or simulation.

## 7. Current project status

This runbook is included as a planned document only. The RPMS project is a software-engineering simulation, and no live maintenance work has been performed.
