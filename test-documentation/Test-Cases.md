# API Test Cases – User Management API

**Project:** User Management API  
**Tool:** Postman  
**Environment:** PKSF-QA  
**Base URL:** https://dummyjson.com

## 1. Authentication Test Cases

### TC-AUTH-001: Login with Valid Credentials

- **Precondition:** Postman environment is configured.
- **Method:** POST
- **Endpoint:** /auth/login
- **Test Data:** Valid username and password.
- **Steps:**
  1. Open the Login request.
  2. Provide valid credentials.
  3. Send the request.
- **Expected Result:**
  - HTTP 200.
  - Access token is returned.
  - User ID and username are correct.
- **Actual Result:** Successful login response received.
- **Status:** PASS

### TC-AUTH-002: Login with Invalid Credentials

- **Method:** POST
- **Endpoint:** /auth/login
- **Test Data:** Valid username with incorrect password.
- **Steps:**
  1. Open the invalid login request.
  2. Enter incorrect credentials.
  3. Send the request.
- **Expected Result:** HTTP 400 with an appropriate error message.
- **Actual Result:** HTTP 400 with invalid credentials message.
- **Status:** PASS

### TC-AUTH-003: Access Current User with Valid Token

- **Method:** GET
- **Endpoint:** /auth/me
- **Precondition:** Valid access token is available.
- **Steps:**
  1. Configure Bearer Token authentication.
  2. Use the access token environment variable.
  3. Send the request.
- **Expected Result:** HTTP 200 and authenticated user information.
- **Actual Result:** HTTP 200 with correct user information.
- **Status:** PASS

### TC-AUTH-004: Access Current User without Token

- **Method:** GET
- **Endpoint:** /auth/me
- **Steps:**
  1. Disable authentication.
  2. Ensure no Authorization header is sent.
  3. Send the request.
- **Expected Result:** HTTP 401 Unauthorized.
- **Actual Result:** HTTP 200 during Collection Runner execution.
- **Status:** FAIL – Requires investigation.

### TC-AUTH-005: Access Current User with Invalid Token

- **Method:** GET
- **Endpoint:** /auth/me
- **Test Data:** Invalid token.
- **Expected Result:** HTTP 401 Unauthorized.
- **Actual Result:** HTTP 401 with invalid/expired token message.
- **Status:** PASS

## 2. User Retrieval Test Cases

### TC-USER-001: Retrieve All Users

- **Method:** GET
- **Endpoint:** /users
- **Expected Result:** HTTP 200 and users array returned.
- **Actual Result:** HTTP 200 with valid users array.
- **Status:** PASS

### TC-USER-002: Retrieve User by Valid ID

- **Method:** GET
- **Endpoint:** /users/1
- **Expected Result:** HTTP 200 with matching user information.
- **Actual Result:** HTTP 200 with correct user information.
- **Status:** PASS

### TC-USER-003: Retrieve User by Invalid ID

- **Method:** GET
- **Endpoint:** /users/999999
- **Expected Result:** HTTP 404 with appropriate error message.
- **Actual Result:** HTTP 404 with user not found message.
- **Status:** PASS

## 3. User Creation Test Cases

### TC-CREATE-001: Create User with Valid Data

- **Method:** POST
- **Endpoint:** /users/add
- **Expected Result:** HTTP 201 and created user response.
- **Actual Result:** HTTP 201 with generated user ID and submitted data.
- **Status:** PASS

### TC-CREATE-002: Create User with Missing Fields

- **Method:** POST
- **Endpoint:** /users/add
- **Expected Result:** Depends on API validation requirements.
- **Actual Result:** HTTP 201; missing fields were accepted.
- **Status:** OBSERVED – Requirements review needed.

### TC-CREATE-003: Create User with Invalid Data Types

- **Method:** POST
- **Endpoint:** /users/add
- **Expected Result:** Invalid data should be rejected if required by API specification.
- **Actual Result:** HTTP 201; invalid values were accepted.
- **Status:** OBSERVED – Requirements review needed.

## 4. User Update Test Cases

### TC-UPDATE-001: Update User using PUT

- **Method:** PUT
- **Endpoint:** /users/1
- **Expected Result:** HTTP 200 with updated user representation.
- **Actual Result:** HTTP 200 with updated fields returned.
- **Status:** PASS

### TC-UPDATE-002: Partially Update User using PATCH

- **Method:** PATCH
- **Endpoint:** /users/1
- **Expected Result:** HTTP 200 and specified field updated.
- **Actual Result:** HTTP 200; age updated while other fields remained.
- **Status:** PASS

## 5. User Deletion Test Case

### TC-DELETE-001: Delete User with Valid ID

- **Method:** DELETE
- **Endpoint:** /users/1
- **Expected Result:** HTTP 200 with deletion confirmation.
- **Actual Result:** HTTP 200 with isDeleted flag and deletion timestamp.
- **Status:** PASS

## 6. Pagination Test Cases

### TC-PAGE-001: Retrieve First Page

- **Method:** GET
- **Endpoint:** /users?limit=10&skip=0
- **Expected Result:** HTTP 200, 10 users, correct pagination metadata.
- **Actual Result:** All assertions passed.
- **Status:** PASS

### TC-PAGE-002: Retrieve Second Page

- **Method:** GET
- **Endpoint:** /users?limit=10&skip=10
- **Expected Result:** HTTP 200, 10 users, skip=10 and first returned user ID=11.
- **Actual Result:** All 6 assertions passed.
- **Status:** PASS

## Notes

- Actual results represent observed DummyJSON responses.
- DummyJSON simulates create, update and delete operations.
- Persistent database changes were not verified.
- The Missing Token failure requires investigation before being classified as an API defect.