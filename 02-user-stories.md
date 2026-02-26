# User Stories – Google Workspace Integration Portal
**Phase 1 Backlog | Post-Discovery Draft**  
**Product Owner:** Alex R. | **Source:** Discovery Meeting Week 3

---

## Story 1 — Google OAuth Authentication

**Title:** Authenticate portal users via Google Workspace SSO

**Business Objective:**  
Users should not manage separate credentials. Authentication must be tied to the company's existing Google Workspace identity.

**User Story:**  
As an **authenticated company employee**, I want to sign into the reporting portal using my Google Workspace account so that I do not need to create or manage a separate username and password.

**Technical Context:**  
Implement Google OAuth 2.0 flow in the .NET application using Google's Identity API. On successful login, the system maps the authenticated user's email to an internal role (Manager or Director) stored in the application database.

**Acceptance Criteria:**

```
Given I navigate to the portal login page
When I click "Sign in with Google"
Then I am redirected to Google's OAuth consent screen

Given I successfully authenticate with my Google account
When my email exists in the user role table
Then I am redirected to the dashboard appropriate to my role

Given I successfully authenticate with my Google account
When my email does not exist in the user role table
Then I am shown an "Access not provisioned" message with an IT contact link

Given I am already authenticated
When I navigate to the login page
Then I am automatically redirected to my dashboard without re-prompting
```

**Edge Cases:**
- User authenticates with a personal Gmail account (not org domain) → reject with clear message
- User account is suspended in Google Workspace → OAuth will fail; surface generic "unable to authenticate" message
- Role record exists but role value is null or unrecognized → default to read-only, log warning

**Non-Functional Requirements:**
- Token refresh must happen silently without user re-authentication within session
- Session timeout after 60 minutes of inactivity
- All auth events logged with timestamp, user email, and outcome

**Dependencies:**
- User role table must be created and seeded before this story can be fully tested
- IT must create and authorize the OAuth client credentials in Google Cloud Console

**Definition of Done:**
- [ ] OAuth flow works end-to-end in staging environment
- [ ] Role-based redirect confirmed for Manager and Director roles
- [ ] Unknown email scenario handled gracefully
- [ ] Auth events appear in application log
- [ ] Code reviewed and merged

---

## Story 2 — Service Account Access to Shared Drive

**Title:** Ingest Google Sheets data via service account without per-user OAuth

**Business Objective:**  
The system must read manager sheets automatically without requiring each manager to individually authorize the application.

**User Story:**  
As a **system process**, I want to read data from all manager Google Sheets in the Shared Drive using a service account so that data ingestion requires no ongoing manual authorization from individual managers.

**Technical Context:**  
Create a Google Cloud service account with domain-wide delegation or explicit Shared Drive read access. Use Google Sheets API and Drive API from the .NET backend. The service account must be granted access to the target Shared Drive by a Workspace admin.

**Acceptance Criteria:**

```
Given the service account has been granted read access to the Shared Drive
When the ingestion job runs
Then it retrieves a list of all .xlsx and Google Sheets files in the target folder

Given a target sheet is identified
When the ingestion job reads the file
Then it returns the cell data as a structured payload without requiring user interaction

Given the service account credentials are valid
When any API call is made
Then the call succeeds and returns data within 5 seconds for sheets under 1,000 rows

Given the service account credentials are expired or revoked
When the ingestion job runs
Then it logs a credential failure alert and does not attempt partial ingestion
```

**Edge Cases:**
- Sheet is open and being edited by a manager at time of ingestion → API read should still succeed (Sheets API supports concurrent reads)
- Sheet has been moved out of the Shared Drive → skip and log as "file not found"
- Sheet file is corrupted or returns an unreadable format → skip, log error, continue processing remaining files

**Non-Functional Requirements:**
- Service account key stored in Google Cloud Secret Manager, not hardcoded or in config files
- Ingestion must complete full folder scan within 10 minutes for up to 50 sheets
- All API calls must use exponential backoff with max 3 retries on transient failures

**Dependencies:**
- Google Workspace admin must provision Shared Drive access for the service account (IT action item)
- GCP project must be created with Sheets API and Drive API enabled

**Definition of Done:**
- [ ] Service account reads all sheets in test Shared Drive successfully
- [ ] Credential storage uses Secret Manager
- [ ] Error handling tested for missing files and revoked access
- [ ] Performance tested against 50-sheet simulation
- [ ] Code reviewed and merged

---

## Story 3 — Resilient Sheet Parser

**Title:** Parse manager sheets with tolerance for column variation

**Business Objective:**  
Manager sheets follow a standard template but have accumulated variation over time. The parser must extract the correct data fields without breaking when non-standard columns are present.

**User Story:**  
As a **system process**, I want to parse data from manager sheets using column header matching rather than fixed column positions so that minor formatting differences do not cause ingestion failures.

**Technical Context:**  
Implement a header-resolution layer that maps known canonical field names (e.g., "Employee Name", "Week Ending", "Hours Logged") to their actual column positions in each sheet. Use fuzzy or normalized matching (lowercase, trim, strip special characters) to handle minor naming drift. Unknown columns are ignored. Missing required columns trigger a validation warning.

**Acceptance Criteria:**

```
Given a sheet where required headers are in non-standard column positions
When the parser processes the sheet
Then it correctly maps values to canonical fields regardless of column order

Given a sheet where a required header is present with minor variation (e.g., "emp name" vs "Employee Name")
When the parser processes the sheet
Then it resolves the match using normalized comparison and extracts the value correctly

Given a sheet that contains extra columns not in the canonical template
When the parser processes the sheet
Then extra columns are ignored and processing completes without error

Given a sheet where a required header is missing entirely
When the parser processes the sheet
Then the sheet is flagged with a validation warning and the incomplete record is stored with a null for the missing field
```

**Edge Cases:**
- Two columns in the same sheet resolve to the same canonical field → use the first match, log a warning
- Sheet has no headers (row 1 is data) → flag as unparseable, skip, log error
- Sheet is empty → skip silently, log as empty
- Header row is not row 1 (blank rows above headers) → attempt detection of first non-empty row

**Non-Functional Requirements:**
- Parser must process a 500-row sheet in under 2 seconds
- Validation warnings must be queryable by admin users
- Parser logic must be unit-tested with a minimum of 10 distinct sheet structure variants

**Dependencies:**
- Canonical field list must be approved by client before parser development begins (client sign-off required)
- Story 2 (service account ingestion) must be complete

**Definition of Done:**
- [ ] Parser handles all acceptance criteria scenarios with passing tests
- [ ] 10+ unit test cases covering column variation scenarios
- [ ] Validation warnings stored in database and visible to admin
- [ ] Client has approved canonical field list
- [ ] Code reviewed and merged

---

## Story 4 — Director Dashboard: Aggregated View

**Title:** Display aggregated manager data in director dashboard

**Business Objective:**  
Directors need a single place to view consolidated data from all managers without manually compiling spreadsheets.

**User Story:**  
As a **Director**, I want to view an aggregated summary of all manager data in the portal so that I can review team performance without requesting or compiling individual spreadsheets.

**Technical Context:**  
Build a read-only dashboard view in the .NET web application. Data is sourced from the aggregated ingestion table populated by the ingestion pipeline. Display last-refreshed timestamp. Filter by date range and by individual manager.

**Acceptance Criteria:**

```
Given I am authenticated as a Director
When I navigate to the dashboard
Then I see aggregated data rows for all managers with their most recently ingested values

Given the data was last refreshed more than 24 hours ago
When I view the dashboard
Then a prominent warning banner displays "Data as of [date/time] – may not reflect latest submissions"

Given I apply a manager filter
When I select one or more managers from the filter control
Then the dashboard updates to show only rows belonging to the selected managers

Given I apply a date range filter
When I select a start and end date
Then only records within that date range are displayed

Given no data has been ingested yet
When I navigate to the dashboard
Then I see an empty state message rather than a blank or broken table
```

**Edge Cases:**
- Manager has no data for the selected date range → show row with manager name and "No data" indicator
- Filter selections result in zero rows → show empty state with "No records match your filters"
- Data refresh is in progress when director loads page → show last-known data, display "Refresh in progress" indicator

**Non-Functional Requirements:**
- Dashboard must load within 3 seconds for up to 30 managers and 90 days of data
- No PII beyond name and manager identifier in Phase 1
- Dashboard is read-only — no editing capability for directors

**Dependencies:**
- Story 2 (service account ingestion) and Story 3 (parser) must be complete and producing data
- Story 1 (authentication) must be complete for role-based access
- UX wireframe approval from client before front-end build begins

**Definition of Done:**
- [ ] Dashboard renders correctly for Director role with real ingested data
- [ ] Filters work for manager and date range
- [ ] Last-refreshed timestamp displayed
- [ ] Empty state and stale data warning implemented
- [ ] Load time tested with simulated data for 30 managers
- [ ] Code reviewed and merged

---

## Story 5 — Manager Self-View

**Title:** Manager can view their own submitted data in the portal

**Business Objective:**  
Managers should be able to confirm their data was ingested correctly without contacting IT or their director.

**User Story:**  
As a **Manager**, I want to view the data the portal has ingested from my sheet so that I can verify my submissions were captured accurately.

**Technical Context:**  
Build a manager-scoped view that queries only records linked to the authenticated manager's email. Reuses the aggregated data table with a row-level filter applied at query time. Director-level aggregate view is not accessible to Manager role.

**Acceptance Criteria:**

```
Given I am authenticated as a Manager
When I navigate to my dashboard
Then I see only data rows sourced from my own sheet

Given I am authenticated as a Manager
When I attempt to navigate to the Director dashboard URL directly
Then I am redirected to my own dashboard with an "Access denied" message

Given my sheet was ingested successfully
When I view my data
Then I see the same values that exist in my source sheet for the matching date range

Given my sheet has never been ingested
When I navigate to my dashboard
Then I see an empty state with guidance to contact IT if I believe data should be present
```

**Edge Cases:**
- Manager's email in the portal does not match the email associated with their sheet file → no data shown, empty state with IT contact prompt
- Manager views data immediately after sheet update but before next ingestion run → data shown reflects prior ingestion; last-refreshed timestamp makes this clear

**Non-Functional Requirements:**
- Row-level access control enforced at the API/query layer, not just UI layer
- Access control must be covered by integration tests

**Dependencies:**
- Story 1 (authentication) must be complete
- Manager-to-sheet mapping table must be populated (either by admin UI or manual seeding for Phase 1)

**Definition of Done:**
- [ ] Manager sees only their own data
- [ ] Director URL blocked for Manager role at API level
- [ ] Empty state displayed when no data linked
- [ ] Row-level access control covered by integration test
- [ ] Code reviewed and merged
