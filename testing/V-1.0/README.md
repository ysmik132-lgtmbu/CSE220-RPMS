# RPMS Testing Workspace

**Document ID:** DOC-05-TC  
**Version:** V-1.2  
**Owner:** Abhinash  
**Status:** Test design and questionnaire analysis prepared; test execution not performed

This folder contains Abhinash's testing deliverables for the Rental Property Management System (RPMS), aligned with the project report and CSE 220 Lesson 8 assignment guide.

## Files

- `test-plan.md`: scope, testing levels, entry/exit conditions, execution rules, and questionnaire inputs.
- `test-cases.csv`: 32 test cases covering T-05, T-06, T-10, and T-11; each ticket has four positive and four negative cases.
- `test-summary.csv`: planned counts by testing level. All 32 remain Not Executed.
- `questionnaire.md`: published questionnaire link and administration record.
- `questionnaire-analysis.md`: aggregated findings from the supplied response export; three target stakeholder responses and one general/out-of-scope response.
- `../../requirements/V-1.0/stakeholder-analysis.md` and `../../requirements/V-1.0/requirements-gathering.md`: simulated stakeholder analysis and requirements-gathering record based on the questionnaire.
- `feature-design.md`: design notes updated with questionnaire feedback and open decisions.
- `maintenance-runbook.md`: planned MNT-01 backup and verification procedure, to be used only when a database exists.
- `version-history.md`: document version record.
- `report-section-13-update.md`: report-ready testing section update for the final DOCX report.

## Traceability

| Task | Story | Requirement | Sprint |
|---|---|---|---|
| T-05 | US-05 | FR-05 | SP-1 |
| T-06 | US-06 | FR-06 | SP-1 |
| T-10 | US-10 | FR-10 | SP-2 |
| T-11 | US-11 | FR-11 | SP-2 |

## Important status rules

The 32 rows are designed test scenarios. They are not evidence that RPMS has been implemented or that the software has passed testing. All statuses remain **Not Executed** because no working build or test environment was supplied. A paper-based simulation must be labelled Simulated Walkthrough and must not be reported as actual execution.

Questionnaire responses are requirements input, not test results. The current simulated draft applies decision RG-01 to FR-11/US-11 and the maintenance test cases; team/instructor review is still required.
