# Functional Requirements

**Document ID:** DOC-02-FR · **Version:** V-1.1 · **Status:** Updated draft for team review

| ID | Requirement | Priority | Story |
|---|---|---|---|
| FR-01 | The system shall allow users to register using required personal details and an email address. | High | US-01 |
| FR-02 | The system shall authenticate users using their login credentials. | High | US-02 |
| FR-03 | The system shall allow property owners to add property listings. | High | US-03 |
| FR-04 | The system shall allow owners to update and delete their own listings. | Medium | US-04 |
| FR-05 | The system shall allow tenants to search properties by location and price range. | High | US-05 |
| FR-06 | The system shall display property descriptions, rent, images, and availability. | High | US-06 |
| FR-07 | The system shall allow logged-in tenants to submit rental applications. | High | US-07 |
| FR-08 | The system shall allow property owners to approve or reject applications for their listings. | High | US-08 |
| FR-09 | The system shall allow owners to record rental agreement details. | Medium | US-09 |
| FR-10 | The system shall maintain rent payment records and display them to the relevant tenant. | Medium | US-10 |
| FR-11 | The system shall allow logged-in tenants to submit a maintenance request for an associated rental using a category and property association; a description may be added at submission or provided later. The system shall assign a trackable status and allow the tenant to view the request. | Medium | US-11 |
| FR-12 | The system shall allow administrators to manage users and property listings. | Medium | US-12 |

## FR-11 change note

V-1.1 clarifies that a description is optional at initial submission. This change follows the supplied questionnaire export, where all three target stakeholder respondents preferred being able to submit the request first and provide details later. To keep a request actionable and correctly linked, the tenant must still be authenticated and the request must be associated with a valid rental/property and a selected issue category. The tenant can add or update the description after submission. This is a simulated requirements decision for the RPMS coursework and should be confirmed by the team during review.
