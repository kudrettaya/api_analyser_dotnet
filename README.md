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

Expected response:

```json
{
  "status": "ok"
}
```

#### 2. Get Performance Report

**GET** `/report`

Returns performance metrics for all endpoints.

Expected response:

```json
{
  "/login": {
    "total_requests": 3,
    "successful": 2,
    "failed": 1,
    "average_response_time": 206.67
  },
  "/payment": {
    "total_requests": 4,
    "successful": 1,
    "failed": 3,
    "average_response_time": 800.0
  },
  "/users": {
    "total_requests": 1,
    "successful": 1,
    "failed": 0,
    "average_response_time": 150.0
  }
}
```

#### 3. Get Report for a Specific Endpoint

**GET** `/report/{endpoint}`

Example: `GET /report/login`

Expected response:

```json
{
  "/login": {
    "total_requests": 3,
    "successful": 2,
    "failed": 1,
    "average_response_time": 206.67
  }
}
```

If the endpoint does not exist, return HTTP `404 Not Found`.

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

Expected response:

```json
{
  "/login": {
    "total_requests": 2,
    "successful": 1,
    "failed": 1,
    "average_response_time": 210.0
  }
}
```

---

## 4. Validation and Error Handling

Handle the following scenarios:

- Missing required fields in request logs.
- Invalid data types for fields.
- Empty request payloads.
- Requests for endpoints that do not exist.
- Missing or invalid JSON files.

Return appropriate HTTP status codes and meaningful error messages.

- Invalid request data: HTTP `422 Unprocessable Entity`.
- Missing endpoint: HTTP `404 Not Found`.

---

## 5. Technical Requirements

Use the following technologies:

- **Language:** C#
- **Framework:** ASP.NET Core Web API
- **Data Format:** JSON
- **API Documentation:** Swagger / OpenAPI

Follow good coding practices:

- Use appropriate models and DTOs.
- Keep business logic separate from controllers.
- Use dependency injection.
- Implement proper exception handling.
- Write readable, maintainable, and reusable code.

Suggested project structure:

```text
ApiPerformanceAnalyzer/
├── Controllers/
│   └── ReportController.cs
├── Models/
│   ├── RequestLog.cs
│   └── PerformanceReport.cs
├── Services/
│   ├── IPerformanceAnalyzer.cs
│   └── PerformanceAnalyzer.cs
├── Data/
│   └── request_logs.json
├── Program.cs
├── appsettings.json
└── README.md
```

You may modify the project structure if you maintain a clean separation of responsibilities.

---

## 6. Expected Deliverables

Submit a working .NET project containing:

1. ASP.NET Core Web API implementation.
2. All four API endpoints.
3. JSON-based request log processing.
4. Performance analysis logic.
5. Appropriate validation and error handling.
6. Sample JSON input file.
7. README with setup and execution instructions.
8. Unit tests for the core business logic.

The application should run locally and all endpoints should be testable using Swagger or Postman.

---

## 7. Evaluation Criteria

| Area | What We Evaluate |
|---|---|
| Problem Understanding | Understanding of the requirements and expected output |
| C# Fundamentals | Use of classes, collections, LINQ, and language features |
| ASP.NET Core | Controller design, routing, dependency injection, and API implementation |
| Business Logic | Correct grouping and calculation of metrics |
| API Design | REST conventions and appropriate HTTP status codes |
| Error Handling | Validation and handling of unexpected scenarios |
| Code Quality | Clean architecture, readability, and maintainability |
| Testing | Ability to validate the implementation |

---

## 8. Bonus (Optional)

If time permits, consider implementing one or more of the following:

- Add filtering by customer ID.
- Add an endpoint to identify the slowest API endpoint.
- Add unit tests for invalid and edge-case inputs.
- Support uploading a JSON file instead of relying only on a local file.

---

## 9. Suggested Time Allocation

| Activity | Duration |
|---|---:|
| Understand the problem and discuss the approach | 5 minutes |
| Implement the core business logic | 15 minutes |
| Implement API endpoints | 15 minutes |
| Test and debug | 10 minutes |
| Discussion and technical questions | 15 minutes |
| **Total** | **60 minutes** |

Focus on completing the core requirements first. Bonus features are optional and should only be attempted if time permits.

---

## 10. Reference

The assignment is based on the functionality of the following Python project:

[API Performance Analyzer – Python Reference](https://github.com/kudrettaya/api_performance_analyser)

The objective is to recreate the same functionality using **C# and ASP.NET Core Web API**. You are not expected to convert the Python code line by line; implement equivalent functionality using appropriate .NET practices.
