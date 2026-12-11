# RPMS Testing Workspace

**Document ID:** DOC-05-TC  
**Version:** V-1.3  
**Owner:** Abhinash  
**Status:** Test design and simulated walkthrough completed; real software execution not performed

This folder contains Abhinash's testing deliverables for the Rental Property Management System (RPMS), aligned with the project report and CSE 220 Lesson 8 assignment guide.

## Files

- `test-plan.md`: scope, testing levels, entry/exit conditions, simulated walkthrough method, and limitations.
- `test-cases.csv`: 32 test cases covering T-05, T-06, T-10, and T-11; each ticket has four positive and four negative cases. Each row records a simulated result and execution mode.
- `test-summary.csv`: counts by testing level. All 32 are recorded as Pass (Simulated), not actual software passes.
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

The test register records a **Simulated Walkthrough** for all 32 scenarios. The status `Pass (Simulated)` means the paper-based scenario assumes the expected outcome. It does not mean the RPMS application was run or passed. No working build, test environment, runtime logs, or application screenshots were supplied. Keep this distinction when using these results in the report.

Questionnaire responses are requirements input, not test results. The current simulated draft applies decision RG-01 to FR-11/US-11 and the maintenance test cases; team/instructor review is still required.