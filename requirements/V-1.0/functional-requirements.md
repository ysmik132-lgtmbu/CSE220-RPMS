# Functional Requirements

**Document ID:** DOC-02-FR · **Version:** V-1.1 · **Status:** Updated draft for team review

| ID | Requirement | Priority | Story |
|---|---|---|---|
| FR-01 | The system shall allow users to register using required personal details and an email address. | High | US-01 |
| FR-02 | The system shall authenticate users using their login credentials. | High | US-02 |
| FR-03 | The system shall allow property owners to add property listings. | High | US-03 |
| FR-04 | The system shall allow owners to update and delete their own listings. | Medium | US-04 |
| FR-05 | The system shall allow tenants to search properties by location, property type, and price range. | High | US-05 |
| FR-06 | The system shall display property descriptions, rent, images, and availability. | High | US-06 |
| FR-07 | The system shall allow logged-in tenants to submit rental applications. | High | US-07 |
| FR-08 | The system shall allow property owners to approve or reject applications for their listings. | High | US-08 |
| FR-09 | The system shall allow owners to record rental agreement details. | Medium | US-09 |
| FR-10 | The system shall maintain rent payment records and display them to the relevant tenant. | Medium | US-10 |
| FR-11 | The system shall allow logged-in tenants to submit a maintenance request for an associated property with a description. The system shall assign an initial Open status, allow the owner to update the status to In Progress and Resolved, and allow the tenant to view and track the request. | Medium | US-11 |
| FR-12 | The system shall allow administrators to manage users and property listings. | Medium | US-12 |

## FR-11 diagram alignment note

The written requirement follows D-ACT-02 and D-CL-01. The tenant must enter a description before submitting the request. The request is associated with a property, and its status follows the activity diagram: Open, In Progress, and Resolved. The diagrams do not show an issue-category field, so it is not listed as a required request field here. The questionnaire preference for submitting without an initial description remains recorded as stakeholder feedback, but it is not the behaviour shown in the current diagrams.
