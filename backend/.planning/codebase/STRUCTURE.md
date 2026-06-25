# Codebase Structure

**Analysis Date:** 2026-06-25

## Directory Layout

```
backend/
├── omedicall-backend.sln       # Solution referencing the single API project
├── Dockerfile                  # Multi-stage .NET 10 build → aspnet runtime (port 8080)
├── .dockerignore
├── README.md                   # Stack, architecture, endpoints, conventions
└── src/
    └── Api/                    # Omedicall.Api — the entire monolith
        ├── Program.cs          # Composition root / entry point
        ├── Omedicall.Api.csproj
        ├── global.json
        ├── appsettings.json    # Connection string, JWT, logging
        ├── Domain/             # EF-mapped POCO entities
        ├── Infrastructure/     # DbContext + seeder
        ├── Extensions/         # Service registration + JWT config
        └── Features/           # Vertical slices
            ├── Auth/
            ├── Catalog/
            ├── Content/
            ├── Notifications/
            ├── Patients/
            └── Providers/
```

## Directory Purposes

**`src/Api/Domain/`:**
- Purpose: Persistence-mapped domain entities (POCOs).
- Contains: `User.cs` (User, Role, UserRole, RefreshToken), `Specialty.cs`, `DoctorProfile.cs`, `PatientProfile.cs`, `Article.cs`, `Notification.cs`.
- Key files: `src/Api/Domain/User.cs`

**`src/Api/Infrastructure/`:**
- Purpose: Data access and startup data seeding.
- Contains: `OmedicallDbContext.cs` (DbSets + `OnModelCreating` table/index config), `OmedicallSeeder.cs` (idempotent demo data).
- Key files: `src/Api/Infrastructure/OmedicallDbContext.cs`

**`src/Api/Extensions/`:**
- Purpose: Host configuration via extension methods.
- Contains: `ServiceExtensions.cs` (services, CORS, endpoint mapping, DB init), `JwtExtensions.cs` (`JwtOptions`, `JwtTokenService`, bearer config).
- Key files: `src/Api/Extensions/ServiceExtensions.cs`

**`src/Api/Features/`:**
- Purpose: One folder per vertical slice.
- Contains: Per-slice `*Endpoints.cs`, plus contracts/handlers/validators where needed (only Auth has all three).
- Key files: `src/Api/Features/Auth/AuthEndpoints.cs`, `src/Api/Features/Catalog/CatalogEndpoints.cs`

## Key File Locations

**Entry Points:**
- `src/Api/Program.cs`: Builds and runs the host; wires DbContext, JWT, `LoginHandler`, endpoints, DB init.

**Configuration:**
- `src/Api/appsettings.json`: Postgres connection string, JWT options, logging.
- `src/Api/Omedicall.Api.csproj`: net10.0, package references.
- `src/Api/global.json`: SDK pinning.
- `Dockerfile`: Container build/run (ASPNETCORE_URLS port 8080).

**Core Logic:**
- `src/Api/Features/Auth/LoginHandler.cs`: Only dedicated use-case handler.
- `src/Api/Extensions/ServiceExtensions.cs`: Central pipeline + endpoint wiring.

**Testing:**
- None present. README notes EF Core `InMemory` as the suggested approach if formal tests are added.

## Naming Conventions

**Files:**
- Endpoints: `<Feature>Endpoints.cs` (e.g., `CatalogEndpoints.cs`).
- Contracts: `<Feature>Contracts.cs` or DTO records inline in the endpoints file.
- Handlers/Validators: `<UseCase>Handler.cs`, `<UseCase>Validator.cs` (e.g., `LoginHandler.cs`, `LoginValidator.cs`).
- Infrastructure prefixed with `Omedicall` (`OmedicallDbContext.cs`, `OmedicallSeeder.cs`).

**Types:**
- DTOs: `sealed record` (e.g., `LoginRequest`, `SpecialtyDto`).
- Entities: `sealed class` POCOs in `Domain/`.
- Endpoint classes: `static class` exposing `MapXxxEndpoints` extension methods.

**Namespaces:**
- Mirror folders: `Omedicall.Api.Features.Auth`, `Omedicall.Api.Infrastructure`, `Omedicall.Api.Domain`, `Omedicall.Api.Extensions`.

**Database:**
- Table names: snake_case via `ToTable("...")` (e.g., `users`, `doctor_profiles`).

## Where to Add New Code

**New Feature (vertical slice):**
- Create `src/Api/Features/<Feature>/<Feature>Endpoints.cs` with a `static class` and `MapXxxEndpoints(this IEndpointRouteBuilder)`.
- Register it in `MapApiEndpoints` (`src/Api/Extensions/ServiceExtensions.cs:57`).
- Place DTOs as `sealed record`s in the endpoints file or a `<Feature>Contracts.cs`.
- For non-trivial logic, add a handler (pattern: `Features/Auth/LoginHandler.cs`) and register it in `Program.cs`.

**New Entity / persistence:**
- Add POCO under `src/Api/Domain/`.
- Add `DbSet<>` and `OnModelCreating` config in `src/Api/Infrastructure/OmedicallDbContext.cs`.
- Seed demo data in `src/Api/Infrastructure/OmedicallSeeder.cs` (keep idempotent / deterministic GUIDs).

**Validation:**
- Add `<UseCase>Validator : AbstractValidator<TRequest>` in the slice; auto-registered via assembly scan.

**Utilities / cross-cutting:**
- Host wiring goes in `src/Api/Extensions/`.

## Special Directories

**`bin/`, `obj/`:**
- Purpose: Build artifacts. Generated: Yes. Committed: No (`src/Api/.gitignore`).

**`.planning/`:**
- Purpose: GSD planning + codebase mapping documents. Generated: Yes (this doc set). Committed: Per project policy.

---

*Structure analysis: 2026-06-25*
