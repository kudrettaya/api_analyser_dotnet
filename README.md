# API Performance Analyzer – .NET Assignment

## 1. Problem Statement

### Scenario

You are working as a .NET Developer at a SaaS company that provides multiple APIs to its customers.

The company wants to understand the performance and reliability of its APIs. It collects API request logs containing details such as the endpoint, HTTP status code, response time, and customer information.

Your task is to build an **API Performance Analyzer using C# and ASP.NET Core Web API**.

The application should process API request logs, calculate performance metrics for each endpoint, and expose the results through REST APIs.

The goal is to recreate the functionality of an existing Python-based API Performance Analyzer in .NET.

---

## 2. Sample Input

Create a file named `request_logs.json` with the following sample data:

```json
[
  {
    "customer_id": "C101",
    "endpoint": "/login",
    "status_code": 200,
    "response_time": 120,
    "timestamp": "2026-12-01T10:00:00"
  },
  {
    "customer_id": "C101",
    "endpoint": "/payment",
    "status_code": 500,
    "response_time": 850,
    "timestamp": "2026-12-01T10:01:00"
  },
  {
    "customer_id": "C102",
    "endpoint": "/login",
    "status_code": 200,
    "response_time": 100,
    "timestamp": "2026-12-01T10:02:00"
  },
  {
    "customer_id": "C101",
    "endpoint": "/payment",
    "status_code": 200,
    "response_time": 300,
    "timestamp": "2026-12-01T10:03:00"
  },
  {
    "customer_id": "C102",
    "endpoint": "/payment",
    "status_code": 503,
    "response_time": 950,
    "timestamp": "2026-12-01T10:04:00"
  },
  {
    "customer_id": "C101",
    "endpoint": "/login",
    "status_code": 404,
    "response_time": 400,
    "timestamp": "2026-12-01T10:05:00"
  },
  {
    "customer_id": "C103",
    "endpoint": "/users",
    "status_code": 200,
    "response_time": 150,
    "timestamp": "2026-12-01T10:06:00"
  },
  {
    "customer_id": "C102",
    "endpoint": "/payment",
    "status_code": 500,
    "response_time": 1100,
    "timestamp": "2026-12-01T10:07:00"
  }
]
```

---

## 3. Functional Requirements

### Requirement 1: Read Request Logs

- Read request logs from the `request_logs.json` file.
- Deserialize the JSON data into appropriate C# models.
- Handle missing or invalid input files appropriately.

### Requirement 2: Analyze API Requests

Group the request logs by endpoint and calculate:

| Metric | Description |
|---|---|
| Total Requests | Total number of requests received by an endpoint |
| Successful | Requests with HTTP status codes between 200 and 299 |
| Failed | Requests with any status code outside the 200–299 range |
| Average Response Time | Average response time of all requests for that endpoint |

Round the average response time to **2 decimal places**.

### Requirement 3: Implement REST APIs

Implement the following endpoints.

#### 1. Health Check

**GET** `/health`


#### 2. Get Performance Report

**GET** `/report`

Returns performance metrics for all endpoints.


#### 3. Get Report for a Specific Endpoint

**GET** `/report/{endpoint}`

Example: `GET /report/login`


#### 4. Analyze Custom Request Logs

**POST** `/analyze`

Accept a JSON array of request logs and return the performance report.

Example request:

```json
[
  {
    "customer_id": "C101",
    "endpoint": "/login",
    "status_code": 200,
    "response_time": 120,
    "timestamp": "2026-12-01T10:00:00"
  },
  {
    "customer_id": "C101",
    "endpoint": "/login",
    "status_code": 500,
    "response_time": 300,
    "timestamp": "2026-12-01T10:01:00"
  }
]
```

---

## 4. Validation and Error Handling

Handle the following scenarios:

- Missing required fields in request logs.
- Invalid data types for fields.
- Empty request payloads.
- Requests for endpoints that do not exist.
- Missing or invalid JSON files.

