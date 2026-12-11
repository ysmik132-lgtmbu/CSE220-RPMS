# RPMS Test Plan

**Document ID:** DOC-05-TC  
**Version:** V-1.3  
**Prepared by:** Abhinash  
**Project:** Rental Property Management System (RPMS)  
**Status:** Simulated walkthrough completed; real software execution not performed

## 1. Purpose

This plan defines the test design and the recorded simulated walkthrough for RPMS. It follows Section 13 of the project report and Step 6 of the CSE 220 Lesson 8 assignment guide. The project is a software-engineering simulation. The outcomes below are paper-based assumed results used to complete the coursework simulation; they are not observations from a working application.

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

Step 6 of the assignment guide recommends at least eight test cases per ticket, including four positive and four negative cases. This package contains 32 cases:

- T-05: 8 cases (4 positive, 4 negative)
- T-06: 8 cases (4 positive, 4 negative)
- T-10: 8 cases (4 positive, 4 negative)
- T-11: 8 cases (4 positive, 4 negative)

**Total: 32 cases.** The test specification is DOC-05-TC V-1.3.

## 4. Testing levels

All four required testing levels are represented:

- **Unit:** checks an individual function or component.
- **Integration:** checks connected modules.
- **System:** checks a complete feature flow against the requirement.
- **User acceptance testing (UAT):** checks whether a feature supports the intended user task.

The register contains Unit 9, Integration 8, System 8, and UAT 7 cases.

## 5. Questionnaire input

The published questionnaire is linked in `questionnaire.md`. The supplied response export contains four response rows, of which three selected a target stakeholder role. Aggregated findings are recorded in `questionnaire-analysis.md`.

The simulated requirements decision RG-01 resolves the maintenance-description conflict for this draft: the initial description is optional, while authentication, a valid rental/property association, and an issue category are required. TC-T-11-05 is a positive case for submitting without an initial description; TC-T-11-03 is a negative case for omitting the required category.

## 6. Test data and environment

Only fictional sample records are used in this paper-based exercise. No real tenant identities, bank details, rental payment information, or private property-owner information are used. Suggested records include sample locations, fictional property listings, fictional tenant accounts, and sample payment/maintenance records.

The report states that RPMS records payment information but does not process bank transactions. Payment-history scenarios therefore cover display and access to stored records only.

## 7. Entry conditions

For a real software test cycle, the team would need an approved requirement, a testable build or prototype, sample accounts and records, documented expected results, and an agreed environment. These conditions were not available for actual execution. The current activity is therefore recorded only as a simulated walkthrough.

## 8. Exit conditions

For this simulated exercise, each of the 32 cases has a recorded assumed outcome. This does not establish that the software works. A real test cycle must record observed results, defects, owners, severity, and retest outcomes.

## 9. Simulated execution record

A paper-based walkthrough was recorded for all 32 cases on **11 December 2026**. **Tester:** Abhinash (simulated project role). **Build/version:** Not applicable; no working RPMS build was supplied. **Evidence:** simulated test register in this repository; no application screenshots or runtime logs are claimed.

The `Actual Result` field is deliberately labelled “Simulated walkthrough” and describes an assumed outcome based on the documented scenario. The `Execution Mode` field is set to `Simulated Walkthrough`. All 32 statuses are `Pass (Simulated)` because the paper-based walkthrough assumes the expected behaviour for the coursework model. These are not actual software passes and must not be reported as proof of implementation, deployment, or successful testing.

## 10. Defect handling

No real defects were observed because no application was run. No defect IDs are created. If a real test later fails, create a defect using BUG-01, BUG-02, and so on, and record the linked test, reproduction steps, severity, owner, status, and retest result.

## 11. Limitations

The report's initial test table lists 20 cases. This package expands Abhinash's four assigned tickets to the recommended eight cases per ticket. It does not claim all 12 requirements have eight cases each. The simulated results complete a paper-based coursework walkthrough only; actual execution requires a working RPMS build and test environment.