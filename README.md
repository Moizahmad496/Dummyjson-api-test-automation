![Newman API Automation](https://github.com/Moizahmad496/Dummyjson-api-test-automation/actions/workflows/newman-api-tests.yml/badge.svg)
# DummyJSON API Test Automation

An API testing and automation project built using **Postman, JavaScript, Newman, and Newman HTML Extra Reporter**. This project demonstrates API validation, positive and negative testing, dynamic data handling, request chaining, and command-line test execution.

## Project Overview

The objective of this project is to validate REST API endpoints using reusable Postman test scripts and automate collection execution through Newman.

**API Under Test:** [DummyJSON](https://dummyjson.com/)

## Tools & Technologies

- Postman – API request creation and test execution
- JavaScript – Writing reusable test assertions and scripts
- Newman – Command-line collection execution
- Newman HTML Extra Reporter – HTML test reporting
- Git & GitHub – Version control and project hosting

## Test Coverage

### 1. Products API

- Retrieve products and individual product details
- Search products
- Pagination and boundary-value testing
- Dynamic product ID generation
- Request chaining and response validation

### 2. Authentication & Authorization

- User login and token extraction
- Authenticated endpoint validation
- Unauthorized access testing
- Authentication response validation

### 3. Users API

- Retrieve all users and individual user details
- Search users
- Validate search results
- Negative testing and pagination

### 4. Carts API

- Retrieve all carts and individual carts
- Retrieve carts by user
- Add, update, and delete cart operations
- Validate response data, quantities, and totals

## Automation Features

- Reusable collection-level test scripts
- Dynamic environment variables
- Data-driven request validation
- Response status and response-time validation
- JSON content-type validation
- Newman CLI execution
- HTML execution reports

## Project Structure

```text
Dummyjson-api-test-automation/
│
├── collection/
│   └── DummyJSON-API-Automation.postman_collection.json
│
├── environment/
│   └── QA-Environment.example.json
│
├── reports/
│   └── DummyJSON-API-Report.html
│
├── .gitignore
└── README.md
```

## How to Run the Project

### Prerequisites

- Node.js and npm
- Newman
- Newman HTML Extra Reporter

### Install Newman

```bash
npm install -g newman
```

### Install HTML Extra Reporter

```bash
npm install -g newman-reporter-htmlextra
```

### Execute the Collection

```bash
newman run collection/DummyJSON-API-Automation.postman_collection.json -e environment/QA-Environment.example.json
```

### Generate HTML Report

First, create the reports directory if it doesn't exist:

```bash
mkdir reports
```

Then execute:

```bash
newman run collection/DummyJSON-API-Automation.postman_collection.json -e environment/QA-Environment.example.json -r cli,htmlextra --reporter-htmlextra-export reports/DummyJSON-API-Report.html
```

## Test Execution Report


The API automation collection is executed using Newman, with HTML reports generated through the HTML Extra reporter.

### Execution Summary
![Newman Report Summary](Screenshots/newman-report-summary.png.png)

### Detailed Test Results
![Newman Test Details](Screenshots/newman-report-testdetails.png.png)

## Important Note About DummyJSON

DummyJSON simulates POST, PUT, and DELETE operations. Although these operations return successful responses, changes are not permanently persisted in the underlying dataset.

Therefore, CRUD response validation is included in this project, while persistent data verification is outside its scope.

## Author

**Moiz Ahmad**

QA Engineer | API Testing | Postman | Cypress | JavaScript
