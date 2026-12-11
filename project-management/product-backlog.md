# Product Backlog and User Stories

**Project:** Rental Property Management System (RPMS)  
**Document ID:** DOC-01-PB  
**Version:** V-1.1  
**Status:** Draft for team review

Total planned backlog: **48 story points**. The user stories and acceptance criteria follow the project report, with the maintenance request story clarified in V-1.1 after questionnaire review.

| ID | User Story | Epic | Priority | Points | Acceptance Criteria | Initial Status |
|---|---|---|---|---:|---|---|
| US-01 | As a user, I want to register an account so that I can access the system. | EP-01 | High | 3 | A user can submit required registration details; the system rejects missing or invalid required fields; duplicate email addresses are not accepted. | To Do |
| US-02 | As a user, I want to log in securely so that I can access my account. | EP-01 | High | 3 | A registered user can log in with valid credentials; incorrect credentials do not grant access; users can log out. | To Do |
| US-03 | As an owner, I want to add property details so that tenants can view my properties. | EP-02 | High | 5 | An owner can enter required property details and save a listing; incomplete required fields are identified. | To Do |
| US-04 | As an owner, I want to edit or remove listings so that property information stays updated. | EP-02 | Medium | 3 | An owner can update or remove a listing they own; another owner cannot edit that listing. | To Do |
| US-05 | As a tenant, I want to search properties by location, property type, and price so that I can find suitable rentals. | EP-03 | High | 5 | A tenant can filter properties by location, property type, and price; results match the selected filters. | To Do |
| US-06 | As a tenant, I want to view property details and images so that I can evaluate a property. | EP-03 | High | 3 | A property detail page displays its description, location, rent, images, and availability. | To Do |
| US-07 | As a tenant, I want to submit a rental application so that I can request a property. | EP-04 | High | 5 | A logged-in tenant can submit a complete application for an available property; incomplete submissions are rejected. | To Do |
| US-08 | As an owner, I want to approve or reject rental applications so that I can select tenants. | EP-04 | High | 5 | The owner can view applications for their own listings and approve or reject them; the status is updated. | To Do |
| US-09 | As an owner, I want to create rental agreements so that rental conditions are documented. | EP-04 | Medium | 5 | The owner can record rent amount, rental period, start date, and tenant details in an agreement. | To Do |
| US-10 | As a tenant, I want to view my rent payment history so that I can track previous payments. | EP-05 | Medium | 3 | A tenant can view payment records associated with their rental; another tenant's records are not visible. | To Do |
| US-11 | As a tenant, I want to submit and track a maintenance request with a description so that I can report a property problem. | EP-05 | Medium | 3 | A logged-in tenant can submit a request with a description linked to an associated property; the request starts with Open status; the owner can update it to In Progress and Resolved; the tenant can view its status; another tenant cannot view the request. | To Do |
| US-12 | As an administrator, I want to manage users and property listings so that the platform remains organized. | EP-01 | Medium | 5 | An administrator can view and manage user accounts and listings; ordinary users cannot access administrator functions. | To Do |

## Epics

| Epic | Name | Linked Stories |
|---|---|---|
| EP-01 | User Management | US-01, US-02, US-12 |
| EP-02 | Property Management | US-03, US-04 |
| EP-03 | Property Search | US-05, US-06 |
| EP-04 | Rental Management | US-07, US-08, US-09 |
| EP-05 | Payment and Maintenance | US-10, US-11 |

## Change note

US-05 includes property type because D-ACT-01 shows location, type, and price as the search criteria. US-11 follows D-ACT-02 and D-CL-01: a description is required, the request is associated with a property, and its status follows Open, In Progress, and Resolved. The questionnaire preference for an optional initial description remains recorded as feedback, but the current diagrams show a required description.
