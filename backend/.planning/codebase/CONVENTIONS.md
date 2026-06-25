# Coding Conventions

**Analysis Date:** 2026-06-25

This is a .NET 10 ASP.NET Core minimal-API monolith organized by Vertical Slice Architecture (VSA). All code lives in a single project, `src/Api/Omedicall.Api.csproj`, with `ImplicitUsings`, nullable reference types, and `LangVersion=latest` enabled. C# 12+ idioms (primary constructors, records, collection expressions) are used throughout.

## Naming Patterns

**Files:**
- PascalCase, one logical unit per concern. File name matches primary type: `LoginHandler.cs`, `OmedicallDbContext.cs`, `JwtExtensions.cs`.
- Feature files follow a fixed suffix vocabulary: `*Endpoints.cs`, `*Handler.cs`, `*Validator.cs`, `*Contracts.cs`.
- Multiple small related types may share one file (e.g. `User.cs` holds `User`, `Role`, `UserRole`, `RefreshToken`; `LoginContracts.cs` holds all request/response/DTO records).

**Namespaces:**
- File-scoped namespaces always (`namespace Omedicall.Api.Features.Auth;`).
- Namespace mirrors folder path under the `Omedicall.Api` root: `Omedicall.Api.Features.<Feature>`, `Omedicall.Api.Domain`, `Omedicall.Api.Infrastructure`, `Omedicall.Api.Extensions`.

**Types:**
- Classes/records/methods: PascalCase. Entities and DTOs are PascalCase nouns.
- DTOs end in `Dto` (`UserDto`, `SpecialtyDto`, `DoctorSummaryDto`); request/response records end in `Request`/`Response` (`LoginRequest`, `LoginResponse`).
- Classes are marked `sealed` by default (`sealed class`, `sealed record`). Apply `sealed` to all new classes unless inheritance is intended.

**Functions:**
- PascalCase. Async methods end with `Async` (`HandleAsync`, `SeedAsync`, `InitializeOmedicallDatabaseAsync`).
- Extension methods that build the pipeline use `Add*`/`Map*`/`Use*` verbs matching ASP.NET conventions (`AddApiServices`, `MapAuthEndpoints`, `AddOmedicallJwtAuth`).

**Variables / parameters:**
- camelCase locals and parameters. Abbreviated parameter names are common in lambdas/EF queries (`o`, `e`, `b`, `u`, `s`, `ur`, `db`, `req`, `ct`).

## Code Style

**Formatting:**
- No `.editorconfig`, `.prettierrc`, or analyzer ruleset present — formatting is by convention only (default Visual Studio / `dotnet format` style).
- 4-space indentation, Allman braces, one statement per line.
- Section comments (`// Configure services`, `// Users & Auth`, `// Map endpoints by feature`) group related blocks.

**Linting:**
- No linter or analyzer package configured. Nullable warnings are the primary compile-time safety net (`<Nullable>enable</Nullable>`).

## Import Organization

**Order** (observed, ungrouped but consistently ordered):
1. `System.*` namespaces
2. Third-party / framework namespaces (`FluentValidation`, `Microsoft.EntityFrameworkCore`, `Microsoft.AspNetCore.*`)
3. Project namespaces (`Omedicall.Api.*`)

`global using` is not used explicitly; `ImplicitUsings` covers the common BCL/ASP.NET set.

**Path Aliases:**
- None. Single project, no `using` aliases.

## Endpoint Pattern

Endpoints are the core VSA unit. Each feature exposes one `static class <Feature>Endpoints` with a single `Map<Feature>Endpoints(this IEndpointRouteBuilder app)` extension returning the builder for chaining. Registered centrally in `src/Api/Extensions/ServiceExtensions.cs` (`MapApiEndpoints`).

Each route follows this shape (`src/Api/Features/Catalog/CatalogEndpoints.cs`):

```csharp
app.MapGet("/api/catalog/specialties", async (OmedicallDbContext db) =>
    {
        var items = await db.Specialties
            .OrderBy(s => s.Name)
            .AsNoTracking()
            .Select(s => new SpecialtyDto(s.Id, s.Name, s.Description, s.IconKey))
            .ToListAsync();
        return Results.Ok(items);
    })
    .WithName("ListSpecialties")
    .WithTags("Catalog")
    .AllowAnonymous();
```

Conventions for every route:
- Route templates are kebab/lowercase under `/api/<feature>/...`.
- Dependencies injected as lambda parameters (`OmedicallDbContext db`, `IValidator<T> validator`, handler, `ClaimsPrincipal principal`).
- Always chain `.WithName(...)` (PascalCase action name) and `.WithTags(...)` (feature tag for OpenAPI), then exactly one of `.AllowAnonymous()` / `.RequireAuthorization()`.
- Read queries always use `.AsNoTracking()` and project directly into a DTO with `.Select(...)` — never return entities.
- Return via `Results.Ok(...)`, `Results.Unauthorized()`, `Results.ValidationProblem(...)`.

## Handler Pattern

Non-trivial business logic moves into a `sealed class <X>Handler` using a primary constructor for DI and a `HandleAsync` method (`src/Api/Features/Auth/LoginHandler.cs`):

```csharp
public sealed class LoginHandler(OmedicallDbContext db, JwtTokenService tokens)
{
    public async Task<(bool Success, LoginResponse? Response, string? Error)> HandleAsync(
        LoginRequest req, CancellationToken ct = default)
    {
        ...
        return (true, response, null);
    }
}
```

- Result is returned as a named-tuple `(bool Success, T? Response, string? Error)` rather than throwing.
- `CancellationToken ct = default` is the last parameter on handler methods.
- Handlers are registered `AddScoped` in `Program.cs`.

## Contracts / DTOs

- Always `sealed record` with positional parameters (`src/Api/Features/Auth/LoginContracts.cs`):

```csharp
public sealed record LoginRequest(string Email, string Password);
public sealed record UserDto(Guid Id, string Email, string FullName, string[] Roles);
```

- DTOs are defined inside the feature folder, often inline at the top of the `*Endpoints.cs` file (see `SpecialtyDto`/`LocationDto` in `CatalogEndpoints.cs`).

## Domain Entities

- `sealed class` with mutable auto-properties (`src/Api/Domain/User.cs`).
- `required` modifier for mandatory non-nullable string properties (`required string Email`).
- Identity/audit defaults inline: `Guid Id { get; set; } = Guid.NewGuid();`, `DateTime CreatedAt { get; set; } = DateTime.UtcNow;`.
- Navigation collections initialized inline (`= new List<UserRole>();`); required-by-EF references use `= null!;`.
- All timestamps are UTC (`DateTime.UtcNow`).

## Error Handling

- **No exceptions for control flow.** Validation and auth failures return result tuples or HTTP results, not thrown exceptions.
- Input validation via FluentValidation: a `sealed class <X>Validator : AbstractValidator<TRequest>` per request (`src/Api/Features/Auth/LoginValidator.cs`), auto-registered with `AddValidatorsFromAssembly(...)`. Endpoints call `validator.ValidateAsync(request)` and return `Results.ValidationProblem(validation.ToDictionary())` on failure.
- `AddProblemDetails()` is registered (`ServiceExtensions.cs`) for RFC 7807 error bodies.
- Auth failures collapse to `Results.Unauthorized()`; user-facing error strings are in Spanish (`"Credenciales inválidas."`).
- Nullability is enforced with `is null` / `is not null` guard checks and null-coalescing fallbacks (`?? "..."`).

## Authentication & Security

- JWT bearer auth configured in `src/Api/Extensions/JwtExtensions.cs` via `JwtOptions` bound from the `Jwt` config section; `JwtTokenService` (singleton) issues tokens.
- Claims use `JwtRegisteredClaimNames.Sub/Email/Jti` plus `ClaimTypes.Role` per role.
- Passwords hashed/verified with `BCrypt.Net.BCrypt`.
- Emails normalized before comparison: `req.Email.Trim().ToLowerInvariant()`.
- Token reads in endpoints: `principal.FindFirstValue(ClaimTypes.NameIdentifier) ?? principal.FindFirstValue("sub")`, then `Guid.TryParse`.

## Logging

- No logging framework calls observed in feature code. Default ASP.NET Core `ILogger` is available but unused at the application level. Add structured logging via injected `ILogger<T>` if needed.

## Comments

- Sparse, used only as block/section separators. No XML doc comments (`///`) anywhere. Code is expected to be self-documenting through naming.

## Module / Composition Design

- Composition is centralized in two extension classes under `src/Api/Extensions/`:
  - `ServiceExtensions.AddApiServices` / `MapApiEndpoints` — service registration and pipeline + endpoint mapping.
  - `JwtExtensions.AddOmedicallJwtAuth` — auth wiring.
- `Program.cs` is minimal top-level statements: build connection string, call the `Add*` extensions, register handlers, `MapApiEndpoints()`, initialize DB, `app.Run()`.
- Pipeline order in `MapApiEndpoints`: OpenAPI (dev only) → CORS → Authentication → Authorization → health checks → feature endpoint maps.
- DB initialization uses `EnsureCreatedAsync()` + `OmedicallSeeder.SeedAsync` (no EF migrations).

## Function Design

- Small, single-purpose. Endpoint lambdas and handler methods stay short; LINQ/EF query chains are formatted one operator per line.
- Extension methods return their builder (`return app;` / `return builder;`) to enable fluent chaining.

---

*Convention analysis: 2026-06-25*
