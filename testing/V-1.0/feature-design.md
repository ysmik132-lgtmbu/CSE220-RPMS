# Abhinash Feature Design Notes

**Document ID:** DOC-04-DSGN-ABH  
**Version:** V-1.3  
**Owner:** Abhinash  
**Status:** Feature design notes updated; proposed behaviour only, not implemented

These notes address only the tasks assigned to Abhinash in Section 7.3 of the RPMS project report. They describe proposed screen behaviour and data shown; they do not claim that the application has been implemented.

## T-05 — Property Search and Filters

**Linked story:** US-05  
**Requirement:** FR-05  
**Sprint:** SP-1  
**Priority:** High

**User story:** As a tenant, I want to search properties by location and price so that I can find suitable rentals.

### Proposed search view

- Location field.
- Minimum rent field.
- Maximum rent field.
- Search / Apply Filters action.
- Clear Filters action.
- Results list showing a short property summary and a link to its detail view.
- No-results message when no listing matches.

The project scope also mentions property type and availability as search criteria. FR-05 explicitly names location and price range, so those two filters are the required baseline.

### Proposed validation and behaviour

- Rent values must be valid non-negative numbers.
- The minimum rent must not exceed the maximum rent, subject to the team's decision on whether to warn or automatically swap values.
- Results should match the selected location and price range.
- Clearing filters should return the search view to its default state.
- A search with no matching listings should show a helpful empty state rather than unrelated results.

### Questionnaire feedback requiring a decision

Three target stakeholders answered the questionnaire. Two preferred typing minimum and maximum rent; two preferred automatic swapping when the minimum exceeds the maximum; two preferred suggestions for nearby or similar properties when there are no results. All three rated exact filter matching 4/5. The location-only question was answered “only the cheapest properties” by all three, but this should be clarified because FR-05 does not specify that location-only searches must return only the cheapest listings.

The current simulated test case TC-T-05-05 uses validation feedback as its expected behaviour. The questionnaire preference for automatic swapping has not been approved as a formal requirement, so the test expectation remains provisional until the team decides the rule. Its simulated failure is not evidence of an implemented defect.

### Acceptance criteria from the report

A tenant can filter properties by location and price, and results match the selected filters.

## T-06 — Property Detail View

**Linked story:** US-06  
**Requirement:** FR-06  
**Sprint:** SP-1  
**Priority:** High

**User story:** As a tenant, I want to view property details and images so that I can evaluate a property.

### Proposed detail view

Display:
- Property description.
- Location.
- Rent amount.
- Property images.
- Availability.

A clear route back to search results should be provided. If the property no longer exists or is unavailable, show a clear unavailable/not-found message.

### Questionnaire feedback requiring a decision

The three target respondents selected different expected photo counts. Two preferred an error message when a photo fails to load, while one preferred a placeholder that keeps other details visible. Two preferred showing “Not provided” for missing optional details, while one preferred hiding those fields. Consider a placeholder plus a short error notice, but confirm the final rule with the team.

### Acceptance criteria from the report

A property detail page displays its description, location, rent, images, and availability.

## T-10 — Payment History View

**Linked story:** US-10  
**Requirement:** FR-10  
**Sprint:** SP-2  
**Priority:** Medium

**User story:** As a tenant, I want to view my rent payment history so that I can track previous payments.

### Proposed payment-history view

- Show only records belonging to the authenticated tenant.
- Display available recorded details, such as amount, payment date, rental reference, and recorded status, when those fields exist in the approved data model.
- Show an empty-state message if no records exist.
- Do not expose another tenant's records.
- Do not provide bank transfer or payment-gateway functions.

### Questionnaire feedback requiring a decision

All three target respondents rated privacy of their own payment records 4/5. Two preferred redirecting unauthenticated users to login. Two preferred oldest payments first, while one preferred grouping by month/year. The report does not define a required sort order, so confirm this before adding it to acceptance criteria.

The report explicitly says that V-1.0 records payment information but does not process bank transactions.

### Acceptance criteria from the report

A tenant can view payment records associated with their rental, and another tenant's records are not visible.

## T-11 — Maintenance Request Form and Status

**Linked story:** US-11  
**Requirement:** FR-11  
**Sprint:** SP-2  
**Priority:** Medium

**User story:** As a tenant, I want to submit and track a maintenance request, even if I need to add the full description later, so that I can report a property problem quickly.

### Proposed request form and status view

- Authenticated tenant account.
- Valid rental/property association belonging to the tenant.
- Required issue category.
- Optional description at initial submission.
- Confirmation that the request was received.
- Initial trackable status.
- List of the tenant's submitted requests and their current statuses.
- Ability to add or update the description after submission.
- Clear empty state when the tenant has no requests.

### Questionnaire finding and resolved project decision

All three target stakeholder respondents selected “allow it and ask for details later” for a maintenance request submitted without a description.

**Decision RG-01 for this simulated project:** The description is optional at initial submission. A request still requires an authenticated tenant, a valid rental/property association, and an issue category. The request receives a trackable initial status, and the tenant can add or update its description later.

This decision has been applied consistently to FR-11, US-11, the backlog acceptance criteria, and test case TC-T-11-05. TC-T-11-03 checks the negative case of submitting without the required issue category. The decision is recorded in `requirements/V-1.0/requirements-gathering.md` and remains subject to team/instructor review.

All three respondents wanted to view only recent past requests. The word “recent” has no agreed time period yet, so it is not added as a measurable requirement in this version.

## Cross-feature notes

The questionnaire suggests that authentication, clear navigation, and clear error messages matter. Three target respondents rated login importance 4/5 for payment history and maintenance requests. The average rating for simple navigation was 4/5 and for clear error messages was 3.3/5.

## Traceability

| Task | User story | Functional requirement | Test group |
|---|---|---|---|
| T-05 | US-05 | FR-05 | TC-T-05-01 to TC-T-05-08 |
| T-06 | US-06 | FR-06 | TC-T-06-01 to TC-T-06-08 |
| T-10 | US-10 | FR-10 | TC-T-10-01 to TC-T-10-08 |
| T-11 | US-11 | FR-11 | TC-T-11-01 to TC-T-11-08 |

## Open decisions

- Confirm the invalid rent-range behaviour for T-05: validation warning or automatic swapping.
- Confirm the preferred handling of failed property images and missing optional details for T-06.
- Confirm the preferred payment-history ordering for T-10.
- Define what “recent” means for maintenance request history before treating it as a measurable requirement.

Only team-approved decisions should be reflected as formal requirements. These notes are design proposals, not implementation evidence.
