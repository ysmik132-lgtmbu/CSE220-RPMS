# Abhinash Feature Design Notes

**Document ID:** DOC-04-DSGN-ABH  
**Version:** V-1.0  
**Owner:** Abhinash  
**Status:** Initial design proposal for team review

These notes address only the tasks assigned to Abhinash in Section 7.3 of the RPMS project report. They describe proposed screen behavior and data shown; they do not claim that the application has been implemented.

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

The project scope also mentions property type and availability as search criteria. These can be included as additional filters if the group confirms them during requirements review. FR-05 itself explicitly names location and price range, so those two filters are the required baseline.

### Proposed validation and behavior

- Minimum and maximum rent must be valid non-negative numeric values.
- Minimum rent must not exceed maximum rent.
- Results should match the selected location and price range.
- Clearing filters should return the search view to its default state.
- A search with no matching listings should show a helpful empty state rather than unrelated results.

### Acceptance criteria from the report

A tenant can filter properties by location and price, and results match the selected filters.

## T-06 — Property Detail View

**Linked story:** US-06  
**Requirement:** FR-06  
**Sprint:** SP-1  
**Priority:** High

**User story:** As a tenant, I want to view property details and images so that I can evaluate a property.

### Proposed detail view

Display the following information for the selected property:
- Property description.
- Location.
- Rent amount.
- Property images.
- Availability.

A clear route back to search results should be provided. If the property no longer exists or is unavailable, show a clear unavailable/not-found message. If no image is available, use a neutral placeholder rather than a broken image.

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

The report explicitly says that V-1.0 records payment information but does not process bank transactions. Any payment details beyond the report's stated scope must be confirmed by the group before being treated as requirements.

### Acceptance criteria from the report

A tenant can view payment records associated with their rental, and another tenant's records are not visible.

## T-11 — Maintenance Request Form and Status

**Linked story:** US-11  
**Requirement:** FR-11  
**Sprint:** SP-2  
**Priority:** Medium

**User story:** As a tenant, I want to submit maintenance requests so that property problems can be reported.

### Proposed request form

- Property/rental association.
- Maintenance issue description.
- Submit action.
- Confirmation that the request was received.

### Proposed status view

- List the tenant's submitted requests.
- Display the current status for each request.
- Keep each request associated with the correct tenant and property.
- Show a clear empty state when the tenant has no requests.

The report requires a description and a trackable status. Exact status names (for example, Submitted, In Progress, Resolved) are design suggestions and should be agreed by the team before they are finalized.

### Acceptance criteria from the report

A tenant can submit a maintenance issue with a description, and the request receives a trackable status.

## Traceability and review

| Task | User story | Functional requirement | Test group |
|---|---|---|---|
| T-05 | US-05 | FR-05 | TC-T-05-01 to TC-T-05-08 |
| T-06 | US-06 | FR-06 | TC-T-06-01 to TC-T-06-08 |
| T-10 | US-10 | FR-10 | TC-T-10-01 to TC-T-10-08 |
| T-11 | US-11 | FR-11 | TC-T-11-01 to TC-T-11-08 |

Review these notes with the team and update them only after agreed changes.