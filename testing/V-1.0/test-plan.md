# RPMS Test Plan

**Document ID:** DOC-05-TC  
**Version:** V-1.5  
**Prepared by:** Abhinash  
**Project:** Rental Property Management System (RPMS)  
**Status:** Simulated walkthrough completed; real software execution not performed

## 1. Purpose

This plan records the test design and paper-based simulated walkthrough for RPMS. The project is a software-engineering simulation. Outcomes are assumed for coursework and are not observations from a working application.

## 2. Testing scope

| Task | Story | Requirement | Feature |
|---|---|---|---|
| T-05 | US-05 | FR-05 | Property search by location, property type, and price range |
| T-06 | US-06 | FR-06 | Property detail view |
| T-10 | US-10 | FR-10 | Tenant payment history |
| T-11 | US-11 | FR-11 | Maintenance request submission and status |

## 3. Test design

The register contains 32 cases: eight per task, with four positive and four negative cases per task. It covers Unit (9), Integration (8), System (8), and UAT (7) levels.

## 4. Simulated walkthrough method and results

A paper-based walkthrough was recorded on **11 December 2026**. **Tester:** Abhinash (simulated project role). **Build/version:** Not applicable; no working RPMS build was supplied. **Evidence:** the simulated test register in this repository; no runtime logs or application screenshots are claimed.

The CSV records the assumed result for each scenario and identifies the execution mode as `Simulated Walkthrough`. The simulated results are:

- **31 Pass (Simulated)**
- **1 Fail (Simulated)**
- **0 Pending / Not Executed**

The failed scenario is **TC-T-05-05**, where a minimum rent greater than the maximum rent is accepted and produces an empty result rather than the expected validation message. This is a simulated defect scenario, not an observed application defect. It is recorded to show how a failure would be documented in the coursework simulation.

All other scenarios are marked Pass (Simulated) because the paper-based walkthrough assumes the expected outcome. These are not actual software passes and do not prove that the software works.

## 5. Questionnaire and maintenance decision

The supplied questionnaire export contains four response rows, three from target stakeholder roles. The maintenance activity diagram requires a description before submission. The request is linked to a property, starts with Open status, and can move to In Progress and Resolved. TC-T-11-03 covers submission without a description; TC-T-11-05 covers the status progression.

## 6. Entry conditions and limitations

A real software test cycle requires approved requirements, a testable build or prototype, sample accounts and records, documented expected results, and an agreed environment. These were not available for actual execution. This simulated walkthrough is a paper-based coursework activity only.

## 7. Defect handling

No real application defect was observed. TC-T-05-05 is a simulated failure used for the coursework record; it is not assigned a real defect ID. If a real test later fails, create a BUG identifier and record reproduction steps, severity, owner, status, and retest outcome.

## 8. Maintenance documentation

A planned maintenance runbook is included at `maintenance-runbook.md`. It describes a future procedure only; no live maintenance or deployment has been performed.

## 9. Conclusion

The simulated walkthrough records one failure out of 32 cases. The failure highlights the need for validation when the minimum rent is greater than the maximum rent. Actual software execution is still required before making claims about the implemented system.