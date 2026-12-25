# Todo Management API

A backend Todo Management API built using **C#, ASP.NET Core, Entity Framework Core, and Clean Architecture**.

This project focuses on learning how to structure, organize, and develop maintainable backend applications using modern .NET development practices.

## Technologies Used

- C#
- ASP.NET Core Web API
- .NET
- Entity Framework Core
- SQL Database
- Dependency Injection
- Clean Architecture

## Project Structure

The solution is organized into separate projects, each responsible for a specific part of the application.

```text
TodoApi/
├── Email.API/
├── EmailService/
├── Todo.API/
├── Todo.Application/
├── Todo.Domain/
├── Todo.Infrastructure/
├── Todo.slnx
└── README.md
```

### Architecture Layers

**1. Todo.API (Presentation Layer)**

Handles HTTP requests, API endpoints, and responses.

**2. Todo.Application (Application Layer)**

Contains application logic and coordinates the operations performed by the API.

**3. Todo.Domain (Domain Layer)**

Contains core business entities and domain rules.

**4. Todo.Infrastructure (Infrastructure Layer)**

Handles database operations and external dependencies.

## Key Concepts

This project explores the following concepts:

- Clean Architecture
- Separation of Concerns
- Dependency Injection
- SOLID Principles
- Entity Framework Core
- Repository Pattern
- RESTful API Development

## Getting Started

### Prerequisites

- .NET SDK
- Visual Studio Code or Visual Studio
- SQL Database
- Entity Framework Core CLI

### Running Locally

1. Clone the repository.

```bash
git clone YOUR-REPOSITORY-URL
```

2. Navigate to the project directory.

```bash
cd TodoApi
```

3. Configure your database connection string in the appropriate development configuration file.

4. Restore the project dependencies.

```bash
dotnet restore
```

5. Apply database migrations using the appropriate startup and infrastructure projects.

6. Run the API project.

```bash
dotnet run --project Todo.API
```

*Note: Database configuration, migration commands, and startup instructions should be adjusted to match the actual project implementation.*

## Learning Resources

This project is based on a step-by-step tutorial series:

[Todo API with Clean Architecture – YouTube Playlist](https://www.youtube.com/playlist?list=PLWXMCIy8Ap7lnZ1h0Yaqnn2q4k8HExP5a)

The original tutorial and repository are learning references for this project.

## Future Improvements

- Authentication and Authorization
- User-specific Todo Management
- Docker Integration
- Deployment
- Additional API Features
