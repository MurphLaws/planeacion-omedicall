# External Integrations

**Analysis Date:** 2026-06-25

## APIs & External Services

**Outbound third-party services:**
- None detected. This monolith makes no calls to external APIs, SDKs, or cloud services. All data is self-contained in PostgreSQL and seeded locally.

**API documentation tooling (internal):**
- OpenAPI document via `Microsoft.AspNetCore.OpenApi`, mapped at `/openapi` in development.
- Scalar UI at `/scalar` in development (`src/Api/Extensions/ServiceExtensions.cs`).

## Data Storage

**Databases:**
- PostgreSQL (Postgres 15 / pgvector per README, though pgvector not used in code)
  - Connection: `ConnectionStrings:Postgres` (`src/Api/appsettings.json`, default in `src/Api/Program.cs`)
  - Client: EF Core 10 via Npgsql (`UseNpgsql`, `src/Api/Infrastructure/OmedicallDbContext.cs`)
  - Schema: created at startup with `EnsureCreatedAsync` (no migrations); tables `users`, `roles`, `user_roles`, `refresh_tokens`, `specialties`, `locations`, `doctor_profiles`, `doctor_specialties`, `patient_profiles`, `articles`, `notifications`.

**File Storage:**
- Local filesystem only; no blob/object storage integration.

**Caching:**
- None.

## Authentication & Identity

**Auth Provider:**
- Custom JWT (self-issued), no external identity provider.
  - Token issuance: `JwtTokenService` (`src/Api/Extensions/JwtExtensions.cs`), HMAC-SHA256 signed.
  - Validation: `AddJwtBearer` with issuer/audience/lifetime validation, 1-minute clock skew.
  - Claims: `sub` (user id), `email`, `jti`, plus role claims.
  - Password verification: BCrypt (`src/Api/Features/Auth/LoginHandler.cs`).
  - Config keys: `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience`, `Jwt:ExpiryMinutes` (`src/Api/appsettings.json`).
  - Login endpoint: `POST /api/auth/login`; current user: `GET /api/auth/me`.
  - Note: `refresh_tokens` table exists but README states no refresh-token flow is implemented (simple expiry).

## Monitoring & Observability

**Error Tracking:**
- None. ASP.NET Core `ProblemDetails` is enabled for standardized error responses (`src/Api/Extensions/ServiceExtensions.cs`), but no external error-tracking service.

**Logs:**
- Default ASP.NET Core logging to console. Levels in `src/Api/appsettings.json` (`Microsoft.EntityFrameworkCore` set to Warning).

**Health Checks:**
- ASP.NET Core health checks mapped at `/health` (`src/Api/Extensions/ServiceExtensions.cs`).

## CI/CD & Deployment

**Hosting:**
- Container target via `Dockerfile` (multi-stage, .NET 10 SDK → aspnet runtime, port 8080). Platform-agnostic; supports `$PORT`-style hosts via `ASPNETCORE_URLS`.

**CI Pipeline:**
- None detected (no `.github/workflows`, no CI config files).

## Environment Configuration

**Required configuration:**
- `ConnectionStrings:Postgres` - PostgreSQL connection string.
- `Jwt:Key` / `Jwt:Issuer` / `Jwt:Audience` / `Jwt:ExpiryMinutes` - JWT signing/validation.
- `Cors:AllowedOrigins` - optional CORS allow-list (comma-separated, `*`, or defaults to `http://localhost:4200` for the Angular frontend).
- `ASPNETCORE_URLS` - optional listen address override (set in `Dockerfile`).

**Secrets location:**
- Committed defaults in `src/Api/appsettings.json` (dev JWT key and DB password are placeholders intended to be overridden via environment variables in deployment). No `.env` file present.

## Webhooks & Callbacks

**Incoming:**
- None.

**Outgoing:**
- None.

## Cross-Origin (CORS)

- Policy `AllowAngularApp` allows any header/method; origins driven by `Cors:AllowedOrigins` (`src/Api/Extensions/ServiceExtensions.cs`). Indicates an intended Angular SPA frontend consumer (default `http://localhost:4200`).

---

*Integration audit: 2026-06-25*
