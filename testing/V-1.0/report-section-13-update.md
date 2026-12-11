# Report-Ready Update — Section 13: Testing Strategy and Test Cases

**Document:** DOC-01 RPMS Project Report  
**Related artifact:** DOC-05-TC V-1.3  
**Status:** Draft text for insertion after team review

## 13. Testing Strategy and Test Cases

Testing is described at four levels: unit, integration, system, and user acceptance testing. Test cases include positive and negative scenarios and use unique IDs linked to functional requirements and user stories.

### 13.1 Testing Levels

The Abhinash test register includes all four testing levels.

### 13.2 Test Cases

The initial report table contained 20 examples. The expanded Abhinash test register contains **32 cases** for the four tasks assigned to Abhinash:

| Task | Requirement / Story | Positive | Negative | Total |
|---|---|---:|---:|---:|
| T-05 — Property Search and Filters | FR-05 / US-05 | 4 | 4 | 8 |
| T-06 — Property Detail View | FR-06 / US-06 | 4 | 4 | 8 |
| T-10 — Rent Payment History | FR-10 / US-10 | 4 | 4 | 8 |
| T-11 — Maintenance Requests | FR-11 / US-11 | 4 | 4 | 8 |
| **Total** | | **16** | **16** | **32** |

The full test inputs, preconditions, expected results, simulated result notes, test types, testing levels, and execution-mode fields are in `testing/V-1.0/test-cases.csv`.

### 13.3 Questionnaire Input to Requirements Review

The published RPMS User Questionnaire is available at:
https://docs.google.com/forms/d/e/1FAIpQLSfJZDUJ7qVbr4NTtevYLLhZpm790eX1nLUgL-ePyeHbVmxeNw/viewform?usp=header

The response export supplied to the team contains four response rows. Three respondents selected a target stakeholder role (one rental seeker, one current tenant, and one property owner/landlord). One general response selected “just checking what this is” and is excluded from the primary stakeholder preference counts.

The questionnaire findings are preliminary because the target sample is small. They highlighted preferences for typed rent limits, accurate search results, private payment records, maintenance request status, and login before accessing payment or maintenance records. A notable finding concerned maintenance requests: all three target respondents preferred allowing a request to be submitted without an initial description. For this simulated requirements draft, decision RG-01 makes the initial description optional while retaining authentication, a valid rental/property association, and a required issue category. FR-11, US-11, and the test cases have been aligned with this decision. It remains subject to team/instructor review.

See `requirements/V-1.0/stakeholder-analysis.md` and `requirements/V-1.0/requirements-gathering.md` for the simulated stakeholder and elicitation records, and `testing/V-1.0/questionnaire-analysis.md` for detailed aggregated findings. Questionnaire responses are requirements input; they are not software test results.

### 13.4 Test Execution Summary

| Testing level | Planned cases | Pass (Simulated) | Fail (Simulated) | Pending / Not Executed |
|---|---:|---:|---:|---:|
| Unit | 9 | 9 | 0 | 0 |
| Integration | 8 | 8 | 0 | 0 |
| System | 8 | 8 | 0 | 0 |
| User acceptance testing | 7 | 7 | 0 | 0 |
| **Total** | **32** | **32** | **0** | **0** |

**Execution note:** A paper-based simulated walkthrough was recorded for all 32 scenarios on 11 December 2026. All 32 are marked **Pass (Simulated)** because the coursework model assumes the expected outcome for each documented scenario. No working RPMS build or test environment was available, so these are not actual software execution results and do not prove that an application has been implemented or passed testing. The test register labels every result and execution mode accordingly.