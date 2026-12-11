# Pema's Assigned Task Specifications

**Project:** Rental Property Management System (RPMS)  
**Document ID:** DOC-03-PTS  
**Version:** V-1.0  
**Prepared by:** Pema  
**Status:** Task-level specification for team review

## 1. Purpose

This document expands the four tasks assigned to Pema in the RPMS sprint task breakdown. It describes the expected behaviour, validation rules, access restrictions, and completion criteria so the team can design and verify these features consistently.

These are task specifications for the academic project. They do not claim that the features have already been implemented or tested.

## 2. Task ownership

| Task ID | Linked Story | Assigned task | Sprint | Owner |
|---|---|---|---|---|
| T-01 | US-01 | Design registration form and required fields | SP-1 | Pema |
| T-04 | US-04 | Define listing update and removal rules | SP-1 | Pema |
| T-08 | US-08 | Define owner application decision process | SP-2 | Pema |
| T-12 | US-12 | Define administrator user and listing controls | SP-2 | Pema |

## 3. T-01 — Registration form and required fields

**Linked requirement:** FR-01  
**User story:** US-01 — As a user, I want to register an account so that I can access the system.

### 3.1 Form fields

| Field | Required | Validation / behaviour |
|---|---|---|
| Full name | Yes | Must not be empty; trim leading and trailing spaces. |
| Email address | Yes | Must use a valid email format and must be unique. |
| Password | Yes | Must not be empty and must meet the system's password-strength policy. |
| Confirm password | Yes | Must match the password field. |
| Account role | Yes | User must select an allowed role, such as tenant or property owner. Administrative access must not be self-selected during public registration. |
| Contact number | No, unless required by the project team | If provided, validate the accepted phone-number format. |

### 3.2 Registration behaviour

1. The user opens the registration page.
2. The user enters the required details and selects an allowed account role.
3. The system validates all required fields.
4. The system checks whether the email address is already registered.
5. If the information is valid, the system creates the account and provides a clear success message.
6. If validation fails, the system explains which field needs correction and does not create an incomplete account.

### 3.3 Acceptance criteria

- A user can submit the registration form with valid required information.
- Missing required fields are identified.
- Invalid email addresses are rejected.
- An email address already registered cannot be used to create another account.
- Password and confirmation values must match.
- Passwords must not be stored or displayed as plain text.
- Public registration cannot grant administrator privileges.

## 4. T-04 — Listing update and removal rules

**Linked requirement:** FR-04  
**User story:** US-04 — As an owner, I want to edit or remove listings so that property information stays updated.

### 4.1 Listing update rules

- An authenticated property owner may update a listing that they own.
- The system should allow the owner to edit relevant listing information, including title, description, location, monthly rent, property details, images, and availability.
- Required fields must be validated before changes are saved.
- The system should show a confirmation or success message after a successful update.
- If saving fails, the system should explain the problem and avoid showing an unsuccessful change as saved.

### 4.2 Listing removal rules

- An owner may request removal of their own listing.
- The system should ask for confirmation before removal.
- An owner must not be able to remove another owner's listing.
- A removed listing should no longer appear in normal public property-search results.
- The project team should decide whether removal is permanent deletion or a retained inactive/archived record. Until that decision is made, the safer proposed behaviour is to mark the listing inactive rather than permanently erase its history.

### 4.3 Acceptance criteria

- The owner can update a listing they own.
- The owner can remove or deactivate a listing they own after confirmation.
- Another owner cannot update or remove that listing.
- Required listing fields are validated.
- Inactive or removed listings are excluded from public search results.
- The system provides clear feedback when an update or removal succeeds or fails.

## 5. T-08 — Owner application decision process

**Linked requirement:** FR-08  
**User story:** US-08 — As an owner, I want to approve or reject rental applications so that I can select tenants.

### 5.1 Application review information

The owner should be able to view applications submitted for properties they own. The review view should show the information needed to identify and assess an application, such as:

- Applicant name and available contact details.
- Related property/listing.
- Application submission date.
- Application information submitted by the tenant.
- Current application status.

Only information collected by the application form and permitted for the owner's role should be displayed.

### 5.2 Decision workflow

1. A tenant submits an application for an available property.
2. The system records the application and assigns an initial status of **Pending**.
3. The owner opens the applications for their own listing.
4. The owner reviews the application details.
5. The owner selects **Approve** or **Reject**.
6. The system records the decision, updates the application status, and makes the updated status available to the relevant tenant.
7. The system prevents an unrelated owner from making a decision on the application.

### 5.3 Status rules

| Status | Meaning |
|---|---|
| Pending | Submitted and waiting for an owner decision. |
| Approved | The owner has approved the application. |
| Rejected | The owner has rejected the application. |

The team should define whether an owner may reverse a decision and whether approval automatically makes the property unavailable. These behaviours are not assumed in this initial specification.

### 5.4 Acceptance criteria

- An owner can view applications for their own listings.
- An owner can approve or reject an eligible pending application.
- The system updates and stores the application status.
- The relevant tenant can see the updated status.
- An owner cannot view or decide applications for another owner's listings.
- The system gives feedback after a decision is recorded.

## 6. T-12 — Administrator user and listing controls

**Linked requirement:** FR-12  
**User story:** US-12 — As an administrator, I want to manage users and property listings so that the platform remains organized.

### 6.1 User management

An authorized administrator should be able to:

- View registered user accounts.
- Find accounts using available search or filtering options.
- View basic account information needed for administration.
- Apply permitted account-management actions, such as disabling or reactivating an account, if those actions are included in the final project scope.
- Prevent ordinary tenants and property owners from accessing administrator controls.

### 6.2 Listing management

An authorized administrator should be able to:

- View property listings across the platform.
- Identify the owner associated with each listing.
- Review listing information.
- Hide, deactivate, or restore listings when permitted by the project rules.
- Avoid changing ownership or deleting records without an authorized process.

### 6.3 Access and audit rules

- Administrator functions must require an authenticated account with the administrator role.
- Tenants and property owners must not access administrator pages or actions.
- The system should validate authorization on the server side, not only by hiding buttons in the interface.
- Important administrative actions should record the acting administrator, action, affected record, and date/time where audit logging is supported.

### 6.4 Acceptance criteria

- An administrator can view user accounts and property listings.
- Only authorized administrators can perform administrative actions.
- Ordinary users cannot access administrator functions by changing a URL or sending a direct request.
- Permitted account and listing changes are reflected in the system.
- The system provides feedback when an administrative action succeeds or fails.

## 7. Cross-task quality and security considerations

- Validate user input before saving it.
- Enforce role and ownership permissions for every protected action.
- Do not expose passwords or unnecessary personal information.
- Provide clear validation and error messages.
- Keep records consistent when an account, listing, or application status changes.
- Use accessible labels and understandable form instructions.

## 8. Open decisions for team confirmation

The following details should be agreed by the team before implementation:

1. The final password-strength policy and whether email verification is required.
2. Whether contact number is mandatory during registration.
3. Whether listing removal means permanent deletion or deactivation.
4. Whether owners can reverse an application decision.
5. Whether approving an application automatically changes listing availability.
6. The exact administrator actions allowed for user accounts and listings.

## 9. Traceability

| Pema task | User story | Functional requirement |
|---|---|---|
| T-01 | US-01 | FR-01 |
| T-04 | US-04 | FR-04 |
| T-08 | US-08 | FR-08 |
| T-12 | US-12 | FR-12 |

---

**Prepared by:** Pema  
**Document status:** Initial task-level specification; open decisions require team confirmation.
