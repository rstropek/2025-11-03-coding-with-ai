# Full-Stack .NET Aspire + Angular Project

## Architecture Overview

This is a **distributed application** using **.NET Aspire** for orchestration:
- **AppHost** (`AppHost/AppHost.cs`): Orchestrates all services - SQLite database, WebApi, and Angular frontend
- **WebApi** (`WebApi/`): ASP.NET Core minimal API with Entity Framework Core
- **Frontend** (`Frontend/`): Angular 20+ standalone components with signals
- **AppServices** (`AppServices/`): Core business logic and EF Core data access (SQLite)
- **Importer** (`Importer/`): Console app for CSV data import with dry-run support
- **ServiceDefaults** (`ServiceDefaults/`): Shared Aspire configuration (OpenTelemetry, health checks, service discovery)
- **TestInfrastructure** (`TestInfrastructure/`): Reusable xUnit fixtures for database testing

## Critical Workflows

### Running the Application
```bash
# Start entire distributed app (backend + frontend)
dotnet run --project AppHost

# Frontend runs on dynamic PORT set by Aspire
# Backend API auto-discovered via service discovery
```

### Testing
```bash
# Run all tests
dotnet test

# Integration tests use Aspire's DistributedApplicationTestingBuilder
# See WebApiTests/WebApiTestFixture.cs for the pattern
```

### Database Migrations
```bash
# Create migration (from AppServices directory)
cd AppServices
dotnet ef migrations add <MigrationName>

# Database path configured in AppHost/appsettings.json
# Uses design-time factory: ApplicationDataContextFactory
```

### CSV Import
```bash
# Import data (or dry-run)
dotnet run --project Importer -- Data.csv [--dry-run]
```

### Frontend Development
```bash
cd Frontend
npm start  # Runs set-env.js, generates API client, starts dev server
# API client auto-generated from WebApi.json using ng-openapi-gen
```

## Project-Specific Patterns

### Aspire Service Registration
Services reference each other via **Aspire orchestration** (not direct URLs):
```csharp
// AppHost/AppHost.cs pattern
var sqlite = builder.AddSqlite("database", ...);
var webapi = builder.AddProject<Projects.WebApi>("webapi").WithReference(sqlite);
builder.AddNpmApp("frontend", "../Frontend").WithReference(webapi);
```

### Frontend-Backend Integration
- **Environment variables**: Aspire sets `services__webapi__http(s)__0` → consumed by `Frontend/build/set-env.js`
- **API client generation**: Run `npm run generate-web-api` after WebApi changes (auto-runs on `npm start`)
- **CORS**: WebApi allows all origins via `AddCors()` for development

### Testing with Fixtures
This project uses **xUnit class fixtures** extensively:
- **DatabaseFixture** (`TestInfrastructure/`): In-memory SQLite for EF Core tests
  - Keeps connection open to preserve in-memory database across test methods
  - Example: `AppServicesTests/DatabaseTestsWithFixture.cs`
- **WebApiTestFixture** (`WebApiTests/`): Full Aspire app for integration tests
  - Uses `DistributedApplicationTestingBuilder` to spin up real services
  - Waits for "webapi" resource to be healthy before tests run

### Database Context Design
- **ApplicationDataContext** uses `IDesignTimeDbContextFactory` for migrations
- Connection string built from `appsettings.json`: `Database:path` + `Database:fileName`
- SQLite `REAL` type for decimals (precision limitations apply)
- Both Importer and WebApi share the same context configuration pattern

### Dependency Injection Conventions
- Services use **constructor injection** with primary constructors: `Service(IDep1 dep1, IDep2 dep2)`
- Scoped services for database operations: `AddDbContext`, `AddScoped<ILogic, Logic>`
- ServiceDefaults adds: health checks, OpenTelemetry, service discovery, resilience handlers

### Minimal API Endpoints
- Extension method pattern: `MapDemoEndpoints(this IEndpointRouteBuilder)`
- Use `.WithDescription()` for OpenAPI documentation
- Return `Results.Ok()`, `Results.BadRequest()` for explicit HTTP responses
- Example: `WebApi/DemoEndpoints.cs`

### Importer Transaction Pattern
CSV import uses **explicit transactions** with dry-run capability:
1. `BeginTransactionAsync()`
2. `ClearAllAsync()` existing data
3. Parse and `WriteDummiesAsync()`
4. `RollbackTransactionAsync()` if `--dry-run`, else `CommitTransactionAsync()`

## Key Files Reference

- **Solution entry**: `FullStackApp.sln` (9 projects)
- **Orchestration**: `AppHost/AppHost.cs`
- **API setup**: `WebApi/Program.cs`
- **EF migrations**: `AppServices/Migrations/`
- **Shared test infrastructure**: `TestInfrastructure/DatabaseFixture.cs`
- **Frontend conventions**: `Frontend/.github/copilot-instructions.md` (Angular-specific)
