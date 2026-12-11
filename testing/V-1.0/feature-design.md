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

**User story:** As a tenant, I want to search properties by location, property type, and price so that I can find suitable rentals.

### Proposed search view

- Location field.
- Property type field.
- Minimum rent field.
- Maximum rent field.
- Search / Apply Filters action.
- Clear Filters action.
- Results list showing a short property summary and a link to its detail view.
- No-results message when no listing matches.

D-ACT-01 shows location, property type, and price as the property search criteria. The search view therefore includes all three.

### Proposed validation and behaviour

- Rent values must be valid non-negative numbers.
- The minimum rent must not exceed the maximum rent, subject to the team's decision on whether to warn or automatically swap values.
- Results should match the selected location, property type, and price range.
- Clearing filters should return the search view to its default state.
- A search with no matching listings should show a helpful empty state rather than unrelated results.

### Questionnaire feedback requiring a decision

Three target stakeholders answered the questionnaire. Two preferred typing minimum and maximum rent; two preferred automatic swapping when the minimum exceeds the maximum; two preferred suggestions for nearby or similar properties when there are no results. All three rated exact filter matching 4/5. The location-only question was answered “only the cheapest properties” by all three, but this should be clarified because FR-05 does not specify that location-only searches must return only the cheapest listings.

The current simulated test case TC-T-05-05 uses validation feedback as its expected behaviour. The questionnaire preference for automatic swapping has not been approved as a formal requirement, so the test expectation remains provisional until the team decides the rule. Its simulated failure is not evidence of an implemented defect.

### Acceptance criteria from the report

A tenant can filter properties by location, property type, and price, and results match the selected filters.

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

**User story:** As a tenant, I want to submit and track a maintenance request with a description so that I can report a property problem.

### Proposed request form and status view

- Authenticated tenant account.
- Valid property association belonging to the tenant.
- Required issue description.
- Confirmation that the request was received.
- Initial status of Open.
- List of the tenant's submitted requests and their current statuses.
- Owner can update the status to In Progress and then Resolved.
- Clear empty state when the tenant has no requests.

### Diagram alignment

All three target stakeholder respondents preferred allowing a request without an initial description. However, D-ACT-02 shows a required description: when no description is provided, the tenant returns to the form instead of submitting. The written requirement and test design follow that existing diagram.

The request is linked to a property as shown in D-CL-01. Its status starts as Open and is updated by the owner to In Progress and then Resolved, as shown in D-ACT-02. The diagrams do not show an issue-category field, so the form does not list one as a required field.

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
