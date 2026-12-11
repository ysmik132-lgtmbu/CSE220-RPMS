# RPMS Project — Final Submission Audit

**Audit date:** 11 December 2026  
**Repository reviewed:** https://github.com/ysmik132-lgtmbu/CSE220-RPMS  
**Default branch:** main  
**Purpose:** Compare the current repository structure with the RPMS project report, assignment guide, and recorded branch/PR state.

This is a repository review checklist. It does not claim that missing artifacts have been created or that planned activities have occurred.

## 1. Current repository status

| Area | Observed status | Action required |
|---|---|---|
| Functional requirements | FR-01 to FR-12 Markdown and CSV files are present under `requirements/V-1.0/`. | Cross-check final wording against the report and approved stakeholder findings. |
| Non-functional requirements | NFR-01 to NFR-08 Markdown and CSV files are present. | Cross-check measurable criteria and consistency with the report. |
| Stakeholder analysis / requirement gathering | The current main tree does not contain the stakeholder-analysis or requirement-gathering files described in README text. | Pema/team should add the approved artifacts to the correct folder or correct the report/README if they are not required. |
| UML exports | Seven PNG exports are present in `design/`. | Confirm the final required diagram count and ensure each export is legible. |
| Editable UML sources | No editable `.drawio` files were found in the main tree. | Bhudev should add original editable Draw.io sources. Do not recreate them by guessing from PNGs. |
| Project backlog and sprint planning | Backlog, sprint task CSVs, Gantt files, ceremony examples, and board links are present. | Confirm actual Trello card membership/assignees and required screenshot evidence. Keep simulated ceremony and Gantt content labelled simulated. |
| Trello screenshots | Five screenshot image files were found in the current main tree's `project-management/trello ss/` folder. | Correct the index count and check whether the guide's required card-detail screenshot visibly includes story points, priority, assignee, and checklist. |
| Testing | The original Abhinash branch contains the test package but is 136 commits behind and diverged from main. | A clean branch, `Abhinash-Testing-Update`, has been created from current main and submitted as [PR #7](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/7); it is awaiting review/merge. |
| Test coverage | The test package contains 32 cases for T-05, T-06, T-10, and T-11: four positive and four negative per ticket, covering all four testing levels. | Confirm the team agrees these are the selected tickets; the rest of the project requirements need their own coverage if the instructor expects all tickets. |
| Test execution | No working RPMS application or test environment is present in the repository. | Keep software execution as Not Executed. Any paper exercise must be called a simulated walkthrough, not actual execution. |
| Final report | The project report is a separate DOCX artifact, not stored in this repository tree. | Insert the approved updated Section 13 and synchronize the report's version-control, references, appendices, and final checklist. |

## 2. Questionnaire evidence

The published questionnaire is linked in `testing/V-1.0/questionnaire.md`. The response export supplied to the team contains four response rows: three target stakeholder roles and one general/out-of-scope response. Only aggregated findings are stored in the repository. The respondent-level export should remain outside the public repository unless the team has confirmed it contains no identifying information and has approval to publish it.

The sample is small. The analysis identifies open requirement decisions, including the conflict between allowing a blank maintenance request (preferred by all three target respondents) and the current FR-11/test expectation that a description is required.

## 3. Branch and pull-request history

- PR #1 (Bhudev requirements/design) is merged.
- PR #2 (Pema project-management contribution) is merged.
- PR #3 (Pema follow-up project-management changes) is merged.
- PR #5 (Bhudev requirements and UML exports) is merged.
- The original `Abhinash` branch was 136 commits behind `main` and had diverged. A clean update branch, `Abhinash-Testing-Update`, was created from current main; [PR #7](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/7) is open and awaiting review/merge.

Update this section only when a pull request is actually opened or merged. Do not claim a reviewer or merge unless GitHub records it.

## 4. Remaining team actions before final submission

### Pema
- Add or locate the stakeholder-analysis and requirement-gathering artifacts and ensure the README and report link to the actual files.
- Confirm Trello membership, card assignees, and screenshot evidence.
- Check that the report-ready project-management sections match the current merged repository.

### Bhudev
- Add original editable Draw.io files for the UML diagrams.
- Confirm diagram count against the instructor's exact requirement.
- Check FR/NFR and UML traceability.

### Abhinash
- Keep the questionnaire analysis, test plan, 32-case test register, and summary synchronized.
- Obtain team decisions on the open questionnaire conflicts before changing approved requirements.
- Do not claim actual execution without a working build and recorded test run.

### Whole team
- Reconcile the T-09 ownership difference between the task breakdown and Gantt schedule using the report's task table as the current ownership reference, or obtain an explicit team decision.
- Update the DOCX report with the approved current repository state.
- Confirm full names, student IDs, professor name, and actual submission date.
- Confirm whether the instructor expects four diagrams or additional sequence/activity diagrams.
- Verify the final report formatting, table of contents, citations, and appendices.

## 5. Simulation and evidence integrity

RPMS is a software-engineering simulation. Clearly label simulated schedule dates, ceremony examples, and any simulated walkthroughs. Do not state that the application was implemented, deployed, or successfully tested unless that work actually occurred. A questionnaire preference is not proof that a requirement is approved or that a feature works.
