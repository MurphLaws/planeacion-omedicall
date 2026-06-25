<!-- GSD:project-start source:PROJECT.md -->
## Project

**OmedicAll**

OmedicAll es una plataforma web que conecta pacientes con médicos y prestadores de salud a través de un directorio buscable. Hoy permite explorar especialidades, médicos y sedes, leer un blog y autenticarse; este milestone (Sprint 1) agrega el ciclo de incorporación real de usuarios: registro de pacientes y médicos, perfil de salud del paciente, y una experiencia de búsqueda y perfil de médico mucho más completa.

**Core Value:** Un paciente puede encontrar al médico adecuado —filtrando por lo que le importa y viendo un perfil confiable— y registrarse para empezar a usar la plataforma. Si todo lo demás falla, esto debe funcionar.

### Constraints

- **Tech stack**: Backend .NET 10 / EF Core 10 / PostgreSQL; Frontend Angular 21 standalone + NgRx Signals + httpResource — el trabajo nuevo debe seguir los patrones existentes (Vertical Slices en backend, componentes standalone con signals en frontend)
- **Persistencia**: El backend usa hoy `EnsureCreated` (sin migraciones EF). S1 incluye migrar a EF Core Migrations como base, ya que `EnsureCreated` no soporta la evolución de esquema necesaria para las nuevas entidades
- **Cumplimiento (Colombia)**: Los médicos deben estar inscritos en el ReTHUS (Registro Único Nacional del Talento Humano en Salud, Ley 1164 de 2007). El registro debe capturar el documento/número de registro profesional y el admin lo verifica antes de aprobar
- **Dependencias**: La verificación por email y la recuperación de contraseña requieren integrar un servicio/proveedor de correo, que hoy no existe en el stack
- **Aprobación de médicos**: Por contexto de salud, los médicos no son visibles hasta ser aprobados por un admin — la visibilidad en el directorio depende del estado de aprobación
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Executive Summary
## Backend Stack Additions
### 1. Email Sending — FluentEmail 3.x
| Dimension | Value |
|-----------|-------|
| **Library** | `FluentEmail` |
| **Version** | `3.5.1` or higher (latest 3.x) |
| **Provider** | SendGrid API (production) / SMTP (development/testing) |
| **Why** | Industry-standard, actively maintained; supports multiple transports (SMTP, SendGrid, MailGun, etc.); Razor template support for email body design |
| **Alternative** | MailKit (lower-level, more control; requires manual message assembly) or SendGrid SDK directly (no abstraction, vendor-locked) |
| **Anti-pattern** | Using SmtpClient (deprecated, insecure, no modern auth) or storing plaintext SMTP passwords in appsettings.json |
#### Installation
#### Configuration Pattern
#### Usage in Feature Slice
### 2. Token Generation — ASP.NET Core DataProtectionTokenProvider
| Dimension | Value |
|-----------|-------|
| **Framework** | Microsoft.AspNetCore.Identity (built-in) |
| **API** | `DataProtectionTokenProvider<TUser>` + `DataProtectionTokenProviderOptions` |
| **Version** | Included in .NET 10 SDK (no separate NuGet needed) |
| **Why** | Purpose-built for email confirmation + password reset tokens; cryptographically secure; time-bound by default; no database storage of secrets (only hashed tokens in UserTokens table) |
| **Alternative** | Custom token generator with `System.Security.Cryptography.RandomNumberGenerator` (lower-level, more complex, no built-in validation) |
| **Anti-pattern** | Storing plaintext tokens in DB; using short non-random tokens; no expiry mechanism; generating tokens from user IDs or emails (guessable) |
#### Setup in Program.cs
#### Usage in Handler
#### Email Confirmation Endpoint
## Frontend Stack Additions
### Angular 21 Reactive Forms for Registration
| Dimension | Value |
|-----------|-------|
| **Framework** | `@angular/forms` (built-in, v21.0.0) |
| **API** | `ReactiveFormsModule`, `FormGroup`, `FormControl`, `Validators` |
| **Why** | Type-safe, testable, fully declarative; aligns with OmedicAll's standalone component architecture; built-in async validators for server-side checks (e.g., email uniqueness) |
| **Do NOT use** | Template-driven forms (simpler but less flexible); Signal Forms (experimental in v21, stable in v22 — wait for v22 if starting new project) |
| **Anti-pattern** | Mixing template-driven and reactive forms in same component; storing validation logic in template (if/else chains); no real-time validation feedback |
#### Installation
#### Registration Form Component Pattern
#### Custom Async Validator for Email Uniqueness
## Complete Installation Commands
### Backend
# Email delivery
# No new packages for token generation (DataProtectionTokenProvider is built-in)
### Frontend
# No new packages — @angular/forms is already in Angular 21
## Alternatives Considered
### Email Delivery
| Option | Reason Not Chosen |
|--------|-------------------|
| **MailKit (direct)** | Lower-level SMTP library; requires manual message assembly and MIME handling; more complex for template rendering |
| **SendGrid SDK directly** | Vendor lock-in; no abstraction layer; harder to switch providers later |
| **AWS SES + Simple Email Service SDK** | Requires AWS account; more operational overhead; SendGrid API simpler to configure |
### Token Generation
| Option | Reason Not Chosen |
|--------|-------------------|
| **Custom RandomNumberGenerator** | No built-in expiry, validation, or secure comparison; requires manual database storage and lookup logic |
| **Guid tokens** | Insufficient entropy; not cryptographically suitable for security-critical operations like email confirmation |
### Angular Forms
| Option | Reason Not Chosen |
|--------|-------------------|
| **Template-Driven Forms** | Less type-safe; harder to unit-test; mixing validation logic into HTML templates |
| **Signal Forms** | Experimental in v21 (may change API); stable release expected v22+; risk of breaking changes mid-Sprint 1; Reactive Forms proven and stable |
## Confidence Assessment
| Area | Level | Notes |
|------|-------|-------|
| Email delivery (FluentEmail + SendGrid) | HIGH | Context7-verified; widely adopted in .NET ecosystem; SendGrid is industry standard; active maintenance |
| Token generation (DataProtectionTokenProvider) | HIGH | Built-in to .NET 10; official Microsoft guidance in ASP.NET Core docs; proven pattern for decades |
| Reactive Forms validation | HIGH | Official Angular documentation; built-in to v21; no external dependencies; proven in existing codebase (Login already uses FormGroup) |
## Key Decisions for Sprint 1
## Implementation Order (Proposed)
## Gotchas & Mitigation
### EnsureCreated + Identity Tables
### SendGrid API Key in Development
### Token URL Encoding
### Password Reset Phishing
## Production Checklist
- [ ] SendGrid API key in environment variables (Railway/Azure config), never hardcoded
- [ ] HTTPS enforced on password reset / email confirmation endpoints
- [ ] Rate limiting on email send endpoints (prevent spam/enumeration)
- [ ] Token expiry tested (confirm links fail after 24h)
- [ ] Email templates tested on multiple clients (Gmail, Outlook, mobile)
- [ ] Database backup strategy for AspNetUserTokens table
- [ ] Monitoring/alerting on email delivery failures (SendGrid webhook)
- [ ] User privacy: PII in email body logged/audited only if necessary
## Sources
- [Email Confirmation with ASP.NET Core Identity - Code Maze](https://code-maze.com/email-confirmation-aspnet-core-identity/)
- [Account Confirmation & Password Recovery - ASP.NET Identity (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/accconfirm?view=aspnetcore-10.0)
- [Secure Password Reset: Tokens, Expiry, and System Design Best Practices - Medium](https://vjnvisakh.medium.com/secure-password-reset-tokens-expiry-and-system-design-best-practices-337c6161af5a)
- [FluentEmail GitHub](https://github.com/lukencode/fluentemail)
- [Sending Email With FluentEmail in .NET - Code Maze](https://code-maze.com/dotnet-sending-email-with-fluentemail/)
- [Validate form input • Angular](https://angular.dev/guide/forms/form-validation)
- [Angular Signal Forms vs Reactive Forms: an honest analysis - Medium](https://medium.com/@pavel-iakupov/angular-signal-forms-vs-reactive-forms-an-honest-analysis-a94dad62c811)
- [Signal Forms: Angular's best quality of life update in years - LogRocket Blog](https://blog.logrocket.com/angular-signal-forms/)
- [Angular Signal Forms vs Reactive Forms — Which Should You Use in 2026? - Medium](https://medium.com/@Angular_With_Awais/angular-signal-forms-vs-reactive-forms-which-should-you-use-in-2026-8ea7e79198e4)
- [Validators • Angular](https://angular.dev/api/forms/Validators)
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
