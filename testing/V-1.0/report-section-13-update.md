# Report-Ready Update — Section 13: Testing Strategy and Test Cases

**Document:** DOC-01 RPMS Project Report  
**Related artifact:** DOC-05-TC V-1.4  
**Status:** Draft text for insertion after team review

## 13. Testing Strategy and Test Cases

Testing is planned at four levels: unit, integration, system, and user acceptance testing. The Abhinash test register contains 32 cases for T-05, T-06, T-10, and T-11, with four positive and four negative cases per task.

### 13.1 Testing Levels

The test register includes Unit (9), Integration (8), System (8), and UAT (7) cases.

### 13.2 Simulated Test Results

A paper-based simulated walkthrough was recorded for all 32 cases. The summary is:

| Testing level | Cases | Pass (Simulated) | Fail (Simulated) |
|---|---:|---:|---:|
| Unit | 9 | 8 | 1 |
| Integration | 8 | 8 | 0 |
| System | 8 | 8 | 0 |
| User acceptance testing | 7 | 7 | 0 |
| **Total** | **32** | **31** | **1** |

The simulated failure is **TC-T-05-05**, which checks a minimum rent greater than the maximum rent. The assumed result is that the invalid range is accepted and an empty result is shown instead of validation feedback. This illustrates a possible validation issue in the simulated project scenario.

### 13.3 Questionnaire Input and Requirements Decision

The published RPMS User Questionnaire is available at:
https://docs.google.com/forms/d/e/1FAIpQLSfJZDUJ7qVbr4NTtevYLLhZpm790eX1nLUgL-ePyeHbVmxeNw/viewform?usp=header

The supplied response export contains four rows: three target stakeholder responses and one general response. Findings are preliminary due to the small sample. The maintenance activity diagram requires a description before submission. The request is linked to a property, starts with Open status, and can be updated by the owner to In Progress and Resolved. FR-11, US-11, and the related test cases follow this diagram.

### 13.4 Execution Limitation

These are paper-based simulated outcomes, not results observed from a working application. No working RPMS build, test environment, runtime logs, or application screenshots were supplied. The simulated failure is not a confirmed software defect. Actual software execution is required before reporting real pass/fail results.