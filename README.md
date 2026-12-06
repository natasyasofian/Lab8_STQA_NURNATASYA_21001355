# Test Case Repository

Total prepared test cases: **62**. Core required coverage is Labs 1, 2, 4, 5 and 6; supplementary cases are marked separately.

All cases are initially **Not Run**. Update Status, Actual Result and Defect ID only after executing against the lecturer's actual PyTodo Pro build. The test cases are a structured reconstruction from the Lab 8 brief and the lab topics; compare endpoint names and validation limits with your actual source code before execution.

## TC-L1-001 — Valid user registration

- Source: Lab 1 - Functional testing
- Risk: R5 (High)
- Preconditions: Registration page is available
- Steps: Submit valid name, email and password
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Account is created and confirmation/success response is shown
- Status: Not Run

## TC-L1-002 — Registration with existing email

- Source: Lab 1 - Functional testing
- Risk: R5 (High)
- Preconditions: An account already uses the email
- Steps: Register again with the same email
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Duplicate account is rejected with a clear validation message
- Status: Not Run

## TC-L1-003 — Login with valid credentials

- Source: Lab 1 - Functional testing
- Risk: R5 (High)
- Preconditions: A registered active account exists
- Steps: Enter correct email and password
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: User is authenticated and redirected to the task dashboard
- Status: Not Run

## TC-L1-004 — Login with incorrect password

- Source: Lab 1 - Functional testing
- Risk: R5 (High)
- Preconditions: A registered account exists
- Steps: Enter correct email and wrong password
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Login is rejected without revealing sensitive account details
- Status: Not Run

## TC-L1-005 — Logout ends the session

- Source: Lab 1 - Functional testing
- Risk: R5 (High)
- Preconditions: User is logged in
- Steps: Select logout, then revisit a protected page
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Session is cleared and protected page requires login
- Status: Not Run

## TC-L1-006 — Create a task with valid details

- Source: Lab 1 - Functional testing
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Enter valid title and description; save task
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Task is saved and appears in the user's task list
- Status: Not Run

## TC-L1-007 — View task list

- Source: Lab 1 - Functional testing
- Risk: R1 (High)
- Preconditions: User owns at least two tasks
- Steps: Open task dashboard
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Only the signed-in user's tasks are displayed
- Status: Not Run

## TC-L1-008 — Update own task

- Source: Lab 1 - Functional testing
- Risk: R1 (High)
- Preconditions: User owns an existing task
- Steps: Change title or description and save
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Updated values persist and are shown
- Status: Not Run

## TC-L1-009 — Delete own task

- Source: Lab 1 - Functional testing
- Risk: R1 (High)
- Preconditions: User owns an existing task
- Steps: Delete the task and confirm
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Task is removed from the user's list
- Status: Not Run

## TC-L1-010 — Search existing task

- Source: Lab 1 - Functional testing
- Risk: R2 (High)
- Preconditions: User has a task with a known title
- Steps: Search using a matching keyword
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Matching task is displayed
- Status: Not Run

## TC-L1-011 — Search with no match

- Source: Lab 1 - Functional testing
- Risk: R2 (High)
- Preconditions: User is logged in
- Steps: Search using an unused keyword
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: No matching result is shown without an application error
- Status: Not Run

## TC-L1-012 — Dashboard loads after login

- Source: Lab 1 - Functional testing
- Risk: R5 (Medium)
- Preconditions: User account exists
- Steps: Login and open dashboard
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Dashboard loads with correct task summary
- Status: Not Run

## TC-L2-001 — Empty task title is rejected

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit task with blank title
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Validation rejects the task and explains title is required
- Status: Not Run

## TC-L2-002 — Whitespace-only title is rejected

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit title containing spaces only
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Validation rejects whitespace-only title
- Status: Not Run

## TC-L2-003 — Minimum valid title length

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit title with one permitted character
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Task is accepted if minimum length is one
- Status: Not Run

## TC-L2-004 — Maximum permitted title length

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit title at documented maximum length
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Task is accepted without truncation or server error
- Status: Not Run

## TC-L2-005 — Title one character above maximum

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit title one character above documented maximum
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Validation rejects overlength title
- Status: Not Run

## TC-L2-006 — Very long description boundary

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (Medium)
- Preconditions: User is logged in
- Steps: Submit description at and above allowed limit
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: At-limit input is handled; over-limit input is rejected safely
- Status: Not Run

## TC-L2-007 — Invalid date format

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit malformed due date
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Date validation rejects malformed value
- Status: Not Run

## TC-L2-008 — Impossible calendar date

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (High)
- Preconditions: User is logged in
- Steps: Submit an impossible date
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Date validation rejects impossible date
- Status: Not Run

## TC-L2-009 — Past due date

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (Medium)
- Preconditions: User is logged in
- Steps: Submit a date in the past
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: System follows documented rule and gives clear result
- Status: Not Run

## TC-L2-010 — Special characters in title

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R2 (High)
- Preconditions: User is logged in
- Steps: Submit title containing punctuation and symbols
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Input is stored/displayed safely without breaking page
- Status: Not Run

## TC-L2-011 — Unicode title and description

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R3 (Medium)
- Preconditions: User is logged in
- Steps: Submit Malay characters and emoji
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Unicode data is saved and rendered correctly
- Status: Not Run

## TC-L2-012 — Missing required registration field

- Source: Lab 2 - Equivalence partitioning and boundary values
- Risk: R5 (High)
- Preconditions: Registration page available
- Steps: Submit registration with one required field omitted
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Registration is rejected with field-level feedback
- Status: Not Run

## TC-L4-001 — Helper accepts valid task title

- Source: Lab 4 - Automated unit testing
- Risk: R3 (High)
- Preconditions: Unit test environment configured
- Steps: Call title validation helper with valid title
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Helper returns expected valid result
- Status: Not Run

## TC-L4-002 — Helper rejects empty title

- Source: Lab 4 - Automated unit testing
- Risk: R3 (High)
- Preconditions: Unit test environment configured
- Steps: Call title validation helper with empty string
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Helper returns invalid result
- Status: Not Run

## TC-L4-003 — Helper rejects title over limit

- Source: Lab 4 - Automated unit testing
- Risk: R3 (High)
- Preconditions: Unit test environment configured
- Steps: Call title validation helper with over-limit title
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Helper returns invalid result
- Status: Not Run

## TC-L4-004 — Date helper accepts valid date

- Source: Lab 4 - Automated unit testing
- Risk: R3 (High)
- Preconditions: Unit test environment configured
- Steps: Call date helper with valid ISO date
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Helper returns valid date/result
- Status: Not Run

## TC-L4-005 — Date helper rejects malformed date

- Source: Lab 4 - Automated unit testing
- Risk: R3 (High)
- Preconditions: Unit test environment configured
- Steps: Call date helper with malformed date
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Helper raises/returns expected validation failure
- Status: Not Run

## TC-L4-006 — Search helper is case-insensitive

- Source: Lab 4 - Automated unit testing
- Risk: R2 (Medium)
- Preconditions: Unit test environment configured
- Steps: Search mixed-case keyword in known title
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Expected matching record is returned
- Status: Not Run

## TC-L4-007 — Search helper returns empty collection

- Source: Lab 4 - Automated unit testing
- Risk: R2 (Medium)
- Preconditions: Unit test environment configured
- Steps: Search a keyword absent from fixtures
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Empty result is returned
- Status: Not Run

## TC-L4-008 — Password helper rejects weak password

- Source: Lab 4 - Automated unit testing
- Risk: R5 (High)
- Preconditions: Unit test environment configured
- Steps: Pass weak password to validator
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Weak password is rejected
- Status: Not Run

## TC-L4-009 — Password helper accepts compliant password

- Source: Lab 4 - Automated unit testing
- Risk: R5 (Medium)
- Preconditions: Unit test environment configured
- Steps: Pass compliant password to validator
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Password meets configured policy
- Status: Not Run

## TC-L4-010 — Test helper handles None input

- Source: Lab 4 - Automated unit testing
- Risk: R3 (Medium)
- Preconditions: Unit test environment configured
- Steps: Call helper with None where invalid
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: No unhandled crash; expected validation outcome
- Status: Not Run

## TC-L5-001 — Registration writes user record

- Source: Lab 5 - Integration and code review
- Risk: R5 (High)
- Preconditions: Database test instance is clean
- Steps: Register a new test account and inspect test DB
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Exactly one matching user record is stored
- Status: Not Run

## TC-L5-002 — Task creation persists to database

- Source: Lab 5 - Integration and code review
- Risk: R1 (High)
- Preconditions: User is authenticated
- Steps: Create task then retrieve it from test DB/API
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Task is persisted with correct owner ID
- Status: Not Run

## TC-L5-003 — Task update persists changed fields

- Source: Lab 5 - Integration and code review
- Risk: R1 (High)
- Preconditions: User owns task
- Steps: Update task then retrieve record
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Changed fields persist and owner remains unchanged
- Status: Not Run

## TC-L5-004 — Task deletion removes record

- Source: Lab 5 - Integration and code review
- Risk: R1 (High)
- Preconditions: User owns task
- Steps: Delete task then query test DB/API
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Deleted task is no longer retrievable
- Status: Not Run

## TC-L5-005 — Search endpoint returns matching data

- Source: Lab 5 - Integration and code review
- Risk: R2 (High)
- Preconditions: Matching task exists
- Steps: Call search endpoint with keyword
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Only relevant matching records are returned
- Status: Not Run

## TC-L5-006 — Unauthenticated protected request denied

- Source: Lab 5 - Integration and code review
- Risk: R5 (High)
- Preconditions: No session/token present
- Steps: Request protected task endpoint
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Request is denied with 401/redirect as specified
- Status: Not Run

## TC-L5-007 — Malformed JSON request handled

- Source: Lab 5 - Integration and code review
- Risk: R3 (Medium)
- Preconditions: API available
- Steps: Send malformed JSON body
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: API returns controlled 400 response, not 500
- Status: Not Run

## TC-L5-008 — Database connection error handled

- Source: Lab 5 - Integration and code review
- Risk: R4 (High)
- Preconditions: Test environment can simulate DB unavailable
- Steps: Attempt operation during controlled DB outage
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Application returns controlled error and logs diagnostic
- Status: Not Run

## TC-L5-009 — Configuration secrets not exposed

- Source: Lab 5 - Integration and code review
- Risk: R5 (High)
- Preconditions: Test app running in test environment
- Steps: Inspect public error responses/config output
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: No secret key, password or connection secret is exposed
- Status: Not Run

## TC-L5-010 — Static review: parameterised SQL used

- Source: Lab 5 - Integration and code review
- Risk: R2 (High)
- Preconditions: Source code available
- Steps: Review query construction in search/data access
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: User input is bound as parameter, not concatenated SQL
- Status: Not Run

## TC-L6-001 — API creates task with valid payload

- Source: Lab 6 - REST API testing
- Risk: R1 (High)
- Preconditions: Valid bearer/session authentication
- Steps: POST valid task JSON to task endpoint
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 201/200 success and returned task belongs to caller
- Status: Not Run

## TC-L6-002 — API rejects missing task title

- Source: Lab 6 - REST API testing
- Risk: R3 (High)
- Preconditions: Authenticated API user
- Steps: POST payload without title
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 400 validation response; no task created
- Status: Not Run

## TC-L6-003 — API rejects invalid content type

- Source: Lab 6 - REST API testing
- Risk: R3 (Medium)
- Preconditions: API endpoint available
- Steps: POST JSON payload with unsupported content type
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 415 or documented validation response
- Status: Not Run

## TC-L6-004 — API rejects unauthenticated task listing

- Source: Lab 6 - REST API testing
- Risk: R5 (High)
- Preconditions: No authentication
- Steps: GET task list endpoint
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 401/redirect; no task data disclosed
- Status: Not Run

## TC-L6-005 — User A cannot read User B task

- Source: Lab 6 - REST API testing
- Risk: R1 (High)
- Preconditions: Users A and B exist; B owns task
- Steps: Authenticate as A and GET B's task
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 403/404; B's task data is not disclosed
- Status: Not Run

## TC-L6-006 — User A cannot update User B task

- Source: Lab 6 - REST API testing
- Risk: R1 (High)
- Preconditions: Users A and B exist; B owns task
- Steps: Authenticate as A and PUT/PATCH B's task
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 403/404; B's task remains unchanged
- Status: Not Run

## TC-L6-007 — User A cannot delete User B task

- Source: Lab 6 - REST API testing
- Risk: R1 (High)
- Preconditions: Users A and B exist; B owns task
- Steps: Authenticate as A and DELETE B's task
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 403/404; B's task remains present
- Status: Not Run

## TC-L6-008 — API rejects malformed JSON

- Source: Lab 6 - REST API testing
- Risk: R3 (Medium)
- Preconditions: API endpoint available
- Steps: POST malformed JSON string
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 400 response; application remains available
- Status: Not Run

## TC-L6-009 — API search resists SQL injection string

- Source: Lab 6 - REST API testing
- Risk: R2 (High)
- Preconditions: Search endpoint and test data available
- Steps: Search using ' OR '1'='1 pattern
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Input treated as data; no unauthorised rows returned
- Status: Not Run

## TC-L6-010 — API returns correct not-found response

- Source: Lab 6 - REST API testing
- Risk: R1 (Medium)
- Preconditions: Authenticated user exists
- Steps: Request non-existent task ID
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 404 response; no server traceback exposed
- Status: Not Run

## TC-L6-011 — API method not allowed response

- Source: Lab 6 - REST API testing
- Risk: R3 (Medium)
- Preconditions: Endpoint available
- Steps: Call endpoint using unsupported HTTP method
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: 405 response and supported methods may be indicated
- Status: Not Run

## TC-L6-012 — API response schema is consistent

- Source: Lab 6 - REST API testing
- Risk: R1 (Medium)
- Preconditions: Known task exists
- Steps: Request task and inspect response fields/types
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Required fields and data types match API contract
- Status: Not Run

## TC-ADD-001 — Concurrent task creation remains stable

- Source: Supplementary - Lab 7 / exploratory
- Risk: R4 (High)
- Preconditions: Test server and load tool available
- Steps: Run controlled concurrent task creation workload
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: No data corruption; error rate and latency remain within agreed limits
- Status: Not Run

## TC-ADD-002 — SQLite lock errors are monitored

- Source: Supplementary - Lab 7 / exploratory
- Risk: R4 (High)
- Preconditions: Application logging enabled
- Steps: Run concurrent write workload and inspect logs
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Lock errors are recorded and quantified; no silent data loss
- Status: Not Run

## TC-ADD-003 — Response time measured at p95

- Source: Supplementary - Lab 7 / exploratory
- Risk: R4 (High)
- Preconditions: JMeter plan and results available
- Steps: Run load test and calculate p95 response time
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: p95 is reported against agreed SLA
- Status: Not Run

## TC-ADD-004 — Session expires or is invalidated

- Source: Supplementary - Lab 7 / exploratory
- Risk: R5 (High)
- Preconditions: Authenticated session available
- Steps: Expire/invalidate session and call protected endpoint
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Protected endpoint denies expired session
- Status: Not Run

## TC-ADD-005 — Browser layout smoke check

- Source: Supplementary - Lab 7 / exploratory
- Risk: R6 (Low)
- Preconditions: Supported Chrome browser available
- Steps: Open login, dashboard and task form
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Core pages render without blocking layout defects
- Status: Not Run

## TC-ADD-006 — Repeated task search remains responsive

- Source: Supplementary - Lab 7 / exploratory
- Risk: R2 (Medium)
- Preconditions: Search dataset seeded
- Steps: Repeat representative searches and record timings
- Test data: Use dedicated test accounts and seeded records; never use real personal data.
- Expected: Search remains correct and within agreed response target
- Status: Not Run

