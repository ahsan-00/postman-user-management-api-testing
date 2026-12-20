# API Testing Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Project | User Management API |
| Testing Tool | Postman |
| Environment | PKSF-QA |
| API Provider | DummyJSON |
| Base URL | https://dummyjson.com |
| Execution Type | Collection Runner |
| Iterations | 1 |
| Test Date | 20 December 2026 |
| Executed By | Md Ahsan Habib |

## 2. Testing Objective

To validate the User Management API functionality through Postman, covering authentication, user management operations, negative scenarios, pagination, and automated response assertions.

## 3. Testing Scope

- Authentication and token management
- User retrieval
- User creation
- User update using PUT and PATCH
- User deletion
- Negative API testing
- Pagination validation
- Automated assertions
- Collection Runner execution

## 4. Execution Summary

| Metric | Result |
|---|---|
| Collection Iterations | 1 |
| Requests Executed | To be confirmed |
| Assertions Passed | To be confirmed |
| Assertions Failed | 3 |
| Overall Execution | Completed with failures |

Note: The exact request count and total passed assertion count were not captured in the available execution output.

## 5. Execution Results

| Test Scenario | Expected Status | Actual Status | Result |
|---|---:|---:|---|
| Valid Login | 200 | 200 | PASS |
| Invalid Login | 400 | 400 | PASS |
| Get Current User | 200 | 200 | PASS |
| Missing Token | 401 | 200 | FAIL |
| Invalid Token | 401 | 401 | PASS |
| Get All Users | 200 | 200 | PASS |
| Get User by ID | 200 | 200 | PASS |

## 6. Failed Test Analysis

### Missing Token Validation

**Expected:** HTTP 401 Unauthorized.

**Actual:** HTTP 200 OK.

**Failed Assertions:**
1. Expected status code 401 but received 200.
2. Expected error message to be a string, but it was undefined.
3. Expected authentication error message was missing.

**Initial Assessment:** Possible Postman authorization inheritance or header configuration issue. Requires further investigation.

## 7. Additional Testing Observations

- User creation accepted missing fields.
- User creation accepted invalid data types.
- PUT response retained existing fields in the returned representation.
- PATCH updated the specified field while retaining other fields.
- DELETE returned an `isDeleted` flag and deletion timestamp.
- Pagination tests validated 10 users per page and the expected second-page starting ID.

## 8. Test Limitations

- DummyJSON is a mock API.
- Write operations simulate data changes.
- Persistent database changes were not verified.
- Results may differ from a production API.

## 9. Conclusion

The Collection Runner execution completed and validated multiple API scenarios successfully.

One authentication scenario failed because the Missing Token request returned HTTP 200 instead of the expected HTTP 401. This requires investigation before determining whether the issue is related to Postman configuration or API behavior.

**Overall Assessment:** Testing completed with one unresolved authentication scenario.

**Final Status:** Conditional – Investigation Required.