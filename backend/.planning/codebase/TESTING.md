# Testing Patterns

**Analysis Date:** 2026-06-25

## Current State

**There are no automated tests in this codebase.** The repository contains a single project, `src/Api/Omedicall.Api.csproj` (the ASP.NET Core API), and the solution `omedicall-backend.sln` references only that project. No test project (`*.Tests.csproj`), no `*.test.*`/`*.spec.*` files, and no test runner package exist.

This document therefore describes the **recommended testing setup** to adopt, aligned with the conventions already present in the codebase, plus the manual verification path that currently exists.

## Test Framework

**Runner:**
- None configured. Recommended: **xUnit** (the .NET default and the framework called out by the project's `dotnet-backend-patterns` skill).

**Assertion / Mocking:**
- None present. Recommended: built-in xUnit assertions + `FluentAssertions`; `NSubstitute` or `Moq` for mocking; `Microsoft.AspNetCore.Mvc.Testing` (`WebApplicationFactory`) for integration tests.

**Run Commands** (after adding a test project):
```bash
dotnet test                                  # Run all tests
dotnet watch test --project tests/...        # Watch mode
dotnet test --collect:"XPlat Code Coverage"  # Coverage (coverlet)
```

## Recommended Test File Organization

**Location:**
- Separate test project under a `tests/` directory, mirroring the slice layout: `tests/Omedicall.Api.Tests/`. Add it to `omedicall-backend.sln`.

**Naming:**
- Test files mirror the unit under test with a `Tests` suffix: `LoginHandlerTests.cs`, `LoginValidatorTests.cs`, `AuthEndpointsTests.cs`.
- Test methods: `Method_Scenario_ExpectedResult` (e.g. `HandleAsync_WithInvalidPassword_ReturnsFailure`).

**Structure:**
```
tests/
  Omedicall.Api.Tests/
    Features/
      Auth/
        LoginHandlerTests.cs
        LoginValidatorTests.cs
    Infrastructure/
      OmedicallDbContextTests.cs
    Integration/
      AuthEndpointsTests.cs
```

## Recommended Test Structure

**Suite organization (Arrange-Act-Assert):**
```csharp
public sealed class LoginHandlerTests
{
    [Fact]
    public async Task HandleAsync_WithValidCredentials_ReturnsSuccess()
    {
        // Arrange
        await using var db = NewInMemoryContext();
        // seed user...
        var handler = new LoginHandler(db, new JwtTokenService(new JwtOptions()));

        // Act
        var (success, response, error) = await handler.HandleAsync(
            new LoginRequest("user@test.com", "secret1"));

        // Assert
        Assert.True(success);
        Assert.NotNull(response);
        Assert.Null(error);
    }
}
```

The handler's `(bool Success, T? Response, string? Error)` tuple return shape (see `src/Api/Features/Auth/LoginHandler.cs`) makes handlers cleanly unit-testable without mocking HTTP — assert directly on the tuple.

## Mocking

**What to mock:**
- `JwtTokenService` is constructed directly (no interface); pass a real instance with a test `JwtOptions`, or extract an interface if isolation is needed.
- Validators (`IValidator<LoginRequest>`) at the endpoint boundary.

**What NOT to mock:**
- `OmedicallDbContext` — prefer the EF Core **in-memory** or **SQLite in-memory** provider over mocking `DbSet<>`. The context's primary-constructor shape (`OmedicallDbContext(DbContextOptions<OmedicallDbContext> options)`) supports this directly:

```csharp
static OmedicallDbContext NewInMemoryContext() =>
    new(new DbContextOptionsBuilder<OmedicallDbContext>()
        .UseInMemoryDatabase(Guid.NewGuid().ToString()).Options);
```

## Fixtures and Factories

- No fixtures exist. The closest current artifact is the production seeder `src/Api/Infrastructure/OmedicallSeeder.cs`, which can serve as a reference for building test data factories.
- Recommended: reuse domain entity inline defaults (`Guid.NewGuid()`, `DateTime.UtcNow`, `required` properties) when constructing test objects.

## Coverage

**Requirements:** None enforced. No coverage tooling configured.

**View Coverage** (after adding coverlet):
```bash
dotnet test --collect:"XPlat Code Coverage"
```

## Recommended Test Types

**Unit Tests:**
- Handlers (`LoginHandler.HandleAsync`) — assert the result tuple across success/failure/inactive-user/bad-password paths.
- Validators (`LoginValidator`) — assert rules: email format, password min length 6.
- `JwtTokenService.Create` — assert claims and expiry.

**Integration Tests:**
- Minimal-API endpoints via `WebApplicationFactory<Program>` (Program uses top-level statements; `Program` is the entry type). Exercise `/api/auth/login`, `/api/auth/me`, `/api/catalog/*`, `/api/providers`, and `/health`.
- Cover auth attributes: `AllowAnonymous` vs `RequireAuthorization` routes (expect 401 without a token).

**E2E Tests:**
- Not used.

## Current Manual Verification

- `/health` health-check endpoint (registered in `ServiceExtensions.MapApiEndpoints`) for liveness.
- Scalar API reference UI in Development (`MapScalarApiReference`) for manual exploration of endpoints.
- Docker-based run via the root `Dockerfile`; DB auto-created and seeded on startup (`InitializeOmedicallDatabaseAsync`).

## Common Patterns (recommended)

**Async testing:**
```csharp
[Fact]
public async Task Endpoint_ReturnsOk()
{
    await using var factory = new WebApplicationFactory<Program>();
    var client = factory.CreateClient();
    var resp = await client.GetAsync("/api/catalog/specialties");
    resp.EnsureSuccessStatusCode();
}
```

**Error/failure testing:**
```csharp
[Fact]
public async Task HandleAsync_WithUnknownEmail_ReturnsError()
{
    var (success, response, error) = await handler.HandleAsync(
        new LoginRequest("nobody@test.com", "secret1"));
    Assert.False(success);
    Assert.Equal("Credenciales inválidas.", error);
}
```

---

*Testing analysis: 2026-06-25*
