# Report-Ready Update — Section 13: Testing Strategy and Test Cases

**Document:** DOC-01 RPMS Project Report  
**Related artifact:** DOC-05-TC V-1.1  
**Status:** Draft text for insertion after team review

## 13. Testing Strategy and Test Cases

Testing is planned at four levels: unit, integration, system, and user acceptance testing. Test cases include positive and negative scenarios and use unique IDs linked to functional requirements and user stories.

### 13.1 Testing Levels

Retain the four testing-level descriptions in the current report. The Abhinash test register includes all four levels.

### 13.2 Test Cases

The initial report table contained 20 examples. The expanded Abhinash test register contains **32 planned cases** for the four tasks assigned to Abhinash:

| Task | Requirement / Story | Positive | Negative | Total |
|---|---|---:|---:|---:|
| T-05 — Property Search and Filters | FR-05 / US-05 | 4 | 4 | 8 |
| T-06 — Property Detail View | FR-06 / US-06 | 4 | 4 | 8 |
| T-10 — Rent Payment History | FR-10 / US-10 | 4 | 4 | 8 |
| T-11 — Maintenance Requests | FR-11 / US-11 | 4 | 4 | 8 |
| **Total** | | **16** | **16** | **32** |

The full test inputs, preconditions, expected results, test types, testing levels, and execution fields are in `testing/V-1.0/test-cases.csv`.

### 13.3 Questionnaire Input to Requirements Review

The published RPMS User Questionnaire is available at:
https://docs.google.com/forms/d/e/1FAIpQLSfJZDUJ7qVbr4NTtevYLLhZpm790eX1nLUgL-ePyeHbVmxeNw/viewform?usp=header

The response export supplied to the team contains four response rows. Three respondents selected a target stakeholder role (one rental seeker, one current tenant, and one property owner/landlord). One general response selected “just checking what this is” and is excluded from the primary stakeholder preference counts.

The questionnaire findings are preliminary because the target sample is small. They highlighted preferences for typed rent limits, accurate search results, private payment records, maintenance request status, and login before accessing payment or maintenance records. A notable finding concerned maintenance requests: all three target respondents preferred allowing a request to be submitted without an initial description. For this simulated requirements draft, decision RG-01 makes the initial description optional while retaining authentication, a valid rental/property association, and a required issue category. FR-11, US-11, and the test cases have been aligned with this decision. It remains subject to team/instructor review.

See `requirements/V-1.0/stakeholder-analysis.md` and `requirements/V-1.0/requirements-gathering.md` for the simulated stakeholder and elicitation records, and `testing/V-1.0/questionnaire-analysis.md` for detailed aggregated findings. Questionnaire responses are requirements input; they are not software test results.

### 13.4 Test Execution Summary

| Testing level | Planned cases | Passed | Failed | Pending / Not Executed |
|---|---:|---:|---:|---:|
| Unit | 9 | 0 | 0 | 9 |
| Integration | 8 | 0 | 0 | 8 |
| System | 8 | 0 | 0 | 8 |
| User acceptance testing | 7 | 0 | 0 | 7 |
| **Total** | **32** | **0** | **0** | **32** |

**Execution status:** The 32 cases are test designs only. No working RPMS build or test environment was supplied, so no Pass/Fail result is claimed. If the group performs a paper-based exercise, label it as a simulated walkthrough rather than actual software execution. For any future real failure, create a defect ID (BUG-01 onward), record severity and owner, and document retest results.

