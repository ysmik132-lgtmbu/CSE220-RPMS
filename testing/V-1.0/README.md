# RPMS Testing Workspace

**Document ID:** DOC-05-TC  
**Version:** V-1.0  
**Owner:** Abhinash  
**Status:** Initial planning draft

This folder contains the initial testing deliverables for the Rental Property Management System (RPMS), following the project report and CSE 220 Lesson 8 assignment guide.

## Files

- `test-plan.md`: testing approach, scope, levels, entry/exit conditions, and execution rules.
- `test-cases.csv`: spreadsheet-compatible test case register. It contains eight cases per Abhinash-owned feature ticket (T-05, T-06, T-10, and T-11), with four positive and four negative cases per ticket.
- `test-summary.csv`: planned test counts by testing level. All tests remain Not Executed until the team tests a working build.
- `feature-design.md`: initial design notes for the four feature tasks assigned to Abhinash.
- `questionnaire.md`: proposed requirement-gathering questionnaire; no responses or findings are fabricated.
- `maintenance-runbook.md`: planned MNT-01 backup and verification procedure, to be used only when a database exists.
- `version-history.md`: document version record.

## Traceability

| Task | Story | Requirement | Sprint |
|---|---|---|---|
| T-05 | US-05 | FR-05 | SP-1 |
| T-06 | US-06 | FR-06 | SP-1 |
| T-10 | US-10 | FR-10 | SP-2 |
| T-11 | US-11 | FR-11 | SP-2 |

The test set in this initial branch covers Abhinash's four feature tasks. It does not replace the team's responsibility to complete test coverage for the remaining functional requirements and shared work.

## Important status rule

The project report describes RPMS as a simulated student project. The test cases are designed test scenarios, not proof that a working application exists. Do not enter Pass or Fail, actual results, defect IDs, or execution dates until a test has genuinely been run.