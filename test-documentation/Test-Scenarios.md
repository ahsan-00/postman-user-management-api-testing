# API Test Scenarios – User Management API

## 1. Authentication Testing

| ID | Test Scenario | Expected Result |
|---|---|---|
| AUTH-001 | Login with valid credentials | HTTP 200 and access token returned |
| AUTH-002 | Login with invalid credentials | HTTP 400 and error message returned |
| AUTH-003 | Retrieve current user with valid token | HTTP 200 and authenticated user details returned |
| AUTH-004 | Retrieve current user without token | HTTP 401 Unauthorized |
| AUTH-005 | Retrieve current user with invalid token | HTTP 401 Unauthorized |

## 2. User Retrieval Testing

| ID | Test Scenario | Expected Result |
|---|---|---|
| USER-001 | Retrieve all users | HTTP 200 and users array returned |
| USER-002 | Retrieve user by valid ID | HTTP 200 and matching user details returned |
| USER-003 | Retrieve user by invalid ID | HTTP 404 and error message returned |

## 3. User Creation Testing

| ID | Test Scenario | Expected Result |
|---|---|---|
| CREATE-001 | Create user with valid data | HTTP 201 and created user response returned |
| CREATE-002 | Create user with missing fields | Behavior should match defined validation requirements |
| CREATE-003 | Create user with invalid data types | Invalid data should be rejected if required by API specification |

## 4. User Update Testing

| ID | Test Scenario | Expected Result |
|---|---|---|
| UPDATE-001 | Update user using PUT | HTTP 200 and updated user representation returned |
| UPDATE-002 | Partially update user using PATCH | HTTP 200 and specified fields updated |

## 5. User Deletion Testing

| ID | Test Scenario | Expected Result |
|---|---|---|
| DELETE-001 | Delete user with valid ID | HTTP 200 and deletion confirmation returned |

## 6. Pagination Testing

| ID | Test Scenario | Expected Result |
|---|---|---|
| PAGE-001 | Retrieve first page with limit 10 and skip 0 | HTTP 200 and 10 users returned |
| PAGE-002 | Retrieve second page with limit 10 and skip 10 | HTTP 200 and next 10 users returned |
| PAGE-003 | Validate pagination metadata | Total, skip and limit values are correct |
| PAGE-004 | Validate user sequence across pages | Second page starts with the expected next user ID |

## 7. General Response Validation

- Verify appropriate HTTP status codes.
- Validate response body structure.
- Validate expected field names and data types.
- Validate error messages for negative scenarios.
- Verify response consistency with API documentation.

## Notes

- Test scenarios are based on the DummyJSON mock API.
- Expected behavior for missing or invalid input should be confirmed against the actual API requirements.
- Mock API responses do not prove persistent database changes.