<div align="center">

# EMPLOYEE MANAGEMENT API

### A Clean & Efficient RESTful API Built with ASP.NET Core

A backend application designed to manage employee records through RESTful endpoints, featuring asynchronous operations, Entity Framework Core, and SQL Server integration.

<br/>

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/aspnet/core/)
[![Entity Framework Core](https://img.shields.io/badge/Entity%20Framework%20Core-ORM-6A5ACD?style=for-the-badge)](https://learn.microsoft.com/en-us/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![C#](https://img.shields.io/badge/C%23-Programming-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)

<br/>

**[Explore Repository](https://github.com/esraahamada260/EmployeeManagementAPI)**

</div>

---

## 01. Project Overview

**Employee Management API** is a RESTful backend application developed using ASP.NET Core Web API and .NET 10.

The project provides a structured way to manage employee information, allowing clients to perform essential CRUD operations through HTTP requests.

It focuses on clean separation of responsibilities, asynchronous database operations, request validation, and efficient data access using Entity Framework Core.

### What Can It Do?

| Capability | Description |
|:---|:---|
| Create Employees | Add new employee records. |
| Retrieve Employees | Get all employees or retrieve a specific employee by ID. |
| Update Employees | Modify existing employee information. |
| Delete Employees | Remove employee records from the database. |
| Data Validation | Validate incoming employee data using Data Annotations. |
| Async Operations | Handle database operations asynchronously. |
| Error Handling | Return appropriate HTTP responses for missing records. |

---

## 02. Technology Stack

The project uses the following technologies:

| Technology | Purpose |
|:---|:---|
| C# | Main programming language |
| .NET 10 | Application framework |
| ASP.NET Core Web API | Building RESTful endpoints |
| Entity Framework Core 10 | Object-Relational Mapping (ORM) |
| SQL Server | Relational database |
| LINQ | Querying employee records |
| Async/Await | Non-blocking asynchronous operations |
| Dependency Injection | Managing application dependencies |
| Swagger / OpenAPI | API exploration and documentation |
| Data Annotations | Model and request validation |

---

## 03. Application Architecture

The application follows a layered structure that separates HTTP request handling from business logic and database operations.

### Request Flow

<div align="center">

```text
          API CLIENT
              |
              | HTTP Request
              v
    +----------------------+
    |  EmployeesController |
    +----------------------+
              |
              | Calls Service
              v
    +----------------------+
    |    IEmployeeService  |
    |    EmployeeService   |
    +----------------------+
              |
              | Entity Framework Core
              v
    +----------------------+
    |      AppDbContext    |
    +----------------------+
              |
              | SQL Queries
              v
    +----------------------+
    |     SQL Server       |
    +----------------------+

```

</div>

### Architecture Responsibilities

**Controllers**

Handle incoming HTTP requests, communicate with the service layer, and return appropriate HTTP responses.

**Services**

Contain the employee-related business logic and handle CRUD operations.

**Data**

Contains the application's database context (`AppDbContext`) responsible for communicating with SQL Server through Entity Framework Core.

**Models**

Define the employee entity and its properties.

**DTOs**

Define the data structures used when creating and updating employee records, keeping request models separate from the database entity.

---

## 04. Project Structure

The repository is organized into the following folders and files:

```text
EmployeeManagementAPI/
│
├── Controllers/
│   └── EmployeesController.cs
│
├── DTOs/
│   ├── CreateEmployeeDto.cs
│   └── UpdateEmployeeDto.cs
│
├── Data/
│   └── AppDbContext.cs
│
├── Migrations/
│   └── Database migration files
│
├── Models/
│   └── Employee.cs
│
├── Properties/
│   └── launchSettings.json
│
├── Services/
│   ├── IEmployeeService.cs
│   └── EmployeeService.cs
│
├── EmployeeManagementAPI.csproj
├── EmployeeManagementAPI.http
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
│
└── Employee Management API
    └── Performance Measurement Report.md
```

### Important Files

| File | Responsibility |
|:---|:---|
| `Program.cs` | Configures services, database connection, Swagger, and middleware. |
| `AppDbContext.cs` | Defines the database context and Employees DbSet. |
| `Employee.cs` | Represents the employee database entity. |
| `EmployeesController.cs` | Exposes employee CRUD endpoints. |
| `EmployeeService.cs` | Implements employee management operations. |
| `IEmployeeService.cs` | Defines the employee service contract. |
| `CreateEmployeeDto.cs` | Defines employee creation input data. |
| `UpdateEmployeeDto.cs` | Defines employee update input data. |
| `EmployeeManagementAPI.http` | Contains HTTP requests for testing the API. |
| `Migrations/` | Contains Entity Framework Core database migration files. |
| `appsettings.json` | Stores application configuration, including the database connection string. |

---

## 05. API Endpoints

The API exposes the following employee management endpoints:

**Base Route**

```http
/api/Employees
```

| HTTP Method | Endpoint | Description | Success Response |
|:---:|:---|:---|:---:|
| GET | `/api/Employees` | Retrieve all employees | 200 OK |
| GET | `/api/Employees/{id}` | Retrieve an employee by ID | 200 OK |
| POST | `/api/Employees` | Create a new employee | 201 Created |
| PUT | `/api/Employees/{id}` | Update an existing employee | 204 No Content |
| DELETE | `/api/Employees/{id}` | Delete an employee | 204 No Content |

### Create Employee

**Request**

```http
POST /api/Employees
Content-Type: application/json
```

**Request Body**

```json
{
  "fullName": "Ahmed Mohamed",
  "email": "ahmed@example.com",
  "department": "IT",
  "salary": 15000
}
```

**Response**

```http
201 Created
```

### Retrieve All Employees

```http
GET /api/Employees
```

Returns a list of employee records.

### Retrieve Employee by ID

```http
GET /api/Employees/1
```

Returns the requested employee or `404 Not Found` if the employee does not exist.

### Update Employee

```http
PUT /api/Employees/1
Content-Type: application/json
```

**Request Body**

```json
{
  "fullName": "Ahmed Ali Mohamed",
  "email": "ahmed.ali@example.com",
  "department": "Software Engineering",
  "salary": 18000
}
```

### Delete Employee

```http
DELETE /api/Employees/1
```

Deletes the specified employee if found.

### HTTP Status Codes

| Status Code | Meaning |
|:---:|:---|
| 200 | Request completed successfully. |
| 201 | Employee created successfully. |
| 204 | Update or delete completed successfully. |
| 400 | Invalid request data. |
| 404 | Employee not found. |

---

## 06. Data Model

The Employee entity represents the employee information stored in SQL Server.

| Property | Data Type | Description |
|:---|:---|:---|
| Id | int | Unique employee identifier |
| FullName | string | Employee's full name |
| Email | string | Employee's email address |
| Department | string | Employee's department |
| Salary | decimal | Employee's salary |
| CreatedAt | DateTime | Record creation timestamp |

### Validation

The application uses Data Annotations to define validation rules:

- `Required`: Ensures mandatory fields are provided.
- `MaxLength`: Restricts the maximum length of text fields.
- `EmailAddress`: Validates email address format.
- `Range`: Restricts salary values to the configured range.

---

## 07. Performance & Asynchronous Programming

One of the important aspects of this project is exploring asynchronous programming in C#.

Database operations are implemented using `async` and `await` to avoid blocking request-processing threads while waiting for database operations to complete.

The project also includes a performance measurement report comparing sequential and parallel asynchronous execution.

### Performance Experiment

Two independent asynchronous operations were measured using `Stopwatch` and `Task.Delay()`.

| Execution Strategy | Execution Time |
|:---|---:|
| Sequential Execution | 2027 ms |
| Parallel Execution | 1015 ms |
| Time Saved | 1012 ms |
| Performance Improvement | 49.93% |

**Key Observation**

Using `Task.WhenAll()` allowed both independent operations to run concurrently, reducing the total waiting time by approximately 50% in this experiment.

> Note: These measurements are based on simulated asynchronous operations and do not represent a benchmark of actual database query performance.

For more details, see the [Performance Measurement Report](Employee%20Management%20API%20%E2%80%94%20Performance%20Measurement%20Report.md).

---

## 08. Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Visual Studio](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)

### Step 1 — Clone the Repository

```bash
git clone https://github.com/esraahamada260/EmployeeManagementAPI.git
```

### Step 2 — Navigate to the Project

```bash
cd EmployeeManagementAPI
```

### Step 3 — Configure the Database

Open `appsettings.json` and configure your SQL Server connection string.

The project uses the following default configuration:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=EmployeeManagementDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Make sure SQL Server is running and update the connection string according to your local SQL Server instance.

For a different server or SQL authentication, adjust the connection string accordingly.

### Step 4 — Restore Dependencies

```bash
dotnet restore
```

### Step 5 — Apply Database Migrations

If the database has not been created yet, apply the existing Entity Framework Core migrations:

```bash
dotnet ef database update
```

If the EF Core CLI tool is not installed:

```bash
dotnet tool install --global dotnet-ef
```

### Step 6 — Run the Application

```bash
dotnet run
```

The application will start using the configured launch profile.

Check the terminal output for the actual application URL.

### Step 7 — Explore the API

In Development mode, Swagger UI is enabled.

Open:

```text
https://localhost:<port>/swagger
```

Replace `<port>` with the HTTPS port displayed in your terminal or configured in `launchSettings.json`.

You can now explore and test the available endpoints.

---

## 09. Testing the API

You can test the endpoints using:

- Swagger UI.
- Postman.
- The included `EmployeeManagementAPI.http` file.
- Any HTTP client that supports REST requests.

Try performing the following operations:

1. Retrieve all employees.
2. Create a new employee.
3. Retrieve an employee by ID.
4. Update employee information.
5. Delete an employee.
6. Test requests using non-existing employee IDs.

---

## 10. Key Technical Concepts

This project demonstrates practical experience with:

- RESTful API development.
- ASP.NET Core Web API.
- CRUD operations.
- Entity Framework Core.
- SQL Server integration.
- Dependency Injection.
- Service Layer Pattern.
- DTO-based request handling.
- Data Annotations and validation.
- LINQ queries.
- Asynchronous programming.
- CancellationToken.
- `AsNoTracking()` for read-only queries.
- Swagger / OpenAPI documentation.
- HTTP status code handling.
- Entity Framework Core Migrations.
- Performance measurement using Stopwatch.

---

## 11. Future Enhancements

Potential improvements for future versions include:

- Authentication and authorization using JWT.
- Pagination and advanced employee filtering.
- Centralized exception handling.
- Structured logging.
- Automated unit and integration testing.
- Docker support.

---

## 12. Author

<div align="center">

### Esraa Hamada

Junior Full-Stack .NET Developer

Building backend applications with ASP.NET Core and modern web technologies.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-esraahamada260-181717?style=for-the-badge&logo=github)](https://github.com/esraahamada260)
[![LinkedIn]([https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin](https://www.linkedin.com/in/esraa-hamada-3494b6245/))]([https://www.linkedin.com/](https://www.linkedin.com/in/esraa-hamada-3494b6245/))

<br/>

**Built with C# & ASP.NET Core**

</div>
