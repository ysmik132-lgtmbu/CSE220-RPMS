# RPMS Questionnaire — Response Analysis

**Document ID:** DOC-07-RG-AN  
**Version:** V-1.1  
**Source:** RPMS User Questionnaire (Responses).xlsx  
**Review date:** 11 December 2026  
**Status:** Initial analysis of supplied response export

## 1. Response scope

The supplied export contains **4 response rows**. Three respondents selected a target stakeholder role: one person looking for a rental, one current tenant, and one property owner/landlord. One additional respondent selected “just checking what this is” and “Never” for rental activity. That response is retained in the source data but excluded from the primary stakeholder preference counts below.

Unless otherwise stated, counts in this document use **n = 3 target stakeholder responses**. This is a very small convenience sample and should be treated as preliminary input, not representative research or proof of market demand.

The optional free-text questions B8, C7, D7, and F4 contain no written responses in the supplied export. No qualitative themes or quotations are reported.

## 2. Findings by feature

### T-05 — Property Search and Filters (FR-05 / US-05)

| Questionnaire item | Target stakeholder responses |
|---|---|
| Desired filters (B1) | Maximum rent: 2; Location: 1 |
| Search by location only (B2) | “Only the cheapest properties in that location”: 3 |
| Rent input (B3) | Typing minimum and maximum amounts: 2; slider: 1 |
| Minimum higher than maximum (B4) | Automatically swap values: 2; show warning: 1 |
| No matching properties (B5) | Suggestions of nearby/similar properties: 2; no-results message: 1 |
| Invalid rent input (B6) | Refuse invalid characters: 2; show explanatory message: 1 |
| Exact filter matching (B7) | All 3 rated importance 4/5 |

**Interpretation:** Respondents showed interest in rent and location filtering, typed rent limits, helpful alternatives when no result is found, and accurate matching. The preference for automatically swapping rent limits was selected by two respondents, while one preferred a warning. The location-only answer is potentially ambiguous: the form offers “only the cheapest properties,” but the functional requirement FR-05 states search by location and price range. The team should clarify whether location-only search should show all listings or sort/filter to the cheapest listings before changing the requirement.

### T-06 — Property Details Page (FR-06 / US-06)

| Questionnaire item | Target stakeholder responses |
|---|---|
| Essential property-page information (C1) | Description: 1; location/address: 1; photos: 1 |
| Expected number of photos (C2) | 1–2: 1; 3–5: 1; 6 or more: 1 |
| Availability freshness (C3) | Ratings: 3/5: 1; 4/5: 1; 5/5: 1 |
| Removed property link (C4) | Similar available properties: 2; both unavailable message and similar properties: 1 |
| Failed photo (C5) | Show error message: 2; placeholder and keep details visible: 1 |
| Missing optional details (C6) | Show “Not provided”: 2; hide missing fields: 1 |

**Interpretation:** The responses support clear property details and useful handling of removed listings. Preferences are split on photo failure and missing optional details. The team should decide whether the page should show a placeholder, an error message, or both, and whether missing optional fields should be labelled or hidden.

### T-10 — Rent Payment History (FR-10 / US-10)

| Questionnaire item | Target stakeholder responses |
|---|---|
| Current payment tracking (D1) | Messages with owner: 2; do not keep track: 1 |
| Useful payment detail (D2) | Amount paid: 2; month/period covered: 1 |
| Preferred order (D3) | Oldest first: 2; grouped by month/year: 1 |
| Privacy of own records (D4) | All 3 rated importance 4/5 |
| Unauthenticated access (D5) | Redirect to login: 2; access denied: 1 |
| Missing record (D6) | Return to history list: 2; record-not-found message: 1 |

**Interpretation:** Respondents value private access to their own records and a login requirement. Amount and covered period are useful display details. The report's scope is to record and display rent payments; it does not include processing bank transfers or collecting bank credentials.

### T-11 — Maintenance Requests (FR-11 / US-11)

| Questionnaire item | Target stakeholder responses |
|---|---|
| Current reporting method (E1) | Text or chat message: 3 |
| Request categories (E2) | Electrical: 2; furniture/fittings: 1 |
| Request information (E3) | Description: 1; location within property: 1; photos and urgency: 1 |
| After submission (E4) | Show status: 2; confirmation message: 1 |
| Blank description (E5) | All 3 selected allow submission and ask for details later |
| Very long description (E6) | Show a message on submission: 2; character limit: 1 |
| Expected response time (E7) | Within a week: 2; within 2–3 days: 1 |
| View past requests (E8) | All 3 selected “Yes, only recent ones” |

**Interpretation:** Respondents want to track request status and review recent requests. All three selected allowing a request without a description and asking for details later. This conflicted with the earlier FR-11 wording. For the current simulated requirements draft, the team decision is to make the initial description optional while requiring authentication, a valid rental/property association, and an issue category. The tenant can add or update the description later. This is recorded as decision RG-01 in requirements/V-1.0/requirements-gathering.md and reflected in FR-11, US-11, and TC-T-11-05. The decision remains subject to team/instructor review.

## 3. General security and usability findings

| Item | Target stakeholder responses |
|---|---|
| Login importance for requests/payment records (F1) | All 3 rated 4/5 |
| Fast page loading (F2) | Average 3.0/5 |
| Simple, clear navigation (F2) | Average 4.0/5 |
| Works well on mobile (F2) | Average 2.3/5 |
| Clear error messages (F2) | Average 3.3/5 |
| Would use RPMS (F3) | Yes: 2; Maybe: 1 |

These scores are descriptive only. The small sample does not support broad conclusions about all tenants or property owners.

## 4. Decisions for team review

| ID | Issue to review | Current report / test position | Suggested next action |
|---|---|---|---|
| Q-01 | Location-only search result behaviour | FR-05 names location and price range; B2 responses all selected “cheapest properties” | Clarify the intended behaviour and update acceptance criteria only after team approval. |
| Q-02 | Invalid minimum/maximum rent | Current test expects validation warning; 2 of 3 prefer automatic swapping | Agree one consistent rule, then update feature design and tests. |
| Q-03 | Failed property image | Feature design proposes placeholder; 2 of 3 prefer an error message | Consider displaying a placeholder with a short error notice; confirm with team. |
| Q-04 | Missing optional property details | Responses split 2 “Not provided” vs 1 hide | Agree the display rule. |
| Q-05 | Payment history ordering | 2 prefer oldest first; 1 grouped by month/year | Confirm whether ordering is in scope and add an acceptance criterion if approved. |
| Q-06 | Blank maintenance description | All 3 target respondents prefer adding details later. | Resolved for the current simulated requirements draft: description optional initially; valid tenant, rental/property association, and issue category remain required. Applied to FR-11, US-11, and TC-T-11-05; see RG-01. |
| Q-07 | Recent maintenance requests | All 3 prefer seeing only recent requests | Define “recent” if this becomes a requirement. |

## 5. Traceability to the test package

- T-05 findings inform search input, range validation, result handling, and filter accuracy.
- T-06 findings inform property information, availability, image fallback, and missing-field handling.
- T-10 findings inform payment-history display, ordering, authentication, and privacy.
- T-11 findings inform request categories, status tracking, history visibility, and description validation.

The 32 test cases remain design artifacts. A separate paper-based simulated walkthrough records 31 Pass (Simulated) and 1 Fail (Simulated), with TC-T-05-05 as the assumed failure. These are not observed application results. TC-T-11-05 positively checks submission without an initial description, while TC-T-11-03 negatively checks omission of the required issue category. No working RPMS build or test environment was supplied, so no actual software execution or real Pass/Fail result is claimed.

## 6. Limitations

- Four response rows were supplied; only three represent the target tenant/rental-seeker/owner roles.
- The sample is small and not representative.
- No respondent-level personal data is reproduced here.
- The optional free-text questions were blank.
- Responses express preferences; they do not automatically amend approved requirements.
- The RPMS project is a software-engineering simulation. These findings support the design exercise and do not prove that the proposed application has been implemented or tested.
