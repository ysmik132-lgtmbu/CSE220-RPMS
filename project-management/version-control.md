# Version Control Record

**Document ID:** DOC-08-VC  
**Version:** V-1.1  
**Last updated:** 11 December 2026  
**Repository:** https://github.com/ysmik132-lgtmbu/CSE220-RPMS

## 1. Artifact register

| Artifact | Artifact ID | Current version | Location / evidence | Status |
|---|---|---:|---|---|
| Functional Requirements | DOC-02-FR | V-1.0 | `requirements/V-1.0/functional-requirements.md` and CSV | Present; FR-01–FR-12 |
| Non-Functional Requirements | DOC-03-NFR | V-1.0 | `requirements/V-1.0/non-functional-requirements.md` and CSV | Present; NFR-01–NFR-08 |
| UML Design | DOC-04-DSGN | V-1.0 | `design/` on `main` and `Pema`; seven exported diagram images | Images present; confirm editable Draw.io source files are also included |
| Pema Task Specifications | DOC-03-PTS | V-1.0 | `requirements/V-1.0/pema-assigned-task-specifications.md` | Present; T-01, T-04, T-08, T-12 |
| Product Backlog and Sprint Plans | DOC-09-PM | V-1.3 | `project-management/product-backlog.*`, `sprint*-tasks.csv`, `sprint-tasks.md` | Present |
| Agile Ceremony Records | DOC-07-AC | V-1.1 | `project-management/agile-ceremony-records.md` | Simulated examples; not actual meeting evidence |
| Gantt Schedule | DOC-09-GANTT | V-1.1 | `gantt-schedule.csv`, `gantt-chart.svg`, and `report-section-11-gantt.md` | Present; calendar dates are simulated and require team confirmation before being called actual dates |
| Version Control Record | DOC-08-VC | V-1.1 | `project-management/version-control.md` | Current |
| Test Case Specification | DOC-05-TC | Not recorded here | Report Section 13.2 currently lists 20 initial cases | Abhinash's separate testing deliverables are not part of Pema's work |
| Deployment Plan | DOC-06-DEP | V-1.0 | Report Section 14 | Plan documented; no deployment is claimed |

## 2. Verified GitHub change history

The following entries are based on the repository commit and pull-request history. Dates are repository dates; reviewer names are not added where GitHub does not identify a reviewer.

| Date | Change / artifact | GitHub evidence | Result |
|---|---|---|---|
| 11 Dec 2026 | Bhudev requirements and design contribution merged | [PR #1](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/1); merge commit `916be87` | Merged into `main` |
| 11 Dec 2026 | Pema project-management contribution merged | [PR #2](https://github.com/ysmik132-lgtmbu/CSE220-RPMS/pull/2); merge commit `24a41ad` | Merged into `main` |
| 11 Dec 2026 | Pema added task specifications, Gantt schedule/chart, ceremony records, Trello screenshots and board links; removed redundant empty screenshot placeholders; restored shared design files and added report-ready Sections 10 and 16 | Pema branch commits including `ad9e736`, `2e6275b`, `dd8b57d`, `a4fb9e1`, `1b0c3cc`, `f51d0f1`, and `308b206` | Submitted in follow-up PR #3; merge status recorded after review |

## 3. Document version history

The following records show actual document revisions made in the repository.

### DOC-07-AC — Agile Ceremony Records

| Version | Date | Author | Reviewer | Change description | Status |
|---|---|---|---|---|---|
| V-1.0 | 11 Dec 2026 | Pema | Not recorded | Initial ceremony record/template for SP-1 and SP-2. | Superseded |
| V-1.1 | 11 Dec 2026 | Pema | Not recorded | Aligned the records with the report's sprint goals, T-01–T-12 ownership and simulated sprint dates; clearly labelled entries as simulated examples. | Current |

### DOC-09-PM — Project Management Evidence Index

| Version | Date | Author | Reviewer | Change description | Status |
|---|---|---|---|---|---|
| V-1.0 | 11 Dec 2026 | Pema | Not recorded | Initial index for backlog, sprint tasks and project-management evidence. | Superseded |
| V-1.1 | 11 Dec 2026 | Pema | Not recorded | Added the visual Gantt chart, dated schedule and report-ready Section 11 reference. | Superseded |
| V-1.2 | 11 Dec 2026 | Pema | Not recorded | Consolidated Trello screenshot references, board links and evidence-status notes. | Superseded |
| V-1.3 | 11 Dec 2026 | Pema | Not recorded | Added report-ready Sections 10 and 16 and linked the complete version-control record. | Current |

## 4. Change-control rules

- Keep the original version and record a new version only when a real document change is made.
- Record the actual author, reviewer and date. Use “Not recorded” rather than inventing a reviewer.
- Update the artifact register when a document version changes.
- Keep simulated schedule and ceremony records clearly labelled as simulated.
- Do not record a test as passed or a system as deployed unless the team has actually performed that work.
