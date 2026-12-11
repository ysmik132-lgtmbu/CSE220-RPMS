# RPMS Project Management Evidence

**Document ID:** DOC-09-PM  
**Version:** V-1.3

## Trello boards

- Product Backlog: https://trello.com/b/dLcwdoTn/rpms-product-backlog
- Sprint 1: https://trello.com/b/UibjqjRc/rpms-sprint-1
- Sprint 2: https://trello.com/b/IhpqnmzM/rpms-sprint-2

## Planning and report files

- `product-backlog.md` and `product-backlog.csv`: 12 user stories, epics, priorities, acceptance criteria, and story points (48 points total).
- `sprint-tasks.md`: task IDs T-01 to T-12, linked stories, sprint allocation, and owners, following Section 7.3 of DOC-01.
- `sprint1-tasks.csv` and `sprint2-tasks.csv`: sprint task breakdowns.
- `gantt-schedule.csv`: G-00 to G-12 schedule rows with simulated calendar dates, durations, owners, phases, and links to sprint task IDs.
- `gantt-chart.svg`: visual Gantt chart for the same six-week schedule.
- `report-section-11-gantt.md`: report-ready replacement for Section 11.
- `report-sections-10-and-16.md`: report-ready version-control and reflection sections.
- `agile-ceremony-records.md`: simulated stand-up, review, and retrospective examples aligned with Sections 7.1–7.4. They are not claims of real meetings.
- `version-control.md`: artifact register and verified GitHub change/version history.

## ID consistency with DOC-01

Section 7.3 uses T-01 to T-12 for sprint tasks. Section 11 uses G-00 to G-12 for Gantt activity rows. Each Gantt row links to relevant T-IDs where applicable. Keep T-01 to T-12 unchanged in the backlog, sprint task sheets, and Trello cards. Use `report-section-11-gantt.md` to replace Section 11 in the report.

## Schedule note

The calendar dates in the Gantt files are a simulated six-week schedule:
- Pre-Sprint: 2–8 November 2026
- SP-1: 9–22 November 2026 (two weeks; 22 story points)
- SP-2: 23 November–6 December 2026 (two weeks; 26 story points)
- Post-Sprint: 7–13 December 2026

These dates are planning examples, not proof that each activity occurred. Confirm the group's actual agreed dates before describing them as actual dates in the final report.

## Trello evidence

Ten screenshot files are stored together in `trello ss/` on the Pema branch:
https://github.com/ysmik132-lgtmbu/CSE220-RPMS/tree/Pema/project-management/trello%20ss

The separate empty screenshot-placeholder folders were removed because the evidence is consolidated in this folder. No actual screenshots were deleted.

Pema and Bhudev task cards T-01, T-04, T-08, T-12, T-02, T-03, T-07 and T-09 are marked complete for their design/documentation deliverables. Abhinash's task cards were not changed.

The Sprint 1 and Sprint 2 boards currently show Pema as the only board member and the card-member assignment fields are empty. This is a board-state note, not a separate requirement to add Bhudev. T-01 has a checklist with three completed documentation checks. The guide's card-detail screenshot requirement still needs to visibly show story points, a priority label, an assignee and a checklist together.

## Evidence integrity

This is a software engineering design and management exercise. Completing a requirements or design task does not mean a working RPMS application was implemented, tested or deployed. Ceremony entries and Gantt dates remain labelled simulated unless replaced by genuine evidence.

## Document version history

| Version | Date | Author | Change description |
|---|---|---|---|
| V-1.0 | 11 Dec 2026 | Pema | Initial project-management index for backlog and sprint planning files. |
| V-1.1 | 11 Dec 2026 | Pema | Added the visual Gantt chart, dated schedule and report-ready Section 11 reference. |
| V-1.2 | 11 Dec 2026 | Pema | Consolidated the Trello screenshot folder and added the three board links and evidence-status notes. |
| V-1.3 | 11 Dec 2026 | Pema | Added the report-ready Sections 10 and 16 file and linked the complete version-control record. |
