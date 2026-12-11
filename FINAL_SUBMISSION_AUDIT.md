# RPMS Project — Final Submission Audit

**Audit date:** 11 December 2026  
**Repository reviewed:** https://github.com/ysmik132-lgtmbu/CSE220-RPMS  
**Default branch:** main  
**Latest documentation update branch:** Abhinash-README-Audit-Fix  
**Purpose:** Track repository status, decisions, and remaining actions against the RPMS report and CSE 220 assignment guide.

This checklist separates completed repository documentation from work intentionally deferred until final report preparation.

## 1. Current project decisions

| Item | Current decision / status |
|---|---|
| UML editable source files | Not required based on the team's clarification. Seven UML PNG exports are retained. |
| Final DOCX report | Deferred until the end. Synchronize it after repository documentation is finalized. |
| Maintenance description conflict | Decision RG-01: initial description optional; authenticated tenant, valid rental/property association, and issue category remain required. Tenant may add/update the description later. |
| Stakeholder and requirements-gathering documentation | Included under `requirements/V-1.0/` as simulated coursework records. Four response rows were supplied; only aggregated findings are included. |
| Trello | Existing boards and cards are left untouched. |
| Trello screenshots | Team confirms screenshot evidence is complete. Existing screenshot files are retained. |
| T-09 ownership difference | Left unchanged because it is a minor documentation discrepancy and not necessary to resolve now. |
| Test execution | A paper-based simulated walkthrough is recorded for 32 cases: 31 Pass (Simulated), 1 Fail (Simulated). No actual software execution is claimed. |

## 2. Requirements and stakeholder documentation

Included records:
- `requirements/V-1.0/stakeholder-analysis.md`: stakeholder groups, needs, interest, and influence.
- `requirements/V-1.0/requirements-gathering.md`: questionnaire method, supplied response summary, findings, traceability, and RG-01.
- `requirements/V-1.0/functional-requirements.md` and `.csv`: FR-11 updated to match RG-01.
- `project-management/product-backlog.md` and `.csv`: US-11 and acceptance criteria updated to match FR-11.

The supplied export contained four rows: three target stakeholder responses and one general/out-of-scope response. Only aggregate findings are committed; respondent-level data is not included in the public repository. RG-01 and the corresponding FR-11 / US-11 wording remain subject to team confirmation.

## 3. Testing package

Abhinash's package covers T-05, T-06, T-10, and T-11:
- 32 cases total; eight per task, with four positive and four negative cases per task.
- Coverage across Unit, Integration, System, and UAT levels.
- All 32 cases have paper-based simulated result notes and the execution-mode label `Simulated Walkthrough`.
- 31 are marked `Pass (Simulated)`; TC-T-05-05 is marked `Fail (Simulated)`.
- TC-T-11-05 covers submission without an initial description.
- TC-T-11-03 covers a missing required issue category.
- The test plan, CSV register, summary, feature design notes, questionnaire records, maintenance runbook, and report-ready Section 13 draft are included.

The failed case is a hypothetical coursework outcome, not an observed application defect. The maintenance runbook is planned documentation, not an operation performed on a live system. Questionnaire responses are requirements input, not test execution results.

## 4. GitHub status

- PR #1 (Bhudev requirements/design): merged.
- PR #2 (Pema project-management contribution): merged.
- PR #3 (Pema follow-up project-management changes): merged.
- PR #4 (Pema Trello evidence): merged.
- PR #5 (Bhudev requirements and UML exports): merged.
- PR #6 (Abhinash initial testing package): closed without merging because it was superseded by PR #7.
- PR #7 (expanded Abhinash testing package): merged.
- PR #8 (README and final submission audit updates): merged.
- PR #9 (revert of PR #8): merged; it temporarily restored the previous README and audit versions.
- PR #10 (restoration of the seven README/audit updates): merged after an approval from the separate `ysmik132-lgtmbu` account.

The latest README and audit restoration is on `main` through PR #10. PR #7's testing package remains intact. PR #10 did not change Trello boards/cards, screenshot files, requirements, UML exports, respondent-level questionnaire data, or the deferred final DOCX report.

## 5. Remaining actions

### Abhinash
- Keep simulated results clearly distinguished from actual software execution.
- The README and audit restoration is complete and merged through PR #10.

### Whole team
- Review and confirm decision RG-01 and the corresponding FR-11 / US-11 wording.
- Update the final DOCX report at the end, including approved requirements, stakeholder analysis, questionnaire findings, simulated testing summary, and version history.
- Complete final formatting, references, names, and submission checks at that stage.

## 6. Simulation and evidence integrity

RPMS is a software-engineering simulation. The stakeholder analysis, requirements-gathering record, planning examples, and test walkthrough are coursework records. The test outcomes are assumed paper-based results, not observed application behaviour. They do not claim that the application was implemented, deployed, or successfully tested.
