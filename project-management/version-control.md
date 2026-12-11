# Version Control Record

**Document ID:** DOC-08-VC  
**Version:** V-1.5  
**Last updated:** 11 December 2026  
**Repository:** https://github.com/ysmik132-lgtmbu/CSE220-RPMS  
**Default branch:** `main`

## 1. Artifact register

| Artifact | Artifact ID | Current version | Location / evidence | Status |
|---|---|---:|---|---|
| Functional Requirements | DOC-02-FR | V-1.1 | `requirements/V-1.0/functional-requirements.md` and CSV | FR-01–FR-12; FR-11 aligned with D-ACT-02 |
| Non-Functional Requirements | DOC-03-NFR | V-1.0 | `requirements/V-1.0/non-functional-requirements.md` and CSV | NFR-01–NFR-08 documented |
| UML Design | DOC-04-DSGN | V-1.0 | `design/` | Seven PNG exports present; editable source files are not required for this submission |
| Stakeholder Analysis | DOC-02-SA | V-1.0 | `requirements/V-1.0/stakeholder-analysis.md` | Simulated analysis based on supplied questionnaire responses |
| Requirements Gathering | DOC-02-RG | V-1.0 | `requirements/V-1.0/requirements-gathering.md` | Simulated record based on supplied questionnaire export |
| Product Backlog and Sprint Plans | DOC-09-PM | V-1.6 | `project-management/` | 12 user stories; US-11 aligned with FR-11 |
| Agile Ceremony Records | DOC-07-AC | V-1.1 | `project-management/agile-ceremony-records.md` | Simulated examples, not actual meeting evidence |
| Gantt Schedule | DOC-09-GANTT | V-1.1 | `project-management/gantt-schedule.csv`, `gantt-chart.svg` | Simulated schedule |
| Version Control Record | DOC-08-VC | V-1.5 | `project-management/version-control.md` | Removed obsolete decision label and aligned artifact versions with current files |
| Test Case Specification | DOC-05-TC | V-1.5 | `testing/V-1.0/test-cases.csv`, `test-plan.md`, and `test-summary.csv` | 32 paper-based simulated walkthrough cases: 31 Pass (Simulated), 1 Fail (Simulated), 0 pending |
| Questionnaire Administration Record | DOC-07-RG | V-1.1 | `testing/V-1.0/questionnaire.md` | Four response rows reviewed: three target stakeholder responses and one general response |
| Questionnaire Analysis | DOC-07-RG-AN | V-1.1 | `testing/V-1.0/questionnaire-analysis.md` | Aggregated findings based on n = 3 target stakeholder responses |
| Deployment Plan | DOC-06-DEP | V-1.0 | Report Section 14 | Plan documented; no deployment claimed |

## 2. Verified GitHub change history

The table records the relevant pull-request history. A merged pull request is retained in GitHub after its source branch is deleted.

| PR | Contribution / purpose | GitHub evidence | Result |
|---|---|---|---|
| #1 | Initial requirements and design contribution (Bhudev) | [PR #1](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/1) | Merged into `main` |
| #2 | Project-management contribution (Pema) | [PR #2](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/2) | Merged into `main` |
| #3 | Follow-up project-management changes (Pema) | [PR #3](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/3) | Merged into `main` |
| #4 | Trello screenshot evidence | [PR #4](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/4) | Merged into `main` |
| #5 | Requirements and UML export update (Bhudev) | [PR #5](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/5) | Merged into `main` |
| #6 | Earlier testing-package submission | [PR #6](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/6) | Closed without merge; superseded by PR #7 |
| #7 | Testing package, questionnaire analysis, requirements-gathering records, and audit updates | [PR #7](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/7) | Merged into `main`; PR was issued by `ysmik132-lgtmbu` |
| #8 | README and final-submission audit updates | [PR #8](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/8) | Merged into `main`; later reverted by PR #9 |
| #9 | Revert of PR #8 changes | [PR #9](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/9) | Merged into `main` |
| #10 | Restoration of README and final-submission audit updates | [PR #10](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/10) | Reviewed and approved, then merged into `main` |

PR #7's GitHub author is `ysmik132-lgtmbu`; the PR description identifies the testing package as Abhinash's contribution. PR #10 was authored by `abinash116299-creator` and received approval from `ysmik132-lgtmbu`.

## 3. Document version history

### DOC-09-PM — Project Management Evidence Index

| Version | Date | Author | Reviewer | Change description | Status |
|---|---|---|---|---|---|
| V-1.0 | 11 Dec 2026 | Pema | Not recorded | Initial index. | Superseded |
| V-1.1 | 11 Dec 2026 | Pema | Not recorded | Added Gantt chart and schedule. | Superseded |
| V-1.2 | 11 Dec 2026 | Pema | Not recorded | Consolidated Trello screenshots and board links. | Superseded |
| V-1.3 | 11 Dec 2026 | Pema | Not recorded | Added report-ready Sections 10 and 16. | Superseded |
| V-1.4 | 11 Dec 2026 | Project team update | Pending review | Linked testing package and corrected screenshot count. | Superseded |
| V-1.5 | 11 Dec 2026 | Project team update | Pending review | Added simulated stakeholder and requirements-gathering references; noted Trello evidence as complete and untouched. | Superseded |
| V-1.6 | 11 Dec 2026 | Project team update | Pending review | Restored README and final audit updates after PR #9; aligned project-management index and Gantt evidence. | Current draft |

### DOC-05-TC — Testing Documents

| Version | Date | Author | Reviewer | Change description | Status |
|---|---|---|---|---|---|
| V-1.0 | 11 Dec 2026 | Abhinash | Pending | Initial test plan and test cases. | Superseded |
| V-1.1 | 11 Dec 2026 | Project team update | Pending review | Added published questionnaire link and response analysis; documented initial requirement conflict. | Superseded |
| V-1.2 | 11 Dec 2026 | Project team update | Pending review | Added stakeholder/requirements-gathering references and aligned FR-11, US-11, and T-11 tests with D-ACT-02, including the required description and status flow. | Superseded |
| V-1.5 | 11 Dec 2026 | Abhinash / project team updates | Pending review | Current test plan covering 32 simulated walkthrough cases across T-05, T-06, T-10, and T-11; 31 Pass (Simulated), 1 Fail (Simulated), 0 pending. | Current draft |

### DOC-08-VC — Version Control Record

| Version | Date | Author | Change description | Status |
|---|---|---|---|---|
| V-1.3 | 11 Dec 2026 | Project team | Previous version; contained outdated PR #7 status and test execution information. | Superseded |
| V-1.4 | 11 Dec 2026 | Project team update | Corrected PR history through PR #10, testing document version, and simulated walkthrough status. | Superseded |
| V-1.5 | 11 Dec 2026 | Project team update | Removed obsolete decision references and aligned the artifact register with current DOC-09-PM and questionnaire document versions. | Current |

## 4. Testing and simulation record

The testing documents describe a paper-based simulated walkthrough, not execution against a working RPMS application. The current package contains 32 cases for T-05, T-06, T-10, and T-11: 31 Pass (Simulated), 1 Fail (Simulated), and 0 pending. TC-T-05-05 records the assumed acceptance of a minimum rent greater than the maximum rent, where the expected result in the test scenario was validation feedback. This simulated failure is not a confirmed software defect. No working application build, runtime logs, or application test screenshots are claimed.

## 5. Change-control rules

- Keep original versions and record a new version only when a real document change is made.
- Record the actual reviewer and date; use “Pending” or “Not recorded” until known.
- Update the artifact register when a document version changes.
- Keep simulated schedule, stakeholder, ceremony, and testing records clearly labelled.
- Do not record a test as an actual software pass or a system as deployed unless the team has performed that work.
