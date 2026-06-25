# Technology Stack

**Analysis Date:** 2026-06-25

## Languages

**Primary:**
- C# 14 (`LangVersion=latest`) - All application code under `src/Api/`. Nullable reference types enabled, ImplicitUsings enabled (`src/Api/Omedicall.Api.csproj`).

**Secondary:**
- Not detected (single-language backend).

## Runtime

**Environment:**
- .NET 10 (`net10.0` target framework, `src/Api/Omedicall.Api.csproj`)
- SDK pinned to `10.0.301` with `rollForward: latestMinor` (`src/Api/global.json`)
- ASP.NET Core Web SDK (`Microsoft.NET.Sdk.Web`)

**Package Manager:**
- NuGet (PackageReference style, no `packages.config`)
- Lockfile: missing (no `packages.lock.json`); versions use floating ranges (`10.0.*`, `1.*`, `11.*`)

## Frameworks

**Core:**
- ASP.NET Core (.NET 10) - Web host, Minimal APIs (no MVC Controllers). Entry point `src/Api/Program.cs`.
- Entity Framework Core 10 (`Microsoft.EntityFrameworkCore` `10.0.*`) - ORM. Context `src/Api/Infrastructure/OmedicallDbContext.cs`.

**Testing:**
- Not detected - No test project in `omedicall-backend.sln`; README notes InMemory provider could be added if tests are introduced (`README.md`).

**Build/Dev:**
- `dotnet` CLI - build/run/publish (`dotnet build`, `dotnet run --project src/Api`)
- Docker multi-stage build (`Dockerfile`) using `mcr.microsoft.com/dotnet/sdk:10.0` and `mcr.microsoft.com/dotnet/aspnet:10.0`.

## Key Dependencies

**Critical:**
- `Npgsql.EntityFrameworkCore.PostgreSQL` `10.0.*` - PostgreSQL provider for EF Core. Wired via `UseNpgsql` in `src/Api/Program.cs`.
- `Microsoft.AspNetCore.Authentication.JwtBearer` `10.0.*` - JWT bearer authentication (`src/Api/Extensions/JwtExtensions.cs`).
- `BCrypt.Net-Next` `4.0.3` - Password hashing/verification (`src/Api/Features/Auth/LoginHandler.cs`).
- `FluentValidation.DependencyInjectionExtensions` `11.*` - DTO validation; validators auto-registered from assembly (`src/Api/Extensions/ServiceExtensions.cs`).

**Infrastructure:**
- `Microsoft.AspNetCore.OpenApi` `10.0.*` - Native OpenAPI document generation.
- `Scalar.AspNetCore` `1.*` - Interactive API reference UI at `/scalar` (development only).

## Configuration

**Environment:**
- App settings in `src/Api/appsettings.json` (connection string, JWT options).
- Connection string key: `ConnectionStrings:Postgres` (defaults to localhost in `Program.cs`).
- JWT options bound from `Jwt` section into `JwtOptions` (`src/Api/Extensions/JwtExtensions.cs`).
- CORS origins from `Cors:AllowedOrigins` (comma-separated, `*`, or default `http://localhost:4200`).
- Container override: `ASPNETCORE_URLS` (defaults to `http://+:8080` in `Dockerfile`); README references port 5000 for local `dotnet run`.

**Build:**
- `src/Api/Omedicall.Api.csproj` - dependencies and target framework.
- `src/Api/global.json` - SDK version pin.
- `Dockerfile` / `.dockerignore` - container build.

## Platform Requirements

**Development:**
- .NET 10 SDK installed.
- PostgreSQL running on `localhost:5432` with database/user/password `omedicall` (README "Ejecución").
- Database auto-created on startup via `EnsureCreatedAsync` (no migrations).

**Production:**
- Containerized via `Dockerfile`; runtime image `aspnet:10.0`, listens on port 8080. `$PORT`-style platforms override `ASPNETCORE_URLS`.

---

*Stack analysis: 2026-06-25*
