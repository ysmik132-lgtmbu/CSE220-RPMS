# RPMS Project — Final Submission Audit

**Audit date:** 11 December 2026  
**Repository reviewed:** https://github.com/ysmik132-lgtmbu/CSE220-RPMS  
**Default branch:** main  
**Purpose:** Track remaining project actions against the RPMS report and CSE 220 assignment guide.

This is a working checklist. It distinguishes completed documentation updates from work intentionally deferred until final report preparation.

## 1. Current project decisions

| Item | Current decision / status |
|---|---|
| UML editable source files | Not required for this submission based on the team's clarification. Existing UML image exports are retained; no editable files will be added. |
| Final DOCX report | Deferred until the end. The report will be synchronized after the repository documentation is finalized. |
| Maintenance description conflict | Resolved for the current simulated requirements draft by decision RG-01: initial description optional; authenticated tenant, valid rental/property association, and issue category remain required. Tenant may add/update description later. |
| Stakeholder and requirements-gathering documentation | Added under `requirements/V-1.0/` as simulated records based on the supplied questionnaire response export. |
| Trello | No changes requested. Existing boards and cards are left untouched. |
| Trello screenshots | Team confirms screenshot evidence is already done. No screenshot changes are planned. |
| T-09 ownership difference | Left unchanged because it is a minor documentation discrepancy and not necessary to resolve at this stage. |
| Test execution | A paper-based simulated walkthrough is recorded for all 32 Abhinash cases: 31 Pass (Simulated) and 1 Fail (Simulated). The failure is TC-T-05-05, a hypothetical invalid-rent-range validation issue. No working RPMS build or actual software execution is claimed. |

## 2. Requirements and stakeholder documentation

The following records are included:
- `requirements/V-1.0/stakeholder-analysis.md`: stakeholder groups, needs, interest, and influence.
- `requirements/V-1.0/requirements-gathering.md`: questionnaire method, supplied response summary, findings, traceability, and decision RG-01.
- `requirements/V-1.0/functional-requirements.md` and `.csv`: FR-11 updated to match RG-01.
- `project-management/product-backlog.md` and `.csv`: US-11 and its acceptance criteria updated to match FR-11.

The supplied export contained four rows: three target stakeholder roles and one general/out-of-scope response. Only aggregate findings are committed; respondent-level data is not included in the public repository.

## 3. Testing package

Abhinash's package covers assigned tasks T-05, T-06, T-10, and T-11:
- 32 cases total.
- Eight cases per ticket: four positive and four negative.
- All four testing levels represented: Unit, Integration, System, and UAT.
- All 32 cases have simulated result notes and the execution mode `Simulated Walkthrough`.
- 31 are marked `Pass (Simulated)` and one, TC-T-05-05, is marked `Fail (Simulated)`; these are paper-based coursework outcomes, not actual software test results.
- TC-T-11-05 is a positive case for submitting without an initial description.
- TC-T-11-03 is a negative case for submitting without the required issue category.

Questionnaire responses are requirements input, not test execution results. No real application execution, build, runtime logs, or software pass rate is claimed.

## 4. GitHub status

- PR #1 (Bhudev requirements/design): merged.
- PR #2 (Pema project-management contribution): merged.
- PR #3 (Pema follow-up project-management changes): merged.
- PR #5 (Bhudev requirements and UML exports): merged.
- PR #7 (Abhinash testing package and requirements updates): open and awaiting review/merge.

Do not claim PR #7 is merged until GitHub confirms it.

## 5. Remaining actions

### Abhinash
- Keep the test cases, test summary, feature design notes, and questionnaire analysis aligned with FR-11/US-11.
- Keep the simulated status labels visible if the results are used in the report.
- Review PR #7 after the final updates.

### Whole team
- Review and approve the simulated requirements decision RG-01.
- Finish any remaining repository updates.
- Update the final DOCX report at the end, including the approved requirements, stakeholder analysis, questionnaire findings, simulated testing summary, and version history.
- Complete the final formatting, references, names, and submission checks at that stage.

## 6. Simulation and evidence integrity

RPMS is a software-engineering simulation. The stakeholder analysis, requirements-gathering record, and test walkthrough are simulated coursework records. The test outcomes are assumed paper-based results, not observed application behaviour. They do not claim that the application was implemented, deployed, or successfully tested.