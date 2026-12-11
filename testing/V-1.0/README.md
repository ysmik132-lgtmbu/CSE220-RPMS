# RPMS Testing Workspace

**Document ID:** DOC-05-TC  
**Version:** V-1.6  
**Owner:** Abhinash  
**Status:** Test design and paper-based simulated walkthrough documented; real software execution not performed

## Files

- `test-plan.md`: scope, testing levels, simulated walkthrough method, results, and limitations.
- `test-cases.csv`: 32 cases for T-05, T-06, T-10, and T-11, with result notes and execution-mode labels.
- `test-summary.csv`: 31 Pass (Simulated), 1 Fail (Simulated), and 0 pending.
- `questionnaire.md`: published questionnaire link and administration record.
- `questionnaire-analysis.md`: aggregated findings from the supplied response export.
- `feature-design.md`: proposed feature behaviour, questionnaire findings, traceability, and maintenance decision RG-01.
- `maintenance-runbook.md`: planned maintenance procedure for a future system; it is not an executed operational procedure.
- `version-history.md`: document version record.
- `report-section-13-update.md`: report-ready testing section draft for the final report stage.

## Traceability

| Task | Story | Requirement | Sprint |
|---|---|---|---|
| T-05 | US-05 | FR-05 | SP-1 |
| T-06 | US-06 | FR-06 | SP-1 |
| T-10 | US-10 | FR-10 | SP-2 |
| T-11 | US-11 | FR-11 | SP-2 |

## Simulated results

A paper-based walkthrough is recorded for all 32 cases: **31 Pass (Simulated)** and **1 Fail (Simulated)**. The failure is TC-T-05-05: the simulated outcome assumes an invalid rent range is accepted rather than rejected with validation feedback. This is a hypothetical coursework result, not an observed application defect.

The cases cover Unit, Integration, System, and UAT levels. No working build, test environment, runtime logs, or application screenshots were supplied. Do not present these outcomes as actual software testing.

## Maintenance decision RG-01

For T-11 / FR-11, an initial description is optional. The tenant must be authenticated, have a valid rental/property association, and select an issue category. The request receives a trackable status, and the tenant can add or update the description later. TC-T-11-05 covers submission without an initial description; TC-T-11-03 covers a missing required issue category.

## GitHub status

The testing package was merged into `main` through [PR #7](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/7). Earlier [PR #6](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/6) was closed without merging because it was superseded by the expanded package in PR #7.

The final DOCX report is intentionally deferred until the repository documentation is finalized.
