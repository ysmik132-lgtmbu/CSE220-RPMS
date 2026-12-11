# RPMS Test Plan

**Document ID:** DOC-05-TC  
**Version:** V-1.2  
**Prepared by:** Abhinash  
**Project:** Rental Property Management System (RPMS)  
**Status:** Test design package; execution not performed

## 1. Purpose

This plan defines the test design and future execution approach for RPMS. It follows Section 13 of the project report and Step 6 of the CSE 220 Lesson 8 assignment guide. The project is a software-engineering simulation. The test cases are planned scenarios, not proof that a working application exists.

## 2. Testing scope

This Abhinash package covers the four feature tasks assigned in Section 7.3 of the project report:

| Task | Story | Requirement | Feature |
|---|---|---|---|
| T-05 | US-05 | FR-05 | Property search by location and price range |
| T-06 | US-06 | FR-06 | Property detail view |
| T-10 | US-10 | FR-10 | Tenant payment history |
| T-11 | US-11 | FR-11 | Maintenance request submission and status |

The package does not replace test coverage for the remaining requirements or work assigned to Pema and Bhudev.

## 3. Test design target and versioning

Step 6 of the assignment guide recommends at least eight test cases per ticket, including four positive and four negative cases. This package contains:

- T-05: 8 cases (4 positive, 4 negative)
- T-06: 8 cases (4 positive, 4 negative)
- T-10: 8 cases (4 positive, 4 negative)
- T-11: 8 cases (4 positive, 4 negative)

**Total: 32 planned cases.**

IDs follow the project convention: `TC-T-[ticket]-[number]`. The current test specification is DOC-05-TC V-1.1. Changes must be recorded in `version-history.md`.

## 4. Testing levels

All four required testing levels are represented in the 32-case register:

- **Unit:** checks an individual function or component, such as rent-input validation.
- **Integration:** checks connected modules, such as loading payment records for the authenticated tenant.
- **System:** checks a complete feature flow against the requirement.
- **User acceptance testing (UAT):** checks whether a feature supports the intended user task.

The current planned distribution is Unit 9, Integration 8, System 8, and UAT 7. These are planned case counts, not execution counts.

## 5. Questionnaire input

The published questionnaire is linked in `questionnaire.md`. The supplied response export contains four response rows, of which three selected a target stakeholder role. Aggregated findings are recorded in `questionnaire-analysis.md`.

Survey preferences are inputs for requirements review. They do not automatically override requirements. The current simulated requirements decision RG-01 resolves the maintenance-description conflict for this draft: the initial description is optional, while authentication, a valid rental/property association, and an issue category are required. TC-T-11-05 is a positive test for submitting without an initial description; TC-T-11-03 is a negative test for omitting the required category. Other questionnaire preferences remain open for team review.

## 6. Test data and environment

Use clearly identified sample records only. Do not use real tenant identities, bank details, rental payment information, or private property-owner information. Suggested test data includes sample locations, fictional property listings, fictional tenant accounts, and sample payment/maintenance records.

The report states that RPMS records payment information but does not process bank transactions. Payment-history tests therefore check display and access to stored records only; they do not test real money transfers or payment-gateway integration.

## 7. Entry conditions

Testing can begin when:
1. The team has an approved requirement and acceptance criteria for the feature.
2. A test build, prototype, or agreed testable artifact is available.
3. Test accounts and sample records are prepared.
4. The expected result and test environment are documented.
5. Open questionnaire decisions affecting a test have been reviewed.

## 8. Exit conditions

A feature's planned test cycle can be reviewed when:
1. All planned test cases for that feature have an execution status.
2. Actual results are recorded accurately.
3. Failures are linked to unique defect IDs (BUG-01 onward).
4. Defects have an owner and severity.
5. Fixed defects are retested and the retest outcome is recorded.

Do not report a pass rate while cases remain unexecuted.

## 9. Execution record

For each test actually run against an agreed testable build, fill in Actual Result, Status, and Defect ID in `test-cases.csv`. Use only:
- **Pass:** observed result matches expected result.
- **Fail:** observed result differs from expected result.
- **Blocked:** the test could not be run because a dependency or environment was unavailable.
- **Not Executed:** no execution has taken place.

If the team performs a paper-based simulation without a working build, record it separately as **Simulated Walkthrough**. Do not label that as actual execution or use it to claim the software passed.

Record the date, tester, build/version, and evidence link when real execution begins.

## 10. Defect handling

For each failed case, create a defect using the project ID convention (BUG-01, BUG-02, ...). Record a concise title, linked test ID, steps to reproduce, expected result, actual result, severity, assignee, status, and retest result. Do not create defect IDs for hypothetical failures.

## 11. Limitations

The report's initial test table lists 20 cases and explains that the assignment guide recommends eight cases per selected ticket. This package expands Abhinash's four assigned tickets to that target. It is not a claim that all 12 requirements have eight test cases each. No working RPMS build was provided, so all 32 cases remain Not Executed.
