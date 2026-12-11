# RPMS Project Management Evidence

**Document ID:** DOC-09-PM  
**Version:** V-1.2

## Trello boards

- Product Backlog: https://trello.com/b/dLcwdoTn/rpms-product-backlog
- Sprint 1: https://trello.com/b/UibjqjRc/rpms-sprint-1
- Sprint 2: https://trello.com/b/IhpqnmzM/rpms-sprint-2

## Planning files

- `product-backlog.md` and `product-backlog.csv`: 12 user stories, epics, priorities, acceptance criteria, and story points (48 points total).
- `sprint-tasks.md`: task IDs T-01 to T-12, linked stories, sprint allocation, and owners, following Section 7.3 of DOC-01.
- `sprint1-tasks.csv` and `sprint2-tasks.csv`: sprint task breakdowns.
- `gantt-schedule.csv`: G-00 to G-12 schedule rows with simulated calendar dates, end dates, durations, owners, phases, and links to T-01 to T-12.
- `gantt-chart.svg`: visual Gantt chart for the same simulated six-week schedule.
- `report-section-11-gantt.md`: report-ready replacement for Section 11, using unique Gantt IDs and retaining links to sprint task IDs.
- `agile-ceremony-records.md`: clearly labeled simulated stand-up, review, and retrospective examples aligned with Sections 7.1–7.4 of DOC-01. These are not claims of real meetings or substitutes for genuine evidence if required.
- `version-control.md`: artifact versioning record.

## ID consistency with DOC-01

Section 7.3 uses T-01 to T-12 for sprint tasks. Section 11 should use G-00 to G-12 for Gantt activity rows so that the Gantt identifiers do not overlap with sprint task identifiers. Each Gantt row links back to the relevant T-ID(s) where applicable. Keep T-01 to T-12 unchanged in the backlog, sprint task sheets, and Trello cards. Use `report-section-11-gantt.md` to replace the current Section 11 in the report.

## Simulated schedule

The calendar dates in the Gantt files are a proposed simulation for the report's six-week plan:
- Week 1 / Pre-Sprint: 2–8 November 2026
- SP-1: 9–22 November 2026 (two weeks; 22 story points)
- SP-2: 23 November–6 December 2026 (two weeks; 26 story points)
- Post-Sprint: 7–13 December 2026

These dates are illustrative planning dates, not a statement that every activity or meeting occurred on those dates. Replace them if the team or instructor approves a different schedule.

## Trello evidence

Ten screenshot files have been uploaded to the existing `trello ss/` folder on the Pema branch:
https://github.com/ysmik132-lgtmbu/CSE220-RPMS/tree/Pema/project-management/trello%20ss

The dedicated `product-backlog-trello-screenshots/`, `sprint1-trello-screenshots/`, and `sprint2-trello-screenshots/` folders are retained as optional organization folders; the ten uploaded screenshots are not missing and should not be re-uploaded.

The Pema and Bhudev cards corresponding to their assigned tasks (T-01, T-04, T-08, T-12; T-02, T-03, T-07, T-09) are in the Done lists, their completion flags are set, and their descriptions now state the report reference and that completion refers to design/documentation artifacts in this simulated project. Abhinash's task cards were not changed.

## Remaining Trello member-assignment item

The Sprint 1 and Sprint 2 boards currently show only Pema as a board member. The card descriptions record the owners specified in Section 7.3, but Trello's actual card-member assignment fields are empty. Only Pema is currently a member of the Sprint 1 and Sprint 2 boards; Bhudev must be added using his own Trello account before his cards can be assigned. Do not assign another person's account or treat description text as a real Trello member assignment. A design checklist has been added to Pema's T-01 card and its three documentation checks are complete. The remaining card-detail evidence gap is the real priority label and card assignee; the existing board labels are unnamed and no suitable label-creation action is available through the connected Trello access. Capture the required card-detail screenshot after adding the proper label and assignee.

## Status and evidence integrity

This is a software engineering design and management exercise. Completing a requirements or design task does not mean that a working RPMS application was implemented, tested, or deployed. Keep those claims separate in DOC-01. Simulated ceremony entries and simulated Gantt dates must remain labeled as simulated; add genuine screenshots or actual meeting notes only if those activities really take place.
