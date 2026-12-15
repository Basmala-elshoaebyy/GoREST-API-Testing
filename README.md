# GoREST API Testing

## Project Overview

A practical API testing project using **GoREST v3** and **Postman**, focused on testing REST API functionality, authentication, authorization, data validation, pagination, filtering, and resource relationships.

The project covers functional and negative testing, API behavior investigation, test automation, and execution reporting.

## API Information

- **API:** GoREST v3
- **Base URL:** `https://gorest.co.in/public/v3`
- **Documentation:** https://gorest.co.in/

## Tools Used

- Postman
- Postman CLI
- JavaScript (Postman test scripts)
- JSON
- Git and GitHub
## Some observations that is not documented 
- Idempotency-Key: Repeating a request returned 201 Created; duplicate-resource behavior needed verification.
- Insufficient stock: Adding an item when stock was insufficient returned 201 Created; the business-rule behavior needed further verification.
- 415 Unsupported Media Type: Some update-user and invalid-email test attempts returned 415, which we treated as request configuration/content-type issues rather than confirmed API defects.
- 
## Testing Scope

### 1. Functional Testing

Testing CRUD operations across the available API resources:

- Users
- Posts
- Comments
- Tasks
- Products
- Carts
- Orders

Operations covered include:

- GET
- POST
- PUT
- PATCH
- DELETE

### 2. Negative Testing

- Validation of API behavior under invalid or unexpected conditions:

- Missing required fields.

- Invalid data types.

- Invalid resource IDs.

- Duplicate or conflicting data.

- Missing authentication tokens.

- Invalid or insufficient permissions.

- Unauthorized resource access.

- Invalid request payloads.

### 3. Authentication and Authorization

- Token-based authentication.
- Permission scopes.
- Read-only access.
- Authorization behavior.
- Access restrictions.

### 4. Pagination and Filtering

- Page-size validation.
- Cursor-based pagination.
- Page-number pagination.
- Pagination metadata.
- Filtering behavior.
- Navigation between result pages.
- Boundary conditions.

### 5. Resource Relationships

Testing relationships between API resources, including the Shop workflow involving products, carts, and orders.

### 6. API Behavior and Advanced Testing

Investigation of:

- ETag and `If-Match`.
- Idempotency-Key.
- Token revocation.
- Concurrent operations.
- API error responses.

Some advanced scenarios were subject to the limitations of the public practice API.

### 7. API Security Testing

Exploration of selected OWASP API Security Top 10 concepts, including:

- Broken Object Level Authorization (BOLA).
- Broken Function Level Authorization (BFLA).
- Excessive Data Exposure.
- Mass Assignment.
- Unrestricted Resource Consumption.

These were explored as testing scenarios, not claimed as complete security certification or coverage.

## Test Automation

Postman collections and environments were configured to support automated execution.

Automation activities included:

- Organizing API requests.
- Using environment variables.
- Writing pre-request scripts and test scripts.
- Validating response status codes and response data.
- Executing collections using Postman CLI.
- Generating HTML execution reports.

## Test Results and Documentation

The project includes executed test scenarios, assertions, and documented observations.

Observed behavior and documentation gaps are distinguished from confirmed defects. No bug is reported simply because behavior is unexpected or insufficiently documented.

## Repository Structure

```text
GoREST-API-Testing/
│
├── collections/
├── environments/
├── reports/
├── test-cases/
├── .gitignore
└── README.md
```

## Running the Collection

### Prerequisites

- Postman
- Postman CLI
- A valid GoREST access token

### Configure the Environment

Import the collection and sanitized environment into Postman.

Configure the required token locally. Do not commit private credentials.

The base URL environment variable is:

```text
baseurl = https://gorest.co.in/public/v3
```

### Execute Using Postman CLI

```bash
postman collection run "YOUR_COLLECTION_FILE.json" \
  --environment "YOUR_ENVIRONMENT_FILE.json" \
  -r cli,html \
  --reporter-html-export "reports/GoREST-API-Report.html"
```

Replace the filenames with the actual exported filenames in the repository.

## Conclusion

This project demonstrates practical experience in REST API testing using Postman, covering resource operations, authentication, authorization, pagination, filtering, data relationships, advanced API behavior investigation, automated execution, and test reporting.
