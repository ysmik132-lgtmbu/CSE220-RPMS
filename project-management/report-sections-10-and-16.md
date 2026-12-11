# Report-ready additions for DOC-01

Use these sections in the report. They are aligned with the current repository records. Do not describe simulated activities as real meetings or claim that the proposed application was implemented or tested.

## 10. Version Control Document

GitHub is used to maintain the RPMS project files and record changes. The repository uses separate member branches and pull requests so that work can be reviewed before it is merged into the main branch.

| Artifact | Artifact ID | Version | Location |
|---|---|---|---|
| Functional Requirements | DOC-02-FR | V-1.0 | requirements/V-1.0/ |
| Non-Functional Requirements | DOC-03-NFR | V-1.0 | requirements/V-1.0/ |
| UML Design | DOC-04-DSGN | V-1.0 | design/ |
| Pema Assigned Task Specifications | DOC-03-PTS | V-1.0 | requirements/V-1.0/pema-assigned-task-specifications.md |
| Agile Ceremony Records | DOC-07-AC | V-1.1 | project-management/agile-ceremony-records.md |
| Version Control Record | DOC-08-VC | V-1.1 | project-management/version-control.md |
| Project Management Evidence Index | DOC-09-PM | V-1.2 | project-management/README.md |
| Gantt Schedule | DOC-09-GANTT | V-1.1 | project-management/gantt-schedule.csv and gantt-chart.svg |

The team has merged the following pull requests into main:

- Bhudev's requirements and design contribution: PR #1, merged 11 December 2026.
- Pema's project-management contribution: PR #2, merged 11 December 2026.

The Pema branch also contains later updates made after PR #2, including the consolidated Trello screenshot folder, board links, the revised Gantt/report references and completed version-control record. These later changes must be included in a follow-up pull request before they are treated as part of the final main-branch record.

The project-management version history records actual revisions to DOC-07-AC (V-1.0 to V-1.1) and DOC-09-PM (V-1.0 to V-1.2). The detailed commit references and change descriptions are in project-management/version-control.md.

## 16. Reflection and Conclusion

### 16.1 Expected Learning

The project provides practice in turning a rental-management problem into requirements, user stories, sprint tasks, UML designs and test plans. The team also gains experience using Trello to organize work and GitHub branches and pull requests to manage shared project documents.

### 16.2 Challenges and How They Were Addressed

During the documentation and repository work, the team identified a risk of confusing the Gantt activity IDs with the sprint task IDs. The Gantt activities were therefore labelled G-00 to G-12, while the sprint tasks retained T-01 to T-12. This keeps the schedule connected to the sprint plan without reusing the same identifiers.

The Pema branch also needed to be synchronized with main before the project-management updates could be safely included in the shared repository. The team used a merge commit to bring main into the Pema branch and retained the separate member contributions. The project-management evidence was then organized into a single Trello screenshot folder, with the three board links stored separately.

Another limitation is that the sprint ceremony records and Gantt dates in this report are simulated planning examples. They are not evidence that real meetings took place or that every planned activity was completed. The report should retain this distinction unless the team replaces the examples with genuine records.

### 16.3 Conclusion

The RPMS project has established a documented scope, stakeholder and requirement analysis, a 12-story product backlog, two sprint plans, task-level specifications, UML design artifacts, a Gantt schedule and a proposed testing and deployment approach. The repository and Trello boards provide a structure for organizing and reviewing these artifacts.

RPMS remains a software engineering design and management exercise in this submission. The report does not claim that a working application has been implemented, deployed or successfully tested. Any remaining test execution, genuine ceremony evidence, instructor approval and final report details should be recorded only when completed by the team.
