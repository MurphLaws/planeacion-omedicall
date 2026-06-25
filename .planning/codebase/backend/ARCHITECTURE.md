<!-- refreshed: 2026-06-25 -->
# Architecture

**Analysis Date:** 2026-06-25

## System Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    HTTP Clients (Angular)                    │
│                  POST /api/auth/login, GET ...               │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│              ASP.NET Core Pipeline / Minimal APIs            │
│   CORS → Authentication (JWT) → Authorization → Endpoints    │
│   `src/Api/Program.cs` · `src/Api/Extensions/ServiceExtensions.cs` │
└────────────────────────────┬────────────────────────────────┘
                             │ MapXxxEndpoints()
         ┌───────────────────┼───────────────────┬──────────────────┐
         ▼                   ▼                   ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐
│ Auth slice   │  │ Catalog slice│  │ Providers /  │  │ Content /        │
│ `Features/   │  │ `Features/   │  │ Patients     │  │ Notifications    │
│  Auth`       │  │  Catalog`    │  │ `Features/..`│  │ `Features/..`    │
│ (handler+    │  │ (inline      │  │ (inline      │  │ (inline          │
│  validator)  │  │  endpoints)  │  │  endpoints)  │  │  endpoints)      │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘
       │                 │                 │                   │
       └─────────────────┴────────┬────────┴───────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────┐
│            EF Core 10 — OmedicallDbContext                   │
│   `src/Api/Infrastructure/OmedicallDbContext.cs`             │
│   Domain entities: `src/Api/Domain/*`                        │
└────────────────────────────┬────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│              PostgreSQL 15 (Npgsql provider)                 │
│   Seeded at startup by `OmedicallSeeder`                     │
└─────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| Composition root | Build host, wire DbContext/JWT/handlers, run pipeline | `src/Api/Program.cs` |
| Service registration | OpenAPI, ProblemDetails, health, validators, CORS, endpoint mapping, DB init | `src/Api/Extensions/ServiceExtensions.cs` |
| JWT auth | Token issuance + bearer validation | `src/Api/Extensions/JwtExtensions.cs` |
| Feature slices | Per-feature endpoints + DTOs + (optional) handler/validator | `src/Api/Features/*` |
| Persistence | DbContext, entity mapping, table config | `src/Api/Infrastructure/OmedicallDbContext.cs` |
| Seeding | Idempotent demo data on startup | `src/Api/Infrastructure/OmedicallSeeder.cs` |
| Domain entities | EF-mapped POCOs | `src/Api/Domain/*` |

## Pattern Overview

**Overall:** Vertical Slice Architecture (VSA) over a single .NET 10 monolith using Minimal APIs.

**Key Characteristics:**
- One project, one assembly (`Omedicall.Api`); slices are folders under `Features/`, not separate projects.
- Each slice owns its endpoints and DTOs; cross-cutting persistence is shared through `OmedicallDbContext`.
- Minimal APIs with `Results`/`TypedResults` — no MVC controllers.
- Handlers are used only where logic is non-trivial (Auth/Login); read slices inline the query in the endpoint lambda.

## Layers

**HTTP / Endpoint layer:**
- Purpose: Map routes, run validation, return HTTP results.
- Location: `src/Api/Features/*/*Endpoints.cs`
- Contains: `MapXxxEndpoints` extension methods, inline endpoint lambdas, DTO records.
- Depends on: `OmedicallDbContext`, handlers, validators, `JwtTokenService`.
- Used by: ASP.NET routing via `MapApiEndpoints` (`src/Api/Extensions/ServiceExtensions.cs:43`).

**Application / Handler layer (partial):**
- Purpose: Encapsulate non-trivial use-case logic.
- Location: `src/Api/Features/Auth/LoginHandler.cs` (only slice with a dedicated handler).
- Contains: DI-injected services (`OmedicallDbContext`, `JwtTokenService`).
- Used by: `AuthEndpoints` login lambda.

**Persistence layer:**
- Purpose: Data access and entity-to-table mapping.
- Location: `src/Api/Infrastructure/OmedicallDbContext.cs`, `src/Api/Domain/*`.
- Depends on: Npgsql / PostgreSQL.
- Used by: All slices.

## Data Flow

### Primary Request Path (authenticated read, GET /api/auth/me)

1. Request hits pipeline: CORS → Authentication → Authorization (`src/Api/Extensions/ServiceExtensions.cs:51`).
2. Routed to endpoint lambda; `ClaimsPrincipal` injected (`src/Api/Features/Auth/AuthEndpoints.cs:27`).
3. `sub` claim parsed to `Guid`; user loaded via `OmedicallDbContext` with `Include`/`AsNoTracking` (`AuthEndpoints.cs:33`).
4. Projected to anonymous/DTO response, returned with `Results.Ok` (`AuthEndpoints.cs:41`).

### Login Flow (POST /api/auth/login)

1. `LoginRequest` bound; `IValidator<LoginRequest>` runs (`AuthEndpoints.cs:14`).
2. On valid input, `LoginHandler.HandleAsync` looks up user incl. roles (`LoginHandler.cs:12`).
3. BCrypt verifies password; `JwtTokenService.Create` issues signed JWT (`LoginHandler.cs:16`, `JwtExtensions.cs:19`).
4. Returns `LoginResponse` (token + user DTO) or `Results.Unauthorized()`.

**State Management:**
- Stateless API. Auth state carried in the JWT bearer token (no server session, no refresh-token flow despite `RefreshToken` entity existing).

## Key Abstractions

**Feature slice:**
- Purpose: Self-contained vertical unit of functionality.
- Examples: `src/Api/Features/Auth`, `src/Api/Features/Catalog`, `src/Api/Features/Notifications`.
- Pattern: `static class XxxEndpoints` exposing `MapXxxEndpoints(this IEndpointRouteBuilder)`.

**DTO records:**
- Purpose: Request/response shapes decoupled from domain entities.
- Examples: `LoginRequest`/`LoginResponse` (`Features/Auth/LoginContracts.cs`), `SpecialtyDto`/`LocationDto` (`Features/Catalog/CatalogEndpoints.cs`).
- Pattern: `sealed record` defined within the owning slice.

**JwtTokenService:**
- Purpose: Centralized JWT creation; complements bearer validation config.
- Examples: `src/Api/Extensions/JwtExtensions.cs`.
- Pattern: Singleton bound to `JwtOptions`.

## Entry Points

**Program.cs:**
- Location: `src/Api/Program.cs`
- Triggers: Process start (`dotnet run --project src/Api` or container `ENTRYPOINT`).
- Responsibilities: Configure connection string, register API/JWT services and `LoginHandler`, map endpoints, run `EnsureCreatedAsync` + seeding, run host.

## Architectural Constraints

- **Threading:** Standard ASP.NET Core async request pipeline; no custom threads or background workers.
- **Global state:** `JwtOptions` and `JwtTokenService` registered as singletons; `OmedicallDbContext` is scoped per request.
- **Circular imports:** None; slices depend only on `Infrastructure`/`Extensions`/`Domain`, never on each other.
- **Persistence model:** Single shared database (no database-per-service); `EnsureCreated` is used — there are no EF migrations.
- **Auth secret:** Default JWT key is a hardcoded dev fallback in `JwtExtensions.cs` / `appsettings.json` and must be overridden in production.

## Anti-Patterns

### Inline data access in endpoint lambdas

**What happens:** Read slices (`Catalog`, `Providers`, `Patients`, `Content`, `Notifications`) issue EF queries directly inside the endpoint lambda rather than through a handler.
**Why it's wrong:** Mixing HTTP concerns with query logic makes the logic hard to unit-test in isolation.
**Do this instead:** For non-trivial logic, extract a handler like `src/Api/Features/Auth/LoginHandler.cs` and inject it.

### Tuple return for use-case results

**What happens:** `LoginHandler.HandleAsync` returns `(bool Success, LoginResponse?, string? Error)` (`LoginHandler.cs:9`), while the README references a `Result<T>`/`Error` DDD convention.
**Why it's wrong:** Ad-hoc tuples are inconsistent with the stated convention and lose error typing.
**Do this instead:** Introduce a shared `Result<T>`/`Error` type and return it from handlers.

## Error Handling

**Strategy:** ProblemDetails registered (`ServiceExtensions.cs:22`); validation failures returned via `Results.ValidationProblem`; auth failures via `Results.Unauthorized()`.

**Patterns:**
- FluentValidation guards request DTOs before handler invocation.
- Handlers signal failure via tuple flags rather than exceptions.

## Cross-Cutting Concerns

**Logging:** Default ASP.NET logging from `appsettings.json` (EF Core at Warning).
**Validation:** FluentValidation, auto-registered from the assembly (`ServiceExtensions.cs:25`).
**Authentication:** JWT Bearer via `AddOmedicallJwtAuth`; endpoints opt in with `RequireAuthorization()` / opt out with `AllowAnonymous()`.

---

*Architecture analysis: 2026-06-25*
