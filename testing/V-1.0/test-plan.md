# RPMS Test Plan

**Document ID:** DOC-05-TC  
**Version:** V-1.0  
**Prepared by:** Abhinash  
**Project:** Rental Property Management System (RPMS)  
**Status:** Draft — test design only

## 1. Purpose

This plan defines how the team will prepare and later execute tests for RPMS. It follows Section 13 of the project report and the CSE 220 Lesson 8 assignment guide. The project is a simulated software engineering exercise. Test execution must not be claimed until a working test build or an explicitly approved prototype is available.

## 2. Testing scope

This initial Abhinash test package covers the four feature tasks assigned in Section 7.3 of the report:

| Task | Story | Requirement | Feature |
|---|---|---|---|
| T-05 | US-05 | FR-05 | Property search by location and price range |
| T-06 | US-06 | FR-06 | Property detail view |
| T-10 | US-10 | FR-10 | Tenant payment history |
| T-11 | US-11 | FR-11 | Maintenance request submission and status |

The remaining requirements and shared testing work must be coordinated with Pema and Bhudev. In particular, T-09 is shared between Pema and Abhinash in the Gantt plan, while the task breakdown in Section 7.3 assigns T-09 to Bhudev; the team should retain the report's task table as the primary ownership reference and confirm the Gantt discrepancy before assigning work.

## 3. Test design target

The assignment guide recommends at least eight test cases per ticket: four positive and four negative. This package therefore contains:

- T-05: 8 cases (4 positive, 4 negative)
- T-06: 8 cases (4 positive, 4 negative)
- T-10: 8 cases (4 positive, 4 negative)
- T-11: 8 cases (4 positive, 4 negative)

**Total: 32 planned test cases.**

Test IDs follow the guide's ticket-based pattern: `TC-T-05-01` through `TC-T-05-08`, and likewise for T-06, T-10, and T-11.

## 4. Testing levels

- **Unit testing:** checks an individual function or component, such as validation of a price range.
- **Integration testing:** checks connected parts, such as retrieving payment records for the authenticated tenant.
- **System testing:** checks a complete feature flow against the requirement.
- **User acceptance testing (UAT):** checks whether the feature supports the intended tenant task.

All four levels are represented in the test register. The summary is a plan, not an execution report.

## 5. Test data and environment

Use clearly identified sample records only. Do not use real tenant identities, bank details, rental payment information, or private property-owner information. Suggested test data includes sample locations, fictional property listings, fictional tenant accounts, and sample payment/maintenance records.

The report states that RPMS records payment information but does not process bank transactions. Payment-history tests must therefore check display and access to stored records only; they must not test real money transfers or payment-gateway integration.

## 6. Entry conditions

Testing can begin when:
1. The team has an approved requirement and acceptance criteria for the feature.
2. A test build, prototype, or agreed testable artifact is available.
3. Test accounts and sample records are prepared.
4. The expected result and test environment are documented.

## 7. Exit conditions

A feature's planned test cycle can be reviewed when:
1. All planned test cases for that feature have an execution status.
2. Actual results are recorded accurately.
3. Failures are linked to unique defect IDs (BUG-01 onward).
4. Defects have an owner and severity.
5. Fixed defects are retested and the retest outcome is recorded.

The team should not report a pass rate while cases remain unexecuted.

## 8. Execution record

For each executed case, fill in Actual Result, Status, and Defect ID in `test-cases.csv`. Use only:
- **Pass:** observed result matches expected result.
- **Fail:** observed result differs from expected result.
- **Blocked:** the test could not be run because a dependency or environment was unavailable.
- **Not Executed:** no execution has taken place.

Record the date, tester, build/version, and evidence link in the team's execution notes when actual testing begins.

## 9. Defect handling

For each failed case, create a defect using the project ID convention (BUG-01, BUG-02, ...). Record a concise title, linked test ID, steps to reproduce, expected result, actual result, severity, assignee, status, and retest result. Do not create defect IDs for hypothetical failures.

## 10. Limitations

This V-1.0 package is based on the current project report. The report's initial 20-case table is explicitly described as an initial test set and notes the guide's eight-cases-per-ticket target. This package expands Abhinash's four assigned feature tickets to that target; it is not a claim that all 12 requirements have received eight cases each.