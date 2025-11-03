# HospitalManagementSystem — Architecture Overview

This document describes the layered architecture, responsibilities and startup flow for this repository.

## Layers & Purpose
- API (presentation)
  - Hosts the HTTP surface and middleware. See [src/API/Program.cs](src/API/Program.cs).
  - API wiring helpers:
    - [`API.Extensions.SwaggerExtensions.AddCustomSwaggerServices`](src/API/Extensions/SwaggerExtensions.cs)
    - [`API.Extensions.LoggerExtensions.AddLoggerServices`](src/API/Extensions/LoggerExtensions.cs)
    - Rate limiting and JWT wiring are configured in [src/API/Extensions](src/API/Extensions).
  - Configuration files:
    - [src/API/appsettings.json](src/API/appsettings.json)
    - [src/API/loggersettings.json](src/API/loggersettings.json)

- Application (business orchestration)
  - Use-cases / services, DTOs (requests/responses) and AutoMapper profiles.
  - Service registration helper: [`Application.ApplicationExtensions.AddApplicationServices`](src/Application/ApplicationExtensions.cs)
  - Example service: [`Application.Services.HospitalDiagnosisListService`](src/Application/Services/HospitalDiagnosisListService.cs)

- Domain (core model)
  - Entities and base types: [src/Domain/Entities](src/Domain/Entities) and [src/Domain/Common/BaseEntity.cs](src/Domain/Common/BaseEntity.cs)

- Persistence (data access)
  - EF Core DbContext, entity configurations, migrations and repository implementations: [src/Persistence](src/Persistence)
  - Startup helper: [src/Persistence/PersistenceExtensions.cs](src/Persistence/PersistenceExtensions.cs)

- Infrastructure (cross-cutting)
  - Logging, exception handling, notifications, utilities.
  - Exception handler example: [`Infrastructure.Exceptions.Handlers.HttpExceptionHandler`](src/Infrastructure/Exceptions/Handlers/HttpExceptionHandler.cs)
  - Notification implementation: [`Infrastructure.Notifications.INotificationService`](src/Infrastructure/Notifications/INotificationService.cs) and [`Infrastructure.Notifications.NotificationService`](src/Infrastructure/Notifications/NotificationService.cs)
  - Logging artifacts: [src/Infrastructure/Logging](src/Infrastructure/Logging)

## Startup Sequence (high level)
1. [src/API/Program.cs](src/API/Program.cs) builds the host.
2. Persistence services are registered via [src/Persistence/PersistenceExtensions.cs](src/Persistence/PersistenceExtensions.cs).
3. Application services (AutoMapper + business services) are registered via [`Application.ApplicationExtensions.AddApplicationServices`](src/Application/ApplicationExtensions.cs).
4. API middleware is configured (rate limiting, Swagger, authentication). Swagger helper: [`API.Extensions.SwaggerExtensions.AddCustomSwaggerServices`](src/API/Extensions/SwaggerExtensions.cs).
5. Logger is configured with [`API.Extensions.LoggerExtensions.AddLoggerServices`](src/API/Extensions/LoggerExtensions.cs) which reads [src/API/loggersettings.json](src/API/loggersettings.json).

## Key Cross-Cutting Concerns
- Authentication: JWT configured in [src/API/Extensions/JwtExtensions.cs](src/API/Extensions/JwtExtensions.cs) and app settings [src/API/appsettings.json](src/API/appsettings.json).
- Rate limiting: [src/API/Extensions/RateLimitingExtensions.cs](src/API/Extensions/RateLimitingExtensions.cs) and settings in [src/API/appsettings.json](src/API/appsettings.json).
- Exception handling: centralized handlers and middleware under [src/Infrastructure/Exceptions](src/Infrastructure/Exceptions). See [`Infrastructure.Exceptions.Handlers.HttpExceptionHandler`](src/Infrastructure/Exceptions/Handlers/HttpExceptionHandler.cs).
- Logging: Serilog configured via [src/API/loggersettings.json](src/API/loggersettings.json) and [`API.Extensions.LoggerExtensions.AddLoggerServices`](src/API/Extensions/LoggerExtensions.cs).
- Notifications: RabbitMQ producer in [`Infrastructure.Notifications.NotificationService`](src/Infrastructure/Notifications/NotificationService.cs); RabbitMQ host configured in [src/API/appsettings.json](src/API/appsettings.json).

## Running the Project
- Locally:
  - Restore: `dotnet restore`
  - Apply EF migrations: `dotnet ef database update`
  - Run API: `dotnet run` from [src/API](src/API)
  - Entry script: [src/API/Program.cs](src/API/Program.cs)
- Docker:
  - Build & run via `docker-compose` as described in [README.md](README.md).

## Where to Look First (useful entry points)
- API entry & DI: [src/API/Program.cs](src/API/Program.cs)
- Application DI: [src/Application/ApplicationExtensions.cs](src/Application/ApplicationExtensions.cs)
- Persistence DI: [src/Persistence/PersistenceExtensions.cs](src/Persistence/PersistenceExtensions.cs)
- Exception handling: [src/Infrastructure/Exceptions](src/Infrastructure/Exceptions)
- Notifications: [`Infrastructure.Notifications.NotificationService`](src/Infrastructure/Notifications/NotificationService.cs)

## Notes & Recommendations
- Ensure RabbitMQ is available (default host: `localhost`) or update [src/API/appsettings.json](src/API/appsettings.json).
- Logging writes to files per [src/API/loggersettings.json](src/API/loggersettings.json).
- .gitignore excludes common build and log outputs: [.gitignore](.gitignore).
- For design changes, prefer modifying service contracts in Application layer and unit tests for behavior.
