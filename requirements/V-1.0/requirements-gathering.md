# RPMS Requirements Gathering

**Document ID:** DOC-02-RG  
**Version:** V-1.0  
**Status:** Simulated requirements-gathering record using the supplied questionnaire response export  
**Project:** Rental Property Management System (RPMS)

## 1. Purpose

This document records how user needs were gathered and translated into requirements for the RPMS coursework project. It is written as part of a software-engineering simulation. The questionnaire link was published and a response export was supplied for analysis. The project team did not claim additional interviews or workshops.

## 2. Requirements-gathering method

**Method:** Structured online questionnaire.

**Questionnaire title:** RPMS User Questionnaire.

**Respondent-facing link:**  
https://docs.google.com/forms/d/e/1FAIpQLSfJZDUJ7qVbr4NTtevYLLhZpm790eX1nLUgL-ePyeHbVmxeNw/viewform?usp=header

**Topics covered:**
- Stakeholder role and rental experience.
- Property search and filters.
- Property detail page information.
- Rent payment history.
- Maintenance requests.
- Security, usability, and general feedback.

The questionnaire included multiple-choice questions, select-all-that-apply questions, rating scales, and optional open-response questions.

## 3. Response summary

The supplied response export contained **4 response rows**:
- 1 person looking for a rental.
- 1 current tenant.
- 1 property owner or landlord.
- 1 general response that did not identify as a target rental stakeholder.

The three target stakeholder responses form the primary preference sample (**n = 3**). The general response is retained in the source export but is not included in target stakeholder preference counts.

The optional open-response questions did not contain written comments in the supplied export. Therefore, this document does not invent quotations or qualitative themes.

## 4. Main findings and requirement implications

| Feature area | Finding from target responses | Requirement implication |
|---|---|---|
| Property search | Respondents selected location/rent-related filters, typed rent limits were preferred by two, and all three rated exact filter matching 4/5. | Retain location, property type, and price-range search in FR-05, matching D-ACT-01. Add clear validation and accurate matching to the test design. |
| Search behaviour | Two preferred automatically swapping minimum and maximum rent values; two preferred nearby/similar suggestions when there were no matches. | Record these as preferences for team review. They do not change FR-05 until approved. |
| Property details | Respondents valued property information, and preferences differed on photo failure and missing optional fields. | Keep description, location, rent, photos, and availability in FR-06. Document a clear fallback for missing images and details. |
| Payment history | All three rated privacy of their own payment records 4/5. Two preferred login redirection for unauthenticated access. | Keep tenant-specific access control in FR-10 and its acceptance criteria. |
| Maintenance | All three preferred allowing a request to be submitted without an initial description and adding details later. All three wanted to view recent requests and track status. | The questionnaire preference is recorded, while FR-11 and US-11 follow D-ACT-02: a description is required before submission and the request status is tracked. |
| General usability | Clear navigation received an average rating of 4/5; clear error messages received an average of 3.3/5. | Keep the interface simple and provide understandable validation and error messages. |

## 5. Requirements decisions recorded for this version

### Diagram alignment — Maintenance request description and status

**Stakeholder finding:** All three target stakeholder responses to questionnaire item E5 preferred allowing a request to be submitted without an initial description and asking for details later.

**Current diagram behaviour:** D-ACT-02 shows the tenant entering an issue description and returning to the form when no description is provided. The request is then saved with Open status. The owner reviews it, changes the status to In Progress, performs the maintenance work, and changes the status to Resolved. The class diagram associates MaintenanceRequest with Property and does not show an issue-category attribute.

**Written requirement alignment:** FR-11 and US-11 therefore require a description at submission, associate the request with a property, and use the statuses shown in D-ACT-02. The stakeholder preference remains recorded as feedback, but it is not the behaviour represented by the current diagrams.

**Status:** The written requirement and test design are aligned to the existing diagrams. No diagram changes are made.

### Other findings retained for review

- The location-only search response needs clarification before changing FR-05.
- Search rent-range handling should use one agreed rule; the current tests retain validation rather than silently swapping values.
- Image failure and missing optional property information have split preferences; the proposed design should keep the page usable and communicate missing information clearly.
- Payment-history ordering is not added to FR-10 because the project requirement does not currently specify a mandatory sort order.
- “Recent maintenance requests” needs a defined time period before it can become a measurable acceptance criterion.

## 6. Traceability

| Finding / decision | Requirement | User story | Test coverage |
|---|---|---|---|
| Search by location, property type, and price range | FR-05 | US-05 | TC-T-05-01 to TC-T-05-08 |
| Display property information and images | FR-06 | US-06 | TC-T-06-01 to TC-T-06-08 |
| Protect tenant payment history | FR-10 | US-10 | TC-T-10-01 to TC-T-10-08 |
| Submit maintenance request with description and property association | FR-11 | US-11 | TC-T-11-01 to TC-T-11-08 |

## 7. Limitations

- The primary sample is only three target stakeholder responses.
- The sample is a convenience sample and is not statistically representative.
- No additional interviews, focus groups, or usability tests are claimed.
- The questionnaire captures preferences, not proof that a feature works.
- The requirements are proposed design artifacts for a simulated project and remain subject to team/instructor review.
