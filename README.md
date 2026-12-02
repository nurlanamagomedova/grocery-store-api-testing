# grocery-store-api-testing
Postman collection for REST API testing of the Simple Grocery Store API: 115 requests, positive and negative scenarios, automated test scripts, bug reports.

## Project Overview

This project focuses on testing the Simple Grocery Store API using Postman. It includes positive and negative test scenarios, automated test scripts, API response validation, and bug reporting.

The main goal is to verify API functionality, validate response status codes and response bodies, and identify unexpected system behavior.

## Tools & Technologies

- Postman
- REST API
- JavaScript (Postman Test Scripts)
- JSON
- Git & GitHub

## API Testing Coverage

The collection includes the following API modules:

- **API Authentication** – API client registration and input validation.
- **Status** – API availability and status verification.
- **Products** – Retrieving products, filtering by availability, and validating query parameters.
- **Carts** – Creating carts, adding, updating, and deleting cart items.
- **Orders** – Creating, retrieving, and updating orders, including invoice validation.

## Testing Types

- Positive Testing
- Negative Testing
- Functional Testing
- Boundary Value Testing
- Input Validation Testing
- Security Testing (SQL Injection and XSS)

## Test Automation

Postman JavaScript scripts are used to:

- Validate HTTP status codes.
- Verify response body and error messages.
- Check response properties.
- Generate dynamic test data.
- Extract and store values from API responses.
- Use Collection Variables to manage access tokens, product IDs, cart IDs, item IDs, and order IDs.

## Bug Reporting

The project includes 18 documented bug reports covering functional and security issues.

Each bug report contains:
- Bug ID and Title
- Environment
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity and Priority

## How to Run

1. Download the Postman collection from this repository.
2. Open Postman.
3. Click **Import** and select the downloaded JSON file.
4. Configure the `Base_url` collection variable with the API base URL.
5. Send the requests and review the test results in the **Test Results** tab.
