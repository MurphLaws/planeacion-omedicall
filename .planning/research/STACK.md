# Technology Stack Additions for Sprint 1

**Project:** OmedicAll  
**Researched:** 2026-06-25  
**Scope:** Stack additions to support self-service registration (patient + doctor), email verification, password reset, and extended search/filtering

## Executive Summary

Sprint 1 requires three stack additions to the existing (.NET 10 + Angular 21) system:

1. **Email delivery** — FluentEmail 3.x with SendGrid API for transactional email (verification + password reset)
2. **Token generation** — ASP.NET Core DataProtectionTokenProvider (built-in, requires NO new package) for secure, time-bound email confirmation and password reset tokens
3. **Angular forms** — Reactive Forms with `FormGroup` + `Validators` (built-in Angular 21 package); do NOT adopt Signal Forms yet (experimental in 21, becoming stable in v22)

These additions integrate seamlessly with the existing architecture (Vertical Slices on backend, standalone components on frontend) and leverage .NET 10 + EF Core 10's native capabilities.

---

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

```bash
dotnet add package FluentEmail --version 3.5.1
dotnet add package FluentEmail.SendGrid --version 3.5.1
dotnet add package FluentEmail.Razor --version 3.5.1
```

#### Configuration Pattern

**Program.cs:**
```csharp
// Read SendGrid API key from environment (secrets in dev, env var in prod)
var sendGridKey = builder.Configuration["SendGrid:ApiKey"];

services
    .AddFluentEmail("noreply@omedicall.co")
    .AddRazorRenderer()
    .AddSendGridSender(sendGridKey);
```

**appsettings.Development.json:**
```json
{
  "SendGrid": {
    "ApiKey": "[set via 'dotnet user-secrets set' — never commit]"
  }
}
```

**For local testing without SendGrid,** use SMTP sender instead:
```csharp
services
    .AddFluentEmail("noreply@omedicall.co")
    .AddRazorRenderer()
    .AddSmtpSender("localhost", 1025); // e.g., MailHog for local SMTP testing
```

#### Usage in Feature Slice

Example: `Features/Auth/RegisterEndpoints.cs`
```csharp
public async Task<IResult> HandleAsync(
    IFluentEmail emailService,
    OmedicallDbContext db,
    RegisterPatientRequest request,
    CancellationToken ct)
{
    var token = // token generation (see below)
    
    var confirmUrl = $"{environment.BaseUrl}/verify-email?token={token}&userId={user.Id}";
    
    await emailService
        .To(request.Email)
        .Subject("Confirma tu correo en OmedicAll")
        .UsingTemplate("ConfirmEmail", new { UserName = request.FullName, ConfirmUrl = confirmUrl })
        .SendAsync(ct);
    
    return Results.Ok();
}
```

**Implication for EnsureCreated:**  
FluentEmail is a service, not a data layer — no schema changes. Safe to add without migration concerns.

---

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

```csharp
// Add Identity (required for token provider)
builder.Services.AddDefaultIdentity<IdentityUser>(options =>
{
    options.SignIn.RequireConfirmedEmail = true;
    options.Tokens.EmailConfirmationTokenProvider = "Default";
    options.Tokens.PasswordResetTokenProvider = "Default";
})
.AddEntityFrameworkStores<OmedicallDbContext>();

// Configure token lifetime
builder.Services.Configure<DataProtectionTokenProviderOptions>(opts =>
{
    opts.TokenLifespan = TimeSpan.FromHours(24); // email confirmation: 24 hours
});

// For different lifetimes per token type, create custom provider
builder.Services.Configure<EmailConfirmationTokenProviderOptions>(opts =>
{
    opts.TokenLifespan = TimeSpan.FromHours(24); // longer for email confirm
});

builder.Services.AddTransient<CustomEmailConfirmationTokenProvider<IdentityUser>>();
```

#### Usage in Handler

```csharp
public class RegisterPatientHandler
{
    private readonly UserManager<IdentityUser> _userManager;
    private readonly OmedicallDbContext _db;

    public async Task<(bool Success, RegisterResponse Response, string Error)> HandleAsync(
        RegisterPatientRequest request, CancellationToken ct)
    {
        var user = new IdentityUser
        {
            UserName = request.Email,
            Email = request.Email,
            EmailConfirmed = false
        };

        var result = await _userManager.CreateAsync(user, request.Password);
        if (!result.Succeeded)
            return (false, null, "Registration failed");

        // Generate email confirmation token
        var token = await _userManager.GenerateEmailConfirmationTokenAsync(user);
        // Encode for URL safety
        var encodedToken = WebEncoders.Base64UrlEncode(Encoding.UTF8.GetBytes(token));

        // Store in database (Identity does this automatically)
        await _userManager.SetAuthenticationTokenAsync(
            user, "Default", "EmailConfirmationToken", token);

        return (true, new RegisterResponse { UserId = user.Id }, null);
    }
}
```

#### Email Confirmation Endpoint

```csharp
[HttpPost("confirm-email")]
[AllowAnonymous]
public async Task<IResult> ConfirmEmailAsync(
    [FromBody] ConfirmEmailRequest request,
    UserManager<IdentityUser> userManager,
    CancellationToken ct)
{
    var user = await userManager.FindByIdAsync(request.UserId);
    if (user == null)
        return Results.NotFound("User not found");

    var decodedToken = Encoding.UTF8.GetString(
        WebEncoders.Base64UrlDecode(request.Token));

    var result = await userManager.ConfirmEmailAsync(user, decodedToken);
    
    return result.Succeeded
        ? Results.Ok("Email confirmed")
        : Results.BadRequest("Invalid or expired token");
}
```

**Implication for EnsureCreated:**  
Identity tables (AspNetUsers, AspNetUserTokens) must be seeded by `EnsureCreated`. Add to `OmedicallDbContext.OnModelCreating()`:
```csharp
modelBuilder.Entity<IdentityUser>().ToTable("AspNetUsers");
modelBuilder.Entity<IdentityUserToken<string>>().ToTable("AspNetUserTokens");
modelBuilder.Entity<IdentityRole>().ToTable("AspNetRoles");
modelBuilder.Entity<IdentityUserRole<string>>().ToTable("AspNetUserRoles");
```

---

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

No installation required — already in Angular 21.

#### Registration Form Component Pattern

**patient-register.ts:**
```typescript
import { Component, inject } from '@angular/core';
import { ReactiveFormsModule, FormGroup, FormControl, Validators } from '@angular/forms';
import { HttpClient } from '@angular/common/http';
import { Router } from '@angular/router';

@Component({
  selector: 'app-patient-register',
  imports: [ReactiveFormsModule, CommonModule],
  template: `
    <form [formGroup]="registerForm" (ngSubmit)="onSubmit()">
      <div>
        <label for="email">Email</label>
        <input
          id="email"
          type="email"
          formControlName="email"
          placeholder="tu@email.com"
        />
        @if (registerForm.get('email')?.hasError('required') && registerForm.get('email')?.touched) {
          <span class="error">Email is required</span>
        }
        @if (registerForm.get('email')?.hasError('email') && registerForm.get('email')?.touched) {
          <span class="error">Invalid email format</span>
        }
      </div>

      <div>
        <label for="password">Password</label>
        <input
          id="password"
          type="password"
          formControlName="password"
          placeholder="Min 8 characters"
        />
        @if (registerForm.get('password')?.hasError('required') && registerForm.get('password')?.touched) {
          <span class="error">Password is required</span>
        }
        @if (registerForm.get('password')?.hasError('minlength') && registerForm.get('password')?.touched) {
          <span class="error">Password must be at least 8 characters</span>
        }
      </div>

      <div>
        <label for="confirmPassword">Confirm Password</label>
        <input
          id="confirmPassword"
          type="password"
          formControlName="confirmPassword"
          placeholder="Repeat password"
        />
        @if (registerForm.hasError('passwordMismatch') && registerForm.get('confirmPassword')?.touched) {
          <span class="error">Passwords do not match</span>
        }
      </div>

      <button type="submit" [disabled]="registerForm.invalid || isLoading()">
        @if (isLoading()) {
          Registering...
        } @else {
          Register
        }
      </button>
    </form>
  `,
  styles: [`
    .error { color: red; font-size: 0.875rem; }
  `]
})
export class PatientRegisterComponent {
  private http = inject(HttpClient);
  private router = inject(Router);
  
  isLoading = signal(false);

  registerForm = new FormGroup(
    {
      email: new FormControl('', [Validators.required, Validators.email]),
      password: new FormControl('', [Validators.required, Validators.minLength(8)]),
      confirmPassword: new FormControl('', [Validators.required]),
    },
    { validators: this.passwordMatchValidator }
  );

  private passwordMatchValidator(group: FormGroup): ValidationErrors | null {
    const password = group.get('password')?.value;
    const confirmPassword = group.get('confirmPassword')?.value;
    return password === confirmPassword ? null : { passwordMismatch: true };
  }

  onSubmit() {
    if (!this.registerForm.valid) return;

    this.isLoading.set(true);
    const { email, password } = this.registerForm.getRawValue();

    this.http.post('/api/auth/register/patient', { email, password })
      .subscribe({
        next: (response) => {
          // Redirect to email verification page
          this.router.navigate(['/verify-email'], {
            queryParams: { email }
          });
        },
        error: (err) => {
          // Display server-side validation errors
          this.registerForm.setErrors({ serverError: err.error.message });
          this.isLoading.set(false);
        }
      });
  }
}
```

#### Custom Async Validator for Email Uniqueness

```typescript
export function emailUniqueValidator(http: HttpClient): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) return of(null);

    return http.post<{ exists: boolean }>('/api/auth/check-email', { email: control.value })
      .pipe(
        map(response => response.exists ? { emailTaken: true } : null),
        catchError(() => of(null))
      );
  };
}

// Usage in form:
registerForm = new FormGroup({
  email: new FormControl('', 
    [Validators.required, Validators.email],
    [emailUniqueValidator(http)]
  ),
  // ...
});
```

**Implication for existing codebase:**  
Login component (existing) uses `FormGroup` with basic validation. Extend this pattern to registration (CU-01, CU-02) and profile (CU-03) forms.

---

## Complete Installation Commands

### Backend
```bash
# Email delivery
dotnet add package FluentEmail --version 3.5.1
dotnet add package FluentEmail.SendGrid --version 3.5.1
dotnet add package FluentEmail.Razor --version 3.5.1

# No new packages for token generation (DataProtectionTokenProvider is built-in)
```

### Frontend
```bash
# No new packages — @angular/forms is already in Angular 21
```

---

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

---

## Confidence Assessment

| Area | Level | Notes |
|------|-------|-------|
| Email delivery (FluentEmail + SendGrid) | HIGH | Context7-verified; widely adopted in .NET ecosystem; SendGrid is industry standard; active maintenance |
| Token generation (DataProtectionTokenProvider) | HIGH | Built-in to .NET 10; official Microsoft guidance in ASP.NET Core docs; proven pattern for decades |
| Reactive Forms validation | HIGH | Official Angular documentation; built-in to v21; no external dependencies; proven in existing codebase (Login already uses FormGroup) |

---

## Key Decisions for Sprint 1

1. **Email Provider**: Use SendGrid API in production (reliability, deliverability); support local SMTP (MailHog) for development to avoid SendGrid costs/throttling during development
2. **Token Storage**: Use ASP.NET Core Identity UserTokens table (AspNetUserTokens) — avoid custom token tables
3. **Form Validation**: Use `FormGroup` + `Validators` (stable); do not migrate to Signal Forms until v22 is stable and project upgrades
4. **Password Reset**: Same token infrastructure (DataProtectionTokenProvider) as email confirmation; reuse endpoint pattern

---

## Implementation Order (Proposed)

1. **Backend Setup** (Day 1–2)
   - Add FluentEmail packages
   - Add Identity tables to DbContext + EnsureCreated
   - Create `Features/Auth/RegisterPatientHandler` and `RegisterPatientEndpoints`
   - Implement `ConfirmEmailEndpoints`

2. **Email Sending** (Day 2–3)
   - Configure FluentEmail in Program.cs
   - Create Razor template for email confirmation (`ConfirmEmail.cshtml`)
   - Test with local MailHog

3. **Frontend Registration** (Day 3–5)
   - Create `PatientRegisterComponent` with `FormGroup` + validators
   - Create `VerifyEmailComponent` (email confirmation UI)
   - Integrate with AuthStore (login after confirmation)

4. **Doctor Registration + Admin Approval** (Day 5–7)
   - Duplicate registration flow for doctor (different roles, approval state)
   - Create `AdminApproveDoctorComponent` for admin workflow
   - Password reset endpoint (reuses token infrastructure)

---

## Gotchas & Mitigation

### EnsureCreated + Identity Tables
**Issue:** Identity tables not auto-scaffolded by EnsureCreated if DbContext doesn't inherit from IdentityDbContext.  
**Mitigation:** Explicitly call `modelBuilder.Entity<IdentityUser|IdentityRole|...>()` in `OnModelCreating()`.

### SendGrid API Key in Development
**Issue:** Committing API keys to git.  
**Mitigation:** Use `dotnet user-secrets set "SendGrid:ApiKey" "<key>"` — never add to appsettings.json.

### Token URL Encoding
**Issue:** Tokens contain `/` or `+` which break URL routing.  
**Mitigation:** Use `WebEncoders.Base64UrlEncode()` before passing token to client; decode with `Base64UrlDecode()` on confirmation endpoint.

### Password Reset Phishing
**Issue:** Links in emails are sensitive; must be HTTPS-only in production.  
**Mitigation:** Include full HTTPS URL in email template; validate origin on confirmation endpoint; log confirmations for audit.

---

## Production Checklist

Before deploying to production:

- [ ] SendGrid API key in environment variables (Railway/Azure config), never hardcoded
- [ ] HTTPS enforced on password reset / email confirmation endpoints
- [ ] Rate limiting on email send endpoints (prevent spam/enumeration)
- [ ] Token expiry tested (confirm links fail after 24h)
- [ ] Email templates tested on multiple clients (Gmail, Outlook, mobile)
- [ ] Database backup strategy for AspNetUserTokens table
- [ ] Monitoring/alerting on email delivery failures (SendGrid webhook)
- [ ] User privacy: PII in email body logged/audited only if necessary

---

## Sources

**Email & .NET 10 Best Practices:**
- [Email Confirmation with ASP.NET Core Identity - Code Maze](https://code-maze.com/email-confirmation-aspnet-core-identity/)
- [Account Confirmation & Password Recovery - ASP.NET Identity (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/accconfirm?view=aspnetcore-10.0)
- [Secure Password Reset: Tokens, Expiry, and System Design Best Practices - Medium](https://vjnvisakh.medium.com/secure-password-reset-tokens-expiry-and-system-design-best-practices-337c6161af5a)
- [FluentEmail GitHub](https://github.com/lukencode/fluentemail)
- [Sending Email With FluentEmail in .NET - Code Maze](https://code-maze.com/dotnet-sending-email-with-fluentemail/)

**Angular 21 Forms:**
- [Validate form input • Angular](https://angular.dev/guide/forms/form-validation)
- [Angular Signal Forms vs Reactive Forms: an honest analysis - Medium](https://medium.com/@pavel-iakupov/angular-signal-forms-vs-reactive-forms-an-honest-analysis-a94dad62c811)
- [Signal Forms: Angular's best quality of life update in years - LogRocket Blog](https://blog.logrocket.com/angular-signal-forms/)
- [Angular Signal Forms vs Reactive Forms — Which Should You Use in 2026? - Medium](https://medium.com/@Angular_With_Awais/angular-signal-forms-vs-reactive-forms-which-should-you-use-in-2026-8ea7e79198e4)
- [Validators • Angular](https://angular.dev/api/forms/Validators)

---

*Stack research: 2026-06-25*
