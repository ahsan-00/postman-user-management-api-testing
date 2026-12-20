# Postman User Management API Testing

A hands-on API testing project using Postman and DummyJSON. This project demonstrates API functional testing, authentication, request chaining, negative testing, pagination, automated assertions, and Collection Runner execution.

## Project Overview

The objective of this project is to practice real-world API testing activities using Postman and a mock REST API.

**API Documentation:** https://dummyjson.com/docs

**Base URL:** https://dummyjson.com

## Tools & Technologies

- Postman
- REST API
- JSON
- JavaScript (Postman test scripts)
- Git & GitHub
- DummyJSON API

## Project Structure

```text
postman-user-management-api-testing/
├── README.md
├── .gitignore
├── collections/
│   └── User-Management-API.postman_collection.json
├── environments/
│   └── PKSF-QA.postman_environment.json
├── reports/
│   └── API-Testing-Execution-Report.md
└── test-documentation/
    ├── Test-Scenarios.md
    ├── Test-Cases.md
    └── Bug-Reports.md
```

## Environment Configuration

Postman environment name: `PKSF-QA`

Environment variables:

| Variable | Description |
|---|---|
| base_url | API base URL |
| access_token | Authentication token |
| user_id | User identifier |
| username | Login username |
| password | Login password |

Sensitive values are not included in the public repository. Configure the required credentials locally before running authentication tests.

## API Testing Coverage

### Authentication
- Login with valid credentials
- Login with invalid credentials
- Retrieve authenticated user information
- Missing access token validation
- Invalid access token validation
- Access token extraction and chaining

### User Management
- Retrieve all users
- Retrieve user by ID
- Create a user (POST)
- Update user using PUT
- Partially update user using PATCH
- Delete a user (DELETE)

### Negative Testing
- Invalid user ID
- Invalid login credentials
- Missing authentication token
- Invalid authentication token
- Missing and invalid input data

### Pagination Testing
- First page retrieval
- Second page retrieval
- Limit and skip validation
- Response array length validation
- User ID sequence validation

## Automated Assertions

Postman test scripts validate:

- HTTP status codes
- Response body properties
- Data types
- Required fields
- Email format
- Authentication error messages
- Pagination metadata
- Response array length

## Collection Runner

The Postman Collection Runner was used to execute the collection and evaluate automated assertions.

The execution identified an issue in the Missing Token scenario, where the request returned HTTP 200 instead of the expected HTTP 401. This result requires further investigation to distinguish request configuration issues from actual API behavior.

## Known Limitations

- DummyJSON is a mock API.
- Create, update, and delete operations simulate data changes.
- Responses do not establish persistent database changes.
- Production API behavior may differ from the mock API.

## Test Documentation

Additional project documentation is available in:

- `test-documentation/Test-Scenarios.md`
- `test-documentation/Test-Cases.md`
- `test-documentation/Bug-Reports.md`
- `reports/API-Testing-Execution-Report.md`

## Author

**Md Ahsan Habib**

QA Engineer | Software Quality Assurance

[LinkedIn](https://linkedin.com/in/mahqa/)
