# RPMS Project — Final Submission Audit

**Audit date:** 11 December 2026  
**Repository reviewed:** https://github.com/ysmik132-lgtmbu/CSE220-RPMS  
**Default branch:** main  
**Working branch for latest Abhinash updates:** Abhinash-Testing-Update  
**Purpose:** Track remaining project actions against the RPMS report and CSE 220 assignment guide.

This is a working checklist. It distinguishes completed repository documentation from work intentionally deferred until final report preparation and GitHub review.

## 1. Current project decisions

| Item | Current decision / status |
|---|---|
| UML editable source files | Not required for this submission based on the team's clarification. Existing UML image exports are retained; no editable files will be added. |
| Final DOCX report | Deferred until the end. The report will be synchronized after the repository documentation is finalized. |
| Maintenance description conflict | Recorded as decision RG-01 for team review: initial description optional; authenticated tenant, valid rental/property association, and issue category remain required. Tenant may add/update description later. |
| Stakeholder and requirements-gathering documentation | Included under `requirements/V-1.0/` as simulated coursework records. The supplied questionnaire export contains four response rows; only aggregated findings are included. |
| Trello | No changes requested. Existing boards and cards are left untouched. |
| Trello screenshots | Team confirms screenshot evidence is complete. No screenshot changes are planned. |
| T-09 ownership difference | Left unchanged because it is a minor documentation discrepancy and not necessary to resolve at this stage. |
| Test execution | A paper-based simulated walkthrough is recorded for all 32 Abhinash cases: 31 Pass (Simulated) and 1 Fail (Simulated). The failure is TC-T-05-05, a hypothetical invalid-rent-range validation issue. No working RPMS build or actual software execution is claimed. |

## 2. Requirements and stakeholder documentation

The following records are included:
- `requirements/V-1.0/stakeholder-analysis.md`: stakeholder groups, needs, interest, and influence.
- `requirements/V-1.0/requirements-gathering.md`: questionnaire method, supplied response summary, findings, traceability, and decision RG-01.
- `requirements/V-1.0/functional-requirements.md` and `.csv`: FR-11 updated to match RG-01.
- `project-management/product-backlog.md` and `.csv`: US-11 and its acceptance criteria updated to match FR-11.

The supplied export contained four rows: three target stakeholder responses and one general/out-of-scope response. Only aggregate findings are committed; respondent-level data is not included in the public repository. RG-01 and the FR-11 / US-11 change remain subject to team review and final report alignment.

## 3. Testing package

Abhinash's package covers assigned tasks T-05, T-06, T-10, and T-11:
- 32 cases total.
- Eight cases per ticket: four positive and four negative.
- Coverage across Unit, Integration, System, and UAT levels.
- All 32 cases have paper-based simulated result notes and the execution-mode label `Simulated Walkthrough`.
- 31 are marked `Pass (Simulated)` and one, TC-T-05-05, is marked `Fail (Simulated)`.
- TC-T-11-05 is the positive case for submission without an initial description.
- TC-T-11-03 is the negative case for a missing required issue category.
- The test plan, CSV register, summary, feature design notes, questionnaire administration/analysis, and report-ready Section 13 draft are included.
- A planned maintenance runbook is included for future use; it does not describe an operation performed on a live system.

Questionnaire responses are requirements input, not test execution results. The simulated walkthrough is a coursework paper exercise, not actual application testing.

## 4. GitHub status

- PR #1 (Bhudev requirements/design): merged.
- PR #2 (Pema project-management contribution): merged.
- PR #3 (Pema follow-up project-management changes): merged.
- PR #4 (Pema Trello evidence): merged.
- PR #5 (Bhudev requirements and UML exports): open; awaiting review/merge.
- PR #6 (Abhinash initial testing package): open; superseded by the expanded update in PR #7.
- PR #7 (Abhinash testing package and requirements updates): open; latest update branch is awaiting review/merge.

Do not claim any open pull request is merged until GitHub confirms it. PR #7 contains the expanded testing package and supersedes the earlier PR #6 content; after PR #7 is merged, PR #6 can be closed as superseded to avoid duplicate contributions.

## 5. Remaining actions

### Abhinash
- Documentation package is complete for the assigned T-05, T-06, T-10, and T-11 scope.
- Respond to review feedback on PR #7.
- Keep simulated results clearly distinguished from actual software execution.

### Whole team
- Review and approve decision RG-01 and the corresponding FR-11 / US-11 wording.
- Review and merge PR #7 through the normal GitHub process.
- Close PR #6 as superseded after PR #7 is merged.
- Update the final DOCX report at the end, including the approved requirements, stakeholder analysis, questionnaire findings, simulated testing summary, and version history.
- Complete final formatting, references, names, and submission checks at that stage.

## 6. Simulation and evidence integrity

RPMS is a software-engineering simulation. The stakeholder analysis, requirements-gathering record, and test walkthrough are coursework records. The test outcomes are assumed paper-based results, not observed application behaviour. They do not claim that the application was implemented, deployed, or successfully tested.
