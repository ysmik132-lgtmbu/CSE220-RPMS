# Functional Requirements – V-1.0

Project: Rental Property Management System (RPMS)

These requirements describe the main functions the proposed system must provide. They are based on the project's V-1.0 requirements plan.

| ID | Functional requirement | Priority | Related user story |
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
| FR-11 | The system shall allow tenants to submit and track maintenance requests. | Medium | US-11 |
| FR-12 | The system shall allow administrators to manage users and property listings. | Medium | US-12 |

## Notes
- Only an owner may update or delete that owner's property listings.
- Tenants must be logged in before submitting a rental application.
- Tenants should only see payment records associated with their own rental.
- Administrator functions must not be available to ordinary users.

These requirements are a proposed V-1.0 baseline and should be checked with the project stakeholders before implementation.
