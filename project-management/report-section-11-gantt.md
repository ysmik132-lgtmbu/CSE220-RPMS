# 11. Agile-Aligned Gantt Chart

The Gantt schedule follows the two-sprint Agile plan described in Sections 7.1–7.3. To avoid confusing Gantt activities with the sprint task IDs in Section 7.3, this section uses **G-00 to G-12** for Gantt rows and keeps **T-01 to T-12** for sprint tasks. The linked task IDs show how the schedule connects to the product backlog and sprint plan.

**Schedule basis:** The following calendar dates are a simulated six-week schedule for this academic project exercise. They are planning dates, not proof that each activity occurred on those dates. The team may replace them if a different schedule is agreed with the instructor.

| Gantt ID | Task | Phase | Planned timing | Start date | End date | Duration | Owner | Linked sprint task IDs |
|---|---|---|---|---|---|---:|---|---|
| G-00 | Topic approval and team setup | Pre-Sprint | Week 1 | 2 Nov 2026 | 3 Nov 2026 | 2 days | All | — |
| G-01 | Requirement gathering and stakeholder analysis | Pre-Sprint | Week 1 | 3 Nov 2026 | 5 Nov 2026 | 3 days | Pema | — |
| G-02 | Backlog and initial requirements | Pre-Sprint | Week 1 | 5 Nov 2026 | 7 Nov 2026 | 3 days | Pema, Bhudev | — |
| G-03 | Repository and Trello setup | Pre-Sprint | Week 1 | 6 Nov 2026 | 8 Nov 2026 | 3 days | Abhinash, Pema | — |
| G-04 | Core user and property features | SP-1 | Weeks 2–3 | 9 Nov 2026 | 22 Nov 2026 | 14 days | All | T-01 to T-06 |
| G-05 | Property search and detail design | SP-1 | Weeks 2–3 | 9 Nov 2026 | 22 Nov 2026 | 14 days | Bhudev, Abhinash | T-05, T-06 |
| G-06 | Sprint 1 tests, review, and retrospective | SP-1 | End of Week 3 | 21 Nov 2026 | 22 Nov 2026 | 2 days | All | T-01 to T-06 |
| G-07 | Rental application and approval features | SP-2 | Weeks 4–5 | 23 Nov 2026 | 6 Dec 2026 | 14 days | All | T-07, T-08 |
| G-08 | Agreement, payment, and maintenance design | SP-2 | Weeks 4–5 | 23 Nov 2026 | 6 Dec 2026 | 14 days | Bhudev, Abhinash | T-09, T-10, T-11 |
| G-09 | Admin functions and tests | SP-2 | Weeks 4–5 | 23 Nov 2026 | 6 Dec 2026 | 14 days | Pema, Abhinash | T-12 |
| G-10 | Sprint 2 review and retrospective | SP-2 | End of Week 5 | 5 Dec 2026 | 6 Dec 2026 | 2 days | All | T-07 to T-12 |
| G-11 | Final documentation and deployment plan | Post-Sprint | Week 6 | 7 Dec 2026 | 10 Dec 2026 | 4 days | All | — |
| G-12 | Final report review and submission | Post-Sprint | Week 6 | 11 Dec 2026 | 13 Dec 2026 | 3 days | All | — |

The visual schedule is provided in `project-management/gantt-chart.svg`, and the schedule data is in `project-management/gantt-schedule.csv`. The chart includes G-00 to G-12 activities and T-01 to T-12 sprint tasks, with owners and story points. Pre-Sprint, SP-1, SP-2, and Post-Sprint are distinguished in the visual chart. These simulated dates should remain identified as such in the final report.

## Sprint task allocation shown in the visual chart

The visual Gantt chart also includes each sprint task as a separate row so the task ID, work description, owner, and sprint allocation can be checked together. The task bars use the full two-week sprint window because the project records do not contain verified individual task start and end dates. These are planned allocation windows, not claims that each person worked on every task for all 14 days.

| Task ID | Task | Sprint | Planned start | Planned end | Owner | Points |
|---|---|---|---|---|---|---:|
| T-01 | Registration form and required fields | SP-1 | 9 Nov 2026 | 22 Nov 2026 | Pema | 3 |
| T-02 | Login and role access flow | SP-1 | 9 Nov 2026 | 22 Nov 2026 | Bhudev | 3 |
| T-03 | Property listing form and data fields | SP-1 | 9 Nov 2026 | 22 Nov 2026 | Bhudev | 5 |
| T-04 | Listing update and removal rules | SP-1 | 9 Nov 2026 | 22 Nov 2026 | Pema | 3 |
| T-05 | Property search and filter function | SP-1 | 9 Nov 2026 | 22 Nov 2026 | Abhinash | 5 |
| T-06 | Property detail view | SP-1 | 9 Nov 2026 | 22 Nov 2026 | Abhinash | 3 |
| T-07 | Rental application workflow | SP-2 | 23 Nov 2026 | 6 Dec 2026 | Bhudev | 5 |
| T-08 | Owner application decision process | SP-2 | 23 Nov 2026 | 6 Dec 2026 | Pema | 5 |
| T-09 | Rental agreement data fields | SP-2 | 23 Nov 2026 | 6 Dec 2026 | Bhudev | 5 |
| T-10 | Payment history view | SP-2 | 23 Nov 2026 | 6 Dec 2026 | Abhinash | 3 |
| T-11 | Maintenance request form and status | SP-2 | 23 Nov 2026 | 6 Dec 2026 | Abhinash | 3 |
| T-12 | Administrator user and listing controls | SP-2 | 23 Nov 2026 | 6 Dec 2026 | Pema | 5 |


