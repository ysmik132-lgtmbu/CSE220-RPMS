# Abhinash Feature Design Notes

**Document ID:** DOC-04-DSGN-ABH  
**Version:** V-1.1  
**Owner:** Abhinash  
**Status:** Initial design proposal with questionnaire feedback for team review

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

Do not change FR-05 or the acceptance criteria until the team confirms the intended behaviour.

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

**User story:** As a tenant, I want to submit maintenance requests so that property problems can be reported.

### Proposed request form and status view

- Property/rental association.
- Maintenance issue description.
- Submit action.
- Confirmation that the request was received.
- List of the tenant's submitted requests.
- Current status for each request.
- Clear empty state when the tenant has no requests.

### Questionnaire feedback and requirement conflict

All three target respondents selected “allow it and ask for details later” for a maintenance request submitted without a description. However, FR-11/US-11 and the current negative test case expect a description. This is a genuine conflict between the current project requirement and the questionnaire preference.

**Do not change the requirement or test case automatically.** Ask the team to decide whether a description is mandatory at submission or whether the system should allow an initial request with details added later. Record the approved decision and then update FR-11, US-11, acceptance criteria, and TC-T-11-05 together.

All three respondents wanted to view only recent past requests. The term “recent” needs a defined time period before it becomes a testable requirement.

### Acceptance criteria from the report

A tenant can submit a maintenance issue with a description, and the request receives a trackable status.

## Cross-feature notes

The questionnaire suggests that authentication, clear navigation, and clear error messages matter. Three target respondents rated login importance 4/5 for payment history and maintenance requests. The average rating for simple navigation was 4/5 and for clear error messages was 3.3/5.

## Traceability

| Task | User story | Functional requirement | Test group |
|---|---|---|---|
| T-05 | US-05 | FR-05 | TC-T-05-01 to TC-T-05-08 |
| T-06 | US-06 | FR-06 | TC-T-06-01 to TC-T-06-08 |
| T-10 | US-10 | FR-10 | TC-T-10-01 to TC-T-10-08 |
| T-11 | US-11 | FR-11 | TC-T-11-01 to TC-T-11-08 |

Review open decisions with the team. Only approved changes should be reflected in the requirements and test register.
