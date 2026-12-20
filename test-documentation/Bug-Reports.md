# Bug Reports – User Management API

## BUG-001: Missing Token Scenario Returns HTTP 200

**Bug ID:** BUG-001  
**Title:** Missing Token request returns HTTP 200 instead of HTTP 401  
**Module:** Authentication  
**Endpoint:** GET /auth/me  
**Environment:** PKSF-QA  
**Tool:** Postman Collection Runner  
**Severity:** TBD  
**Priority:** TBD  
**Status:** Under Investigation

### Preconditions

- User is not authenticated.
- No Authorization header should be sent.

### Steps to Reproduce

1. Open the `Get Current User - Missing Token` request.
2. Set Authorization to `No Auth`.
3. Ensure no active Authorization header is configured.
4. Execute the request individually.
5. Execute the same request through Collection Runner.
6. Compare the results.

### Expected Result

The API should return:

- HTTP 401 Unauthorized.
- An appropriate authentication error message.

### Actual Result

During Collection Runner execution:

- HTTP 200 OK was returned.
- Expected error message was not present.
- Three assertions failed.

### Initial Investigation

Possible causes:

- Collection-level Authorization inheritance.
- An active Authorization header.
- Request-level authentication configuration.
- Differences between individual request and Collection Runner execution.

### Evidence

Attach the Postman execution result after reproducing the issue.

### Current Assessment

This is an observed test failure, not yet a confirmed API defect.

Further investigation is required to determine whether the cause is Postman configuration or API behavior.

---

## Additional Testing Observations

### OBS-001: Missing Fields Accepted During User Creation

- **Endpoint:** POST /users/add
- **Observed Status:** HTTP 201
- **Observation:** The API accepted a request with missing fields.
- **Assessment:** Confirm validation requirements before classifying as a defect.

### OBS-002: Invalid Data Types Accepted During User Creation

- **Endpoint:** POST /users/add
- **Observed Status:** HTTP 201
- **Observation:** Invalid data types and an invalid email format were accepted.
- **Assessment:** Confirm API validation requirements before classifying as a defect.

### OBS-003: Mock API Write Operations

- **Observation:** Create, update and delete operations return simulated responses.
- **Assessment:** Persistent database behavior was not verified.

## Notes

All observations are based on testing the DummyJSON mock API. Production API behavior may differ.