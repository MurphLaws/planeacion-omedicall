# Codebase Concerns

**Analysis Date:** 2026-06-25

> Context: This is a deliberately minimal demo/teaching backend (OMEDICALL, .NET 10 monolith, Vertical Slice Architecture). Many concerns below are acceptable for a sandbox/demo but would block any production deployment. They are flagged so future work treats them intentionally.

## Tech Debt

**No database migrations (schema managed via `EnsureCreated`):**
- Issue: Schema is created with `EnsureCreatedAsync()` and never versioned. There is no EF Core migrations history, so any model change requires dropping/recreating the database. No safe path to evolve the schema in any environment with real data.
- Files: `src/Api/Extensions/ServiceExtensions.cs:71`, `src/Api/Infrastructure/OmedicallDbContext.cs`
- Impact: Any field/table change is destructive; cannot promote schema across environments.
- Fix approach: Introduce EF Core migrations (`dotnet ef migrations add InitialCreate`), replace `EnsureCreatedAsync` with `await db.Database.MigrateAsync()` in `InitializeOmedicallDatabaseAsync`.

**Unused `RefreshToken` entity and DbSet:**
- Issue: `RefreshToken` is modeled, mapped (`refresh_tokens` table created), and exposed as a `DbSet`, but never written or read. README states "JWT sin refresh tokens". Dead schema + dead domain code.
- Files: `src/Api/Domain/User.cs:32`, `src/Api/Infrastructure/OmedicallDbContext.cs:11`, `:51`
- Impact: Misleading surface area; suggests a feature that does not exist.
- Fix approach: Either implement refresh-token flow or remove the entity, DbSet, and `User.RefreshTokens` navigation.

**Seeding runs on every application startup:**
- Issue: `InitializeOmedicallDatabaseAsync` runs `EnsureCreated` + `SeedAsync` synchronously during boot. Guarded by `if (await db.Users.AnyAsync()) return;` so it is idempotent, but it couples startup to DB availability and adds boot latency.
- Files: `src/Api/Extensions/ServiceExtensions.cs:67-73`, `src/Api/Infrastructure/OmedicallSeeder.cs:11`
- Impact: App will not start if Postgres is unreachable at boot; seed logic ships in production builds.
- Fix approach: Gate seeding behind `app.Environment.IsDevelopment()` or a config flag; consider a separate seeding command/job.

**Denormalized name/specialty/location fields duplicated on profiles:**
- Issue: `DoctorProfile` stores `PrimarySpecialtyName`, `LocationName`, and `FullName` as copies alongside the FK IDs. Same with `PatientProfile.FullName` duplicating `User.FullName`. No mechanism keeps copies in sync.
- Files: `src/Api/Domain/DoctorProfile.cs`, `src/Api/Domain/PatientProfile.cs`, seeded in `src/Api/Infrastructure/OmedicallSeeder.cs:107-122`
- Impact: Stale data if a specialty/location/user name is ever edited; no write paths exist today, so it is latent.
- Fix approach: Either treat these as intentional read-model denormalization (document it) or project from related entities at query time.

## Known Bugs

**Fragile gender inference in patient seed:**
- Symptoms: Patient `Gender` is guessed from substring checks on the full name (`Contains("ía")`, `"María"`, `"Ana"`, `"Lucía"`). Brittle heuristic that misclassifies many real names.
- Files: `src/Api/Infrastructure/OmedicallSeeder.cs:136`
- Trigger: Any patient whose name does not match the hardcoded substrings defaults to `"M"`.
- Workaround: Demo-only; correct for the 5 seeded patients. Replace with explicit gender data if extended.

**Doctor/patient classification by email substring:**
- Symptoms: Doctors and patients are partitioned by `Email.Contains("dr.")` / `Contains("juan.")` etc., rather than by role. Adding a user whose email contains `"dr."` (e.g. `pedro.x@`... contains `"dr"`? no — but `"andres.castro"` doctor detection relies on the literal `"dr."`/`"dra."` prefix tokens) would misclassify.
- Files: `src/Api/Infrastructure/OmedicallSeeder.cs:100`, `:127`
- Trigger: Extending the seed roster with new emails not matching the hardcoded substrings silently produces no doctor/patient profile.
- Workaround: Keyed off the existing fixed roster; brittle for any extension. Drive off assigned role instead.

## Security Considerations

**Hardcoded JWT signing key committed to source (HIGH):**
- Risk: The HMAC signing key `omedicall-dev-super-secret-key-please-change-1234567890` is the default in code AND committed in `appsettings.json`. Anyone with the repo can forge valid tokens for any user/role (including `admin`).
- Files: `src/Api/Extensions/JwtExtensions.cs:11`, `src/Api/appsettings.json:13`
- Current mitigation: None. Comment says "please-change" but no enforcement.
- Recommendations: Move the key to a secret store / environment variable; fail startup in non-Development if the key equals the default. Do not commit secrets.

**Database credentials committed in source (HIGH):**
- Risk: Postgres connection string with `User Id=omedicall;Password=omedicall` is hardcoded in both `Program.cs` fallback and `appsettings.json`.
- Files: `src/Api/Program.cs:9-10`, `src/Api/appsettings.json:10`
- Current mitigation: None.
- Recommendations: Source connection string from environment/secret manager; remove plaintext password from committed config.

**CORS can be configured to allow any origin (MEDIUM):**
- Risk: When `Cors:AllowedOrigins` is set to `"*"`, the policy calls `AllowAnyOrigin()` while also allowing any header and method. Combined with bearer-token auth this is risky if ever set to `*` in production.
- Files: `src/Api/Extensions/ServiceExtensions.cs:27-38`
- Current mitigation: Defaults to `http://localhost:4200` when unset.
- Recommendations: Disallow `*` in production environments; document that `*` is dev-only.

**MD5 used to derive deterministic GUIDs (LOW):**
- Risk: `DeterministicGuid` uses MD5. Not a security boundary here (only seed ID stability), but MD5 usage can trip security scanners and is a poor habit.
- Files: `src/Api/Infrastructure/OmedicallSeeder.cs:168-173`
- Current mitigation: Only used for deterministic seed IDs, not for any security purpose.
- Recommendations: Use SHA-256 truncated to 16 bytes, or `GuidV5`-style namespacing, to avoid flags.

**No rate limiting or login throttling (MEDIUM):**
- Risk: `/api/auth/login` has no brute-force protection. BCrypt slows guessing but unlimited attempts are allowed.
- Files: `src/Api/Features/Auth/AuthEndpoints.cs:12`
- Current mitigation: BCrypt password hashing only.
- Recommendations: Add ASP.NET rate limiting middleware on auth endpoints.

**No global exception handling / error leakage (LOW):**
- Risk: `AddProblemDetails()` is registered but no exception-handling middleware (`UseExceptionHandler`) is wired. Unhandled exceptions may surface stack traces depending on environment.
- Files: `src/Api/Extensions/ServiceExtensions.cs:22`, `:43-65`
- Current mitigation: ProblemDetails service registered but not used by a handler.
- Recommendations: Add `app.UseExceptionHandler()` and ensure detailed errors are suppressed outside Development.

## Performance Bottlenecks

**Startup blocked on DB seeding:**
- Problem: Boot performs `EnsureCreated` + conditional full seed synchronously before `app.Run()`.
- Files: `src/Api/Program.cs:24`, `src/Api/Extensions/ServiceExtensions.cs:67-73`
- Cause: Database initialization in the startup path.
- Improvement path: Run as a one-time startup task gated by environment; keep request handlers cold-start independent of seed work.

> No query-level performance issues found. All read endpoints use `AsNoTracking()` and project to DTOs via `Select`, avoiding over-fetching. Datasets are tiny (demo seed).

## Fragile Areas

**Seeder ordering and `First()`/`FirstOrDefault()!` assumptions:**
- Files: `src/Api/Infrastructure/OmedicallSeeder.cs:51-52`, `:104-105`, `:127`
- Why fragile: Heavy use of `First(...)` and null-forgiving `!` on `FirstOrDefault` assumes the hardcoded roster/specialty/location arrays stay perfectly aligned. Any edit (rename a specialty, reorder arrays, change an email) can throw at startup or silently skip profiles.
- Safe modification: Change all related arrays together; prefer dictionary lookups keyed by stable identifiers; replace `!` with explicit guards.
- Test coverage: None.

**Claim lookup duplicated across endpoints:**
- Files: `src/Api/Features/Auth/AuthEndpoints.cs:29`, `src/Api/Features/Patients/PatientsEndpoints.cs:15`, `src/Api/Features/Notifications/NotificationsEndpoints.cs:51-55`
- Why fragile: The `NameIdentifier`/`sub` claim extraction is copy-pasted in three places (Notifications has a private helper; the others inline it). Divergent behavior if the JWT claim strategy changes.
- Safe modification: Extract a shared `ClaimsPrincipal` extension (e.g. `principal.GetUserId(out var id)`) and use it everywhere.
- Test coverage: None.

## Scaling Limits

**Single monolith, single Postgres, no caching:**
- Current capacity: Demo-scale; all reads hit Postgres directly each request.
- Limit: Not engineered for load; no caching layer, no read replicas, no pagination on list endpoints (`/api/providers`, `/api/content/articles`, `/api/notifications/me`).
- Scaling path: Add pagination to list endpoints, output caching for catalog/content (static-ish data), and horizontal scaling behind the stateless JWT design (already stateless — good).

## Dependencies at Risk

**Wildcard/floating package versions:**
- Risk: Most packages pin to floating ranges (`10.0.*`, `1.*`, `11.*`) rather than exact versions, and there is no committed lockfile (`packages.lock.json`).
- Impact: Non-reproducible builds; a minor/patch upstream release can change behavior between builds with no source change.
- Migration plan: Enable `RestorePackagesWithLockFile` (commit `packages.lock.json`) and/or pin exact versions for reproducibility.
- Files: `src/Api/Omedicall.Api.csproj:11-18`

**Targets .NET 10 (preview/early-LTS at time of analysis):**
- Risk: `net10.0` with `LangVersion=latest`; tooling/SDK availability and stability depend on the environment having the .NET 10 SDK.
- Impact: Build environments without the matching SDK cannot compile.
- Migration plan: Document required SDK version; pin SDK via `global.json`.
- Files: `src/Api/Omedicall.Api.csproj:4`

## Missing Critical Features

**No write/registration flows:**
- Problem: Entire API is read-only except login and "mark notification read". No user registration, no appointment booking, no profile editing despite a telemedicine domain.
- Blocks: Any real product use; this is a demo surface only.

**No logging beyond default / no observability:**
- Problem: Only default `Logging` config in `appsettings.json`; no structured logging, no request correlation, no metrics, no health-check of the DB dependency (`AddHealthChecks()` has no DB probe).
- Files: `src/Api/appsettings.json:2-7`, `src/Api/Extensions/ServiceExtensions.cs:23`, `:54`
- Blocks: Production diagnosability; `/health` reports healthy even if Postgres is down.

## Test Coverage Gaps

**Zero automated tests in the repository:**
- What's not tested: Everything. No test project, no `*.sln` test entries, no unit or integration tests. README explicitly notes tests are not set up ("sin Testcontainers/Docker").
- Files: entire `src/` tree; no test project exists.
- Risk: Auth logic, seeder integrity, claim parsing, and validation are unverified. The fragile seeder and duplicated claim-extraction code are exactly the spots most likely to regress unnoticed.
- Priority: High — at minimum add unit tests for `LoginHandler`, `LoginValidator`, and the claim-extraction helper, plus an in-memory or Testcontainers integration test for the seed + endpoints.

---

*Concerns audit: 2026-06-25*
