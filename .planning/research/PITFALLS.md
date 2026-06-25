# Domain Pitfalls: OmedicAll Sprint 1 Registration & Email Verification

**Domain:** Healthcare onboarding with patient/doctor registration, email verification, password reset, sensitive health data storage, and doctor approval workflows.

**Researched:** 2026-06-25

**Stack:** .NET 10 Minimal APIs + EF Core 10 + PostgreSQL (EnsureCreated, no migrations) + Angular 21 + NgRx Signals

**Overall Confidence:** HIGH — sources include official Microsoft docs, OWASP guidance, industry reports, and verified case studies.

---

## Critical Pitfalls

These mistakes cause data loss, security breaches, or architectural rewrites.

### Pitfall 1: Email Verification Tokens Without Expiry or Single-Use Enforcement

**What goes wrong:**
Tokens remain valid indefinitely or can be reused after the user has already verified. An attacker who intercepts or guesses a token can verify their own account repeatedly, or delay verification until conditions change (e.g., bypass doctor approval by using an old token).

**Why it happens:**
- Tokens generated without expiry metadata; no database column tracking `ExpiresAt` or `UsedAt`.
- Token validation only checks "token exists and belongs to this user" without checking `ExpiresAt < now` or `UsedAt IS NOT NULL`.
- No cleanup of expired tokens; database fills with stale tokens over time.

**Consequences:**
- Attackers gain permanent access to leaked tokens.
- Doctor approval state can be bypassed if token-based state changes aren't validated at login.
- Compliance risk (HIPAA-adjacent: uncontrolled access windows).

**Prevention:**
1. Add columns to verification token entity: `ExpiresAt` (DateTime, required), `UsedAt` (DateTime, nullable).
   - Example: `EmailVerificationToken { TokenHash, UserId, Email, ExpiresAt, UsedAt, CreatedAt }`
2. Validate expiry on every verification request:
   ```csharp
   // Before accepting the token
   if (token.ExpiresAt < DateTime.UtcNow)
       return Results.BadRequest("Token has expired");
   if (token.UsedAt.HasValue)
       return Results.BadRequest("Token has already been used");
   ```
3. Atomically mark token as used and email as verified in a single transaction:
   ```csharp
   using var tx = await db.Database.BeginTransactionAsync();
   token.UsedAt = DateTime.UtcNow;
   user.EmailVerified = true;
   await db.SaveChangesAsync();
   await tx.CommitAsync();
   ```
4. Set expiry to a reasonable window (15 minutes for password reset, 24 hours for email verification per OWASP guidance).
5. Remove expired tokens after 7 days to prevent table bloat.

**Detection:**
- Monitor for repeated verification attempts on the same token.
- Alert if token reuse is attempted (logged `UsedAt` is not null but verification is re-requested).
- Track token age; if verification happens > 24 hours after creation, log it.

**Sprint 1 Use Case:**
- **CU-01 (Patient Registration):** Verification token must expire before patient can use account.
- **CU-02 (Doctor Registration):** Token expiry independent of admin approval; token and approval are separate gates.

---

### Pitfall 2: Email Enumeration Leaking User Existence

**What goes wrong:**
API returns different response times or messages for "email exists" vs. "email not found" during registration. Attackers enumerate valid emails in the system and know which doctors are registered before approval.

**Why it happens:**
- Verification logic branches on user lookup: `if (user == null) return "Not found"` vs. implicit timeout waiting for email send.
- Password reset endpoint explicitly returns "User not found" or "Check your email" based on existence.
- No constant-time response for all paths (checking existence takes 1ms, sending email takes 100ms).

**Consequences:**
- Attacker maps all registered doctors before approval, enabling targeted phishing or account takeover attempts.
- Reveals which patient emails are in the system (privacy leak).
- Attackers can detect when a doctor's application is pending approval vs. rejected.

**Prevention:**
1. Return **identical response** for both "email exists" and "email not found":
   ```csharp
   // Always return this, regardless of user lookup result
   return Results.Ok(new { message = "If an account with this email exists, you will receive a verification link." });
   ```
2. Always send email asynchronously (fire-and-forget) **even if user doesn't exist** (sends to a dummy address or logs it).
3. Validate timing is constant across both paths:
   - Both `user found + email sent` and `user not found + dummy email` take ~same time.
   - Use `Thread.Sleep(random delay)` if needed, or offload email to a background queue with predictable latency.
4. **Do not** return different HTTP status codes (200 vs. 404) based on user existence.

**Detection:**
- Load-test registration/password-reset with valid and invalid emails; measure response time variance.
- If response time differs by >50ms, you have enumeration leakage.
- Log failed lookups (enum attacks are scripted; pattern is hundreds of requests in seconds).

**Sprint 1 Use Case:**
- **CU-01 (Patient Registration):** Attacker enumerates patient email addresses.
- **CU-02 (Doctor Registration):** Attacker finds which doctor emails are in the system before approval.
- **Password Reset:** Attacker learns which users have accounts.

---

### Pitfall 3: Doctor Approval Status Leaking into Public Listing Query

**What goes wrong:**
Unapproved doctors are returned by the listing endpoint if the query forgets to filter `WHERE DoctorProfile.IsApproved = true`. Frontend then filters client-side, but an attacker querying the API directly sees all doctors.

**Why it happens:**
- EF Core query doesn't filter by approval state: `db.Users.Where(u => u.DoctorProfile != null).Select(...)`
- Filtering logic written in Angular (frontend) and assumed to work server-side.
- Copy-paste of existing listing endpoint without adding approval check.
- No test coverage; the filter never verified.

**Consequences:**
- Unapproved doctors (including fraudulent applications) are publicly visible.
- Regulatory risk: healthcare directory must not list unapproved providers.
- Trust damage if patient contacts unapproved "doctor."

**Prevention:**
1. **Always filter at database layer, never rely on frontend:**
   ```csharp
   // Correct: Server enforces approval
   var approvedDoctors = db.Users
       .Include(u => u.DoctorProfile)
       .Where(u => u.DoctorProfile != null && u.DoctorProfile.IsApproved)
       .Select(u => new DoctorListDto { ... })
       .ToListAsync();
   ```
2. Add integration test that verifies unapproved doctors do NOT appear:
   ```csharp
   var result = await client.GetAsync("/api/providers?specialty=cardiology");
   var doctors = result.Content.ReadAs<List<DoctorDto>>();
   Assert.All(doctors, d => Assert.True(d.IsApproved, "Unapproved doctor in listing"));
   ```
3. Audit all `List`, `Search`, and `Filter` endpoints for approval-state queries; add the filter to a base method:
   ```csharp
   private IQueryable<User> ApprovedDoctorsOnly(IQueryable<User> q)
       => q.Where(u => u.DoctorProfile.IsApproved);
   ```
4. Use explicit **deny-by-default:** if you're writing a new search endpoint, assume unapproved until you explicitly allow.

**Detection:**
- Query `/api/providers` directly, parse JSON.
- Check if **any** `IsApproved: false` appears in the response.
- If found, this is a critical breach.

**Sprint 1 Use Case:**
- **CU-04 (Search Doctors):** Extended search must exclude unapproved doctors.
- **CU-07 (Doctor Profile):** Publicly viewing doctor profiles must check approval.

---

### Pitfall 4: Password Reset Token Predictability & Brute Force

**What goes wrong:**
Tokens are generated with low entropy (e.g., sequential IDs, timestamp-based, or short random strings). An attacker guesses or brute-forces reset tokens and changes passwords for other users.

**Why it happens:**
- Token generated from `Guid.NewGuid().ToString().Substring(0, 6)` (only 6 characters).
- Token is sequential: `User.Id + timestamp` (attacker sees pattern and predicts next).
- Using BCrypt-hashed password as reset token (predictable if they know the original password).
- No rate limiting on `/api/auth/reset-password` endpoint; attacker can try thousands of tokens per second.

**Consequences:**
- Full account takeover of any patient or doctor.
- Attacker gains access to sensitive health data.
- Regulatory breach (healthcare data compromised).

**Prevention:**
1. Generate tokens with **sufficient entropy** (at least 64 characters, from a cryptographically secure RNG):
   ```csharp
   var token = Convert.ToBase64String(RandomNumberGenerator.GetBytes(32)); // 44 chars base64
   var tokenHash = HashToken(token); // Hash before storage
   await db.PasswordResetTokens.AddAsync(new PasswordResetToken
   {
       TokenHash = tokenHash,
       UserId = user.Id,
       ExpiresAt = DateTime.UtcNow.AddMinutes(15),
       UsedAt = null
   });
   ```
2. Hash tokens before storing (do not store plaintext):
   - Return plaintext token to user (in email link), store SHA256(token) in DB.
   - Lookup by comparing SHA256(provided token) == stored hash.
3. Implement **rate limiting** on reset/verification endpoints (max 5 attempts per email per hour):
   ```csharp
   app.UseRateLimiter(rateLimiterOptions =>
   {
       rateLimiterOptions.AddPolicy("verification", context =>
           RateLimitPartition.GetFixedWindowLimiter(
               partitionKey: context.Request.Query["email"],
               factory: _ => new FixedWindowRateLimiterOptions
               {
                   PermitLimit = 5,
                   Window = TimeSpan.FromHours(1)
               }));
   });
   ```
4. Validate token strength in tests:
   ```csharp
   var token = GenerateResetToken();
   Assert.True(token.Length >= 40, "Token too short");
   Assert.NotEqual(token, GenerateResetToken(), "Token must be random");
   ```

**Detection:**
- Monitor `/api/auth/reset-password` for repeated failures from same IP or email.
- Alert if >5 invalid token submissions in 1 minute.
- Check token generation: Is it at least 40 random characters?

**Sprint 1 Use Case:**
- **Password Reset (infra for CU-01/CU-02):** Reset tokens must be secure and single-use.

---

### Pitfall 5: Race Condition in Email Verification & Account State Change

**What goes wrong:**
Attacker fires rapid concurrent requests using the same verification token before it's marked as used. Multiple requests succeed in the same millisecond window, or changing email + resetting password at the same time routes the reset link to an attacker's email.

**Why it happens:**
- Verification check and mark-as-used are not atomic:
  ```csharp
  // WRONG: Race window between these two operations
  if (token.UsedAt != null) return Error;
  // ... attacker's 2nd request arrives here ...
  token.UsedAt = DateTime.UtcNow;
  await db.SaveChangesAsync();
  ```
- Account state is checked/updated without transaction isolation.
- Email is updated in one endpoint, password reset in another; concurrent requests can interleave.

**Consequences:**
- Single token used by multiple users (verification bypassed).
- Attacker can link account to their email while password reset routes to attacker's address.
- Full account takeover.

**Prevention:**
1. **Make verification atomic** (single SQL transaction with proper isolation):
   ```csharp
   using var tx = await db.Database.BeginTransactionAsync(IsolationLevel.Serializable);
   try
   {
       var token = await db.EmailVerificationTokens
           .FirstOrDefaultAsync(t => t.TokenHash == tokenHash);
       
       if (token == null || token.ExpiresAt < DateTime.UtcNow || token.UsedAt != null)
           throw new InvalidOperationException("Token invalid or already used");
       
       // Atomic update
       var user = await db.Users.FirstAsync(u => u.Id == token.UserId);
       user.EmailVerified = true;
       token.UsedAt = DateTime.UtcNow;
       
       await db.SaveChangesAsync();
       await tx.CommitAsync();
   }
   catch
   {
       await tx.RollbackAsync();
       throw;
   }
   ```
2. Use database-level unique constraint to prevent duplicate verification:
   ```csharp
   // EF Core modeling (Vertical Slice) 
   modelBuilder.Entity<EmailVerificationToken>()
       .HasIndex(t => new { t.UserId, t.UsedAt })
       .IsUnique()
       .HasFilter("\"UsedAt\" IS NOT NULL");
   ```
3. Lock the user record during verification to prevent concurrent email/password changes:
   ```csharp
   var user = await db.Users
       .FirstAsync(u => u.Id == token.UserId); // Obtains lock if transaction is Serializable
   // Now only one request can verify this user concurrently
   ```
4. Test race conditions with parallel requests:
   ```csharp
   var tasks = Enumerable.Range(0, 10)
       .Select(_ => client.PostAsync("/api/auth/verify-email", 
           new StringContent(JsonConvert.SerializeObject(new { token }))))
       .ToList();
   var results = await Task.WhenAll(tasks);
   Assert.Single(results.Where(r => r.IsSuccessStatusCode), 
       "Only one verification should succeed");
   ```

**Detection:**
- Monitor for multiple successful verifications with the same token (log `UsedAt` updates).
- Alert if two users claim the same email address.
- Slow down email operations: any verification completing in <100ms is suspicious (should involve network I/O).

**Sprint 1 Use Case:**
- **CU-01 (Patient Registration):** Race condition on email verification.
- **CU-02 (Doctor Registration):** Race condition on email verification + concurrent application changes.

---

### Pitfall 6: Sensitive Health Data Unencrypted in Transit & at Rest

**What goes wrong:**
Patient health profile (allergies, medications, medical history) is stored in plaintext in PostgreSQL. If DB is compromised, all health records are exposed. Data sent over HTTP (not HTTPS) can be intercepted.

**Why it happens:**
- Health data fields (`Allergies`, `Medications`, `MedicalConditions`) defined as simple `string` columns.
- No field-level encryption; table is assumed to be secure because DB is "private."
- Frontend sends health data over HTTP in development (hardcoded `API_BASE = http://localhost:5000`).
- No encryption-at-rest strategy; backup/snapshot contains plaintext.

**Consequences:**
- HIPAA violation (healthcare data must be encrypted at rest in US).
- Breach notification required if DB is compromised (cost, reputation damage).
- Patient privacy violation; medical history is highly sensitive.
- Regulatory fines ($100–$50,000+ per record).

**Prevention:**
1. **Encrypt sensitive fields at rest:**
   - Use EF Core value converters to encrypt/decrypt on read/write:
     ```csharp
     modelBuilder.Entity<PatientProfile>()
         .Property(p => p.Allergies)
         .HasConversion(
             v => EncryptionService.Encrypt(v),
             v => EncryptionService.Decrypt(v));
     
     modelBuilder.Entity<PatientProfile>()
         .Property(p => p.Medications)
         .HasConversion(
             v => EncryptionService.Encrypt(v),
             v => EncryptionService.Decrypt(v));
     ```
   - Key management: store encryption key in a secrets manager (Azure Key Vault, AWS Secrets Manager), never in code.

2. **Enforce HTTPS everywhere:**
   - Backend: Require HTTPS middleware:
     ```csharp
     app.UseHttpsRedirection();
     app.UseHsts();
     ```
   - Frontend: Remove hardcoded `http://localhost:5000`; use environment-based config that respects protocol:
     ```typescript
     const apiBase = window.location.protocol === 'https:' 
         ? 'https://api.example.com' 
         : 'http://localhost:5000';
     ```

3. **Minimize data exposure in logs:**
   - Never log health data; redact before logging:
     ```csharp
     var maskedProfile = new PatientProfile { 
         Allergies = "[REDACTED]", 
         Medications = "[REDACTED]" 
     };
     logger.LogInformation("Profile updated: {Profile}", maskedProfile);
     ```

4. **Implement database backups with encryption:**
   - PostgreSQL backup must be encrypted:
     ```bash
     pg_dump --format=custom --file=dump.sql.gz | gpg --encrypt
     ```

**Detection:**
- Code review: Search for plaintext string columns used for health data.
- Test: Connect to dev DB and query a patient profile; if allergies/meds are readable, flag it.
- Monitor: Log all accesses to health data fields (who read/wrote what, when).

**Sprint 1 Use Case:**
- **CU-03 (Patient Health Profile):** Allergies, medications, conditions must be encrypted.

---

### Pitfall 7: EnsureCreated Schema Changes Without Migration History Trap

**What goes wrong:**
Adding new tables/columns for registration (User, EmailVerificationToken, PasswordResetToken, PatientProfile, DoctorProfile, ApprovalAudit) requires dropping and recreating the entire database. In production, `EnsureCreated` destroys all data. After the first production schema change, you're locked in: can't roll back, can't promote changes safely.

**Why it happens:**
- Current codebase uses `EnsureCreatedAsync()` which bypasses EF Core migrations entirely.
- No `__EFMigrationsHistory` table tracking schema changes.
- Works fine in development (no data to lose), but breaks in production.
- First production deployment with `EnsureCreated` succeeds; second one with a schema change requires downtime to drop/recreate.

**Consequences:**
- **Data loss in production** if schema change is needed (no safe apply path).
- Cannot roll back schema changes (no migration history).
- Cannot have multiple environments (staging DB must be dropped to match code, losing realistic test data).
- Team blocked from evolving schema after launch.

**Prevention:**
1. **Migrate to EF Core Migrations NOW (before Sprint 1 data exists):**
   ```bash
   # Remove EnsureCreated from Program.cs
   # Create initial migration capturing all current entities
   dotnet ef migrations add InitialCreate
   # Update Program.cs to use Migrations instead:
   # Before: await db.Database.EnsureCreatedAsync();
   # After: await db.Database.MigrateAsync();
   ```

2. **Review the generated migration SQL before applying:**
   ```bash
   dotnet ef migrations script InitialCreate | more
   # Look for unexpected DROP statements or data-loss operations
   ```

3. **Test migration on a copy of production data (or realistic seed):**
   - Do NOT test on empty DB; test on a DB with data you expect to see in production.
   - Verify migration completes without errors and data is intact.

4. **Pin migration strategy in team docs:**
   - After CU-01 adds `User` table: migration required.
   - After CU-03 adds `PatientProfile` fields: migration required.
   - **No more `EnsureCreated` after migrations start.**

5. **Automate migration on deploy:**
   ```csharp
   // In Program.cs, run migrations on startup (safe idempotency)
   using var scope = app.Services.CreateScope();
   await scope.ServiceProvider.GetRequiredService<OmedicallDbContext>()
       .Database.MigrateAsync();
   ```

**Detection:**
- Code review: Check if `EnsureCreated` is still in the codebase after Sprint 1.
- If DB needs to change and no migration file exists, migration strategy has failed.

**Sprint 1 Use Case:**
- **All CUs:** Adding User, EmailVerificationToken, PatientProfile, DoctorProfile requires schema changes.
- **Blocker:** Must migrate to migrations *before* first production-like deployment with real data.

---

## Moderate Pitfalls

These cause rework, data inconsistency, or partial feature breakage.

### Pitfall 8: Plaintext Passwords in Logs or Error Messages

**What goes wrong:**
Password or token is logged in an exception or debug output. Attacker gains access to logs and can read plaintext credentials.

**Why it happens:**
- Exception caught and logged with full request body (includes password).
- Debug logging of login attempt includes credentials.
- Token printed in error message to user ("token is: xyz123").

**Consequences:**
- Attacker reads logs and gains plaintext password (can reset/login without verification).
- Compliance violation (HIPAA requires audit logs; logs with credentials are non-compliant).

**Prevention:**
1. Never log `LoginRequest.Password` or tokens:
   ```csharp
   // WRONG
   logger.LogInformation("Login attempt: {Request}", loginRequest);
   
   // RIGHT
   logger.LogInformation("Login attempt for email: {Email}", loginRequest.Email);
   ```

2. Use global exception handling to redact secrets:
   ```csharp
   app.UseExceptionHandler(exceptionHandlerApp =>
   {
       exceptionHandlerApp.Run(async context =>
       {
           var ex = context.Features.Get<IExceptionHandlerPathFeature>()?.Error;
           var maskedEx = ex?.Message.Replace(token, "[REDACTED]");
           await Results.Problem(detail: maskedEx).ExecuteAsync(context);
       });
   });
   ```

3. Test logs: run a login with a known password, verify password does NOT appear in logs:
   ```csharp
   var logs = GetApplicationLogs();
   Assert.DoesNotContain("myPassword123", logs);
   ```

**Detection:**
- Search logs for patterns like "password=", "token=", "jwt=".
- If found, implement redaction immediately.

---

### Pitfall 9: Client-Side-Only Input Validation

**What goes wrong:**
Frontend validates email, password complexity on Angular form. Backend accepts any input because it trusts the client. Attacker bypasses frontend validation by sending raw HTTP requests.

**Why it happens:**
- Angular validator prevents weak passwords (e.g., "abc").
- Backend endpoint doesn't revalidate; assumes frontend did its job.
- Copy-paste from existing login (which only validates email format).

**Consequences:**
- Weak passwords are stored and can be brute-forced.
- Invalid data in the database (e.g., malformed email, null phone number).
- Inconsistent state between frontend and backend validation rules.

**Prevention:**
1. **Always validate on the server, regardless of client-side validation:**
   ```csharp
   public class RegistrationValidator : AbstractValidator<RegisterRequest>
   {
       public RegistrationValidator()
       {
           RuleFor(x => x.Email)
               .NotEmpty().EmailAddress().WithMessage("Valid email required");
           
           RuleFor(x => x.Password)
               .NotEmpty()
               .MinimumLength(12).WithMessage("Password must be at least 12 characters")
               .Must(p => p.Any(char.IsUpper)).WithMessage("Must contain uppercase")
               .Must(p => p.Any(char.IsDigit)).WithMessage("Must contain digit")
               .Must(p => p.Any(c => !char.IsLetterOrDigit(c))).WithMessage("Must contain special char");
       }
   }
   ```

2. **Keep frontend validation rules in sync:**
   - Generate Angular validators from a shared rules file or use matching regex.
   - Document: "Backend uses FluentValidation; frontend uses same rules in form validator."

3. **Test server validation independently of client:**
   ```csharp
   [Fact]
   public async Task Register_WithWeakPassword_Returns400()
   {
       var request = new RegisterRequest { Email = "test@test.com", Password = "abc" };
       var response = await client.PostAsJsonAsync("/api/auth/register", request);
       Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
   }
   ```

**Detection:**
- Send a registration request with `password = "abc"` directly via curl; if it succeeds, validation is missing.
- Check backend code for `FluentValidation.Validate()` call on every write endpoint.

---

### Pitfall 10: No Audit Trail for Doctor Approval / Rejection

**What goes wrong:**
Admin approves or rejects a doctor. No record of who did it, when, or why. If there's a complaint, no way to prove approval was legitimate or investigate abuse.

**Why it happens:**
- Approval endpoint just sets `DoctorProfile.IsApproved = true`, no audit logging.
- No `ApprovalAudit` or `AuditLog` table.
- Assumed "no one will question approval," but healthcare is regulated.

**Consequences:**
- Cannot defend against "doctor was never approved" claims.
- Regulatory liability: healthcare licensing requires documented decisions.
- If admin approves a fraudulent doctor and patient is harmed, no evidence of approval decision.

**Prevention:**
1. Create an `ApprovalAudit` table:
   ```csharp
   public record ApprovalAudit(
       Guid Id, 
       Guid DoctorUserId, 
       Guid ApprovedByAdminUserId, 
       string Decision, // "Approved" | "Rejected"
       string? Reason,
       DateTime DecidedAt
   );
   ```

2. Log every approval/rejection decision:
   ```csharp
   var audit = new ApprovalAudit(
       Id: Guid.NewGuid(),
       DoctorUserId: doctorId,
       ApprovedByAdminUserId: adminUserId,
       Decision: "Approved",
       Reason: request.AdminNotes,
       DecidedAt: DateTime.UtcNow
   );
   await db.ApprovalAudits.AddAsync(audit);
   ```

3. Create an audit log endpoint (admin-only) to view all approvals:
   ```csharp
   app.MapGet("/api/admin/approval-audit", async (OmedicallDbContext db) =>
       await db.ApprovalAudits.OrderByDescending(a => a.DecidedAt).ToListAsync())
       .RequireAuthorization(policy => policy.RequireRole("Admin"));
   ```

4. Test: Verify audit is created for every approval:
   ```csharp
   var auditCount = await db.ApprovalAudits.CountAsync();
   Assert.Equal(1, auditCount);
   ```

**Detection:**
- Query ApprovalAudit table; if empty or sparse, auditing is not working.

---

### Pitfall 11: PostgreSQL N+1 Queries on Doctor Search (CU-04)

**What goes wrong:**
Search endpoint lists doctors with ratings and specialty names. For each doctor in the result, a separate query fetches the rating (N+1) and specialty. With 100 doctors, becomes 200+ queries.

**Why it happens:**
- Lazy-loading enabled; `DoctorProfile.Specialty` is not eagerly loaded.
- Inline endpoint query doesn't use `.Include()`:
  ```csharp
  // WRONG
  var doctors = db.Users.Where(u => u.DoctorProfile.Specialty.Id == specialtyId);
  foreach (var doctor in doctors) {
      // Implicit query: SELECT ratings WHERE doctor_id = ...
      var avgRating = db.Ratings.Average(r => r.Rating);
  }
  ```
- Performance unnoticed in dev (5 seeded doctors); explodes in production (thousands of doctors).

**Consequences:**
- Search endpoint times out or returns 504.
- High database load; connection pool exhausted.
- User experience: "Search is broken" or "takes 10 seconds."

**Prevention:**
1. **Use `.Include()` for all related data:**
   ```csharp
   var doctors = await db.Users
       .Include(u => u.DoctorProfile)
           .ThenInclude(d => d.Specialty)
       .Include(u => u.DoctorProfile)
           .ThenInclude(d => d.Locations)
       .Where(u => u.DoctorProfile.IsApproved 
           && u.DoctorProfile.Specialty.Id == specialtyId)
       .AsNoTracking()
       .Select(u => new DoctorSearchResultDto { ... })
       .ToListAsync();
   ```

2. **Compute aggregates (like ratings) at the query level:**
   ```csharp
   var doctors = await db.Users
       .Include(u => u.DoctorProfile)
       .Where(u => u.DoctorProfile.IsApproved)
       .AsNoTracking()
       .Select(u => new DoctorSearchResultDto
       {
           Id = u.Id,
           Name = u.FullName,
           Specialty = u.DoctorProfile.Specialty.Name,
           AverageRating = db.Ratings
               .Where(r => r.DoctorId == u.Id)
               .Average(r => (double?)r.Rating) ?? 0,
           // Wrong: still N+1, moves the problem to SELECT clause
       })
       .ToListAsync();
   ```

3. **Pre-compute aggregates if they're expensive:**
   ```csharp
   // Option A: Materialized view in PostgreSQL
   CREATE MATERIALIZED VIEW doctor_ratings AS
   SELECT doctor_id, AVG(rating) as avg_rating, COUNT(*) as rating_count
   FROM ratings GROUP BY doctor_id;
   
   // Map in EF Core
   modelBuilder.Entity<DoctorRating>().ToView("doctor_ratings").HasNoKey();
   
   // Use in query
   .LeftJoin(db.DoctorRatings, ...)
   ```

4. **Test for N+1 by counting queries:**
   ```csharp
   using var listener = new SqlServerQueryListener();
   var result = await client.GetAsync("/api/providers?specialty=cardiology");
   Assert.True(listener.QueryCount <= 3, 
       $"Expected <=3 queries, got {listener.QueryCount}");
   ```

**Detection:**
- Enable EF Core query logging: `optionsBuilder.LogTo(Console.WriteLine)`.
- Search endpoint output: if you see >5 SQL statements, you have N+1.
- Monitor database slow-query logs; search endpoints appearing means N+1.

**Sprint 1 Use Case:**
- **CU-04 (Search Doctors with Filters):** Must preload ratings, specialties, locations.

---

### Pitfall 12: Missing Feedback Loop After Password Reset / Email Verification

**What goes wrong:**
User clicks email verification link, completes the flow, but frontend doesn't update. User thinks verification failed and requests a new link. Multiple tokens created; system becomes confusing.

**Why it happens:**
- Email link redirects to `/verify?token=xyz`, but frontend shows "loading..." indefinitely.
- No UI feedback that verification succeeded (no redirect to login, no message).
- Token expiration not communicated; user doesn't know link has expired.

**Consequences:**
- User support overhead: "Why is my verification not working?"
- Poor user experience; users create multiple accounts out of confusion.
- Spam: users request new verification links because they don't know the old one worked.

**Prevention:**
1. **Clear success feedback in email link flow:**
   ```typescript
   // In Angular, handle verification link
   this.route.queryParams.pipe(
       take(1),
       switchMap(params => this.authService.verifyEmail(params['token']))
   ).subscribe({
       next: () => {
           this.router.navigate(['/login']);
           this.notificationService.success('Email verified! You can now log in.');
       },
       error: (err) => {
           this.showError('Verification failed: ' + err.message);
           this.showResendButton();
       }
   });
   ```

2. **Show token expiry clearly in email:**
   ```html
   <p>This link expires in 24 hours at 3:00 PM UTC.</p>
   <p>If the link doesn't work, click here to request a new one: [resend link]</p>
   ```

3. **Provide resend functionality with clear UX:**
   ```typescript
   resendVerificationEmail() {
       this.authService.resendVerificationEmail(this.email).subscribe({
           next: () => this.notificationService.success('New link sent to your email'),
           error: () => this.notificationService.error('Failed to resend')
       });
   }
   ```

4. **Test the full flow end-to-end:**
   ```csharp
   // Simulate user clicking link
   var response = await client.GetAsync("/api/auth/verify-email?token=validToken");
   Assert.Equal(HttpStatusCode.OK, response.StatusCode);
   // Verify frontend can parse success response
   ```

**Detection:**
- Monitor `/api/auth/resend-verification-email` endpoint; if heavily used (>10% of registration volume), UX is broken.
- Track support tickets with "verification not working" keywords.

---

## Minor Pitfalls

These cause confusion, minor bugs, or operational overhead.

### Pitfall 13: Token Generation Without Uniqueness Check

Even with high entropy, generate-and-store has tiny collision risk. If two users request reset tokens in the same millisecond, they might get the same hash.

**Prevention:**
- Add unique constraint on `TokenHash`:
  ```csharp
  modelBuilder.Entity<EmailVerificationToken>()
      .HasIndex(t => t.TokenHash)
      .IsUnique()
      .HasName("ix_email_verification_token_hash_unique");
  ```
- If hash collision occurs, catch `DbUpdateException` and retry generation.

---

### Pitfall 14: Angular Form State Not Syncing with Server on Validation Errors

Registration form sends password reset request. If the backend returns validation error (password too weak), frontend still shows the form in a "submitting" state, and the error message is in the console, not visible to user.

**Prevention:**
- Display validation errors prominently:
  ```typescript
  this.registerForm.get('password')?.setErrors({ 
      'backendValidation': 'Password must contain uppercase' 
  });
  // Template shows <mat-error> with this message
  ```

---

### Pitfall 15: Seeding Demo Data Includes Real Health Information

If the seeding logic includes realistic patient health data (real allergies, medications), that data is in version control and backups. Real (even fictional) health records should not be in seed data.

**Prevention:**
- Use clearly fake seed data:
  ```csharp
  new PatientProfile { Allergies = "DEMO: Penicillin", Medications = "DEMO: None" }
  ```

---

## Phase-Specific Warnings

| Phase / Use Case | Likely Pitfall | Mitigation | Confidence |
|---|---|---|---|
| **CU-01: Patient Registration** | Email enumeration leaks user existence | Return identical response for existing/non-existing emails; fire email send asynchronously regardless | HIGH |
| **CU-01: Patient Registration** | Race condition on token verification | Use database-level serializable transactions; validate token UsedAt atomically | HIGH |
| **CU-01: Patient Registration** | Weak passwords accepted | Server-side FluentValidation revalidates all password rules; test with curl | HIGH |
| **CU-02: Doctor Registration** | Unapproved doctors visible in public search | Filter IsApproved = true at DB layer, never rely on frontend | HIGH |
| **CU-02: Doctor Registration** | No audit trail of approvals | ApprovalAudit table with admin, decision, timestamp; log every decision | HIGH |
| **CU-03: Patient Health Profile** | Sensitive data in plaintext | EF Core value converters encrypt allergies/medications at rest; HTTPS in transit | HIGH |
| **CU-04: Doctor Search** | N+1 query explosion on ratings/specialties | Include() all navigation properties; pre-compute aggregates in materialized view | HIGH |
| **CU-04: Doctor Search** | Filter on approval state missing | Add WHERE IsApproved in all doctor list/search queries; test with unapproved doctor in DB | HIGH |
| **Infra: Email + Password Reset** | Token without expiry or single-use check | ExpiresAt, UsedAt columns; validate both on every request; unit test token lifecycle | HIGH |
| **Infra: Email + Password Reset** | Token predictability and brute force | 32+ random bytes, hashed before storage; rate limit 5/hour; no sequential tokens | HIGH |
| **Infra: Email + Password Reset** | Timing window allows concurrent state change | Serializable isolation level transaction; lock user record during verification | HIGH |
| **Infra: Email + Password Reset** | Plaintext password in logs | Redact before logging; test logs contain no "password=" or "token=" | MEDIUM |
| **Backend: EnsureCreated** | Schema changes require production downtime | Migrate to EF Core migrations before any production schema change; test migration on realistic data | HIGH |
| **Frontend: Validation** | Client-side validation only | Server always revalidates; test with curl bypassing frontend | MEDIUM |
| **Overall: Auth State** | Token not checked for expiry on client | Frontend validates JWT.expiresAt before using; discard if expired | MEDIUM |

---

## Sources

- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [SuperTokens: Email Enumeration Attacks](https://supertokens.com/blog/enumeration-attack)
- [SuperTokens: Implementing Forgot Password Flow](https://supertokens.com/blog/implementing-a-forgot-password-flow)
- [Securitum: Exploiting Improper Password Reset Token Validation](https://www.securitum.com/exploiting_improper_password_reset_token_validation_.html)
- [Sentry Blog: Cracking Password Reset Mechanisms](https://blog.sentry.security/cracking-password-reset-mechanisms/)
- [Emerald Document: HIPAA Compliance and Medical Records Storage 2026](https://emeralddocument.com/hipaa-compliance-and-medical-records-storage-what-doctors-need-to-know/)
- [Sprinto: HIPAA Compliant Data Storage](https://sprinto.com/blog/hipaa/compliant-data-storage/)
- [Microsoft Learn: Applying Migrations in EF Core](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying)
- [The Reformed Programmer: Handling EF Core Migrations in Production](https://www.thereformedprogrammer.net/handling-entity-framework-core-database-migrations-in-production-part-1/)
- [Medium: The 1 Reckless EF Core Habit That Nearly Deleted Client Data](https://medium.com/c-sharp-programming/the-1-reckless-ef-core-habit-that-nearly-deleted-my-client-s-data-468a3e6951aa)
- [Cobalt: Excessive Data Exposure in APIs](https://www.cobalt.io/blog/excessive-data-exposure-how-apis-leak-sensitive-data)
- [Medium: Information Disclosure in APIs](https://medium.com/@vishalsharma445500/hacking-apis-series-20-36-information-disclosure-and-excessive-data-exposure-in-api-s-60c1360d0638)
- [RisingWave: High-Performance Full-Text Search in PostgreSQL](https://risingwave.com/blog/implementing-high-performance-full-text-search-in-postgres/)
- [Sling Academy: PostgreSQL Full-Text Search Dealing with Large Datasets](https://www.slingacademy.com/article/postgresql-full-text-search-dealing-with-large-datasets/)
- [Undercode Testing: Race Condition Hacks in Email Verification](https://undercodetesting.com/race-condition-hacks-how-to-bypass-email-verification-and-own-user-accounts/)
- [Bugcrowd: Racing Against Time: Introduction to Race Conditions](https://www.bugcrowd.com/blog/racing-against-time-an-introduction-to-race-conditions/)
- [Medium: Special Race Condition Exploit in Email Verification Bypass](https://medium.com/@mhmodgm54/special-race-condition-exploit-in-email-verification-bypass-9d344b5bbb75/)
- [Microsoft Learn: Account Confirmation and Password Recovery in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/accconfirm?view=aspnetcore-10.0)
- [Code Maze: Email Confirmation with ASP.NET Core Identity](https://code-maze.com/email-confirmation-aspnet-core-identity/)

---

*Research completed: 2026-06-25*
