# Architecture Integration: Sprint 1 Registration & Profiles

**Project:** OmedicAll  
**Milestone:** Sprint 1 (Patient/Doctor Registration, Email Verification, Health Profiles, Extended Search)  
**Research Date:** 2026-06-25  
**Confidence:** HIGH (existing architecture patterns verified against Vertical Slice + EF Core standards)

---

## Executive Summary

Sprint 1 extends the existing Vertical Slice Architecture by adding **six new feature slices** (Registration, EmailVerification, PatientProfile, DoctorProfile, DoctorApproval, Search) that share the existing `User` entity and JWT/role-based auth but introduce new domain entities (`EmailVerificationToken`, `PatientHealthProfile`, `DoctorApprovalState`, `DoctorRating`). 

The architecture reuses every existing pattern:
- **Backend:** Vertical slices under `Features/`, new DTOs in slice contracts, handlers for non-trivial logic (registration, verification), inline read endpoints for searches/profiles, single shared `OmedicallDbContext`.
- **Frontend:** Standalone feature components, Angular signals for local state (form validation), `httpResource` for data fetching, `authGuard` for role-based page access, `authInterceptor` for JWT injection.
- **Auth:** JWT Bearer tokens carry user ID, roles, and email-verified status; no session state; approval workflows expressed as role queries in the database (doctors visible only if `ApprovalState = Approved`).
- **Persistence:** New entities added via EF `DbSet<>` + `OnModelCreating` fluent config; seeder extended with demo doctors/patients/profiles; `EnsureCreated` handles schema on startup (no migrations needed, but entity additions are schema changes that must be backward-compatible).

**Build Order (dependency sequence):** Auth extensions → Email infra → Registration → Verification → Patient/Doctor profiles → Approval/Search extensions.

---

## Component Boundaries & Entity Model

### New Domain Entities

#### 1. EmailVerificationToken
**Purpose:** Ephemeral token linked to a User, used for email confirmation and password reset workflows.

```
EmailVerificationToken
├── Id (Guid, PK)
├── UserId (Guid, FK → User.Id) — many tokens per user (1:N)
├── Token (string) — cryptographic token (e.g., SHA256(random bytes))
├── TokenType (enum: EmailVerification, PasswordReset)
├── ExpiresAt (DateTime) — 24h from creation
├── IsUsed (bool) — marked true after verification
├── CreatedAt (DateTime)
```

**Why no migrations:** Field additions are additive. On restart, `EnsureCreated` applies new entities; existing users unaffected.

**EF Relationship:**
```csharp
// In User.cs
public ICollection<EmailVerificationToken> VerificationTokens { get; set; } = new List<EmailVerificationToken>();

// In OmedicallDbContext.OnModelCreating:
modelBuilder.Entity<User>()
    .HasMany(u => u.VerificationTokens)
    .WithOne(vt => vt.User)
    .HasForeignKey(vt => vt.UserId)
    .OnDelete(DeleteBehavior.Cascade);
```

---

#### 2. PatientHealthProfile
**Purpose:** Extended health data for patients (antecedents, allergies, current meds); supplements `PatientProfile` (today minimal).

```
PatientHealthProfile
├── Id (Guid, PK)
├── UserId (Guid, FK → User.Id, unique) — one profile per user (1:1)
├── MedicalHistory (string, json) — chronic diseases, surgeries, etc.
├── Allergies (string, json) — array of allergy descriptions
├── CurrentMedications (string, json) — array of medications with dosage
├── EmergencyContact (string)
├── EmergencyPhone (string)
├── UpdatedAt (DateTime)
```

**Why one-to-one:** Each patient has exactly one health profile; join on UserId is clean.

**EF Relationship:**
```csharp
// In OmedicallDbContext.OnModelCreating:
modelBuilder.Entity<User>()
    .HasOne(u => u.PatientHealthProfile)
    .WithOne(php => php.User)
    .HasForeignKey<PatientHealthProfile>(php => php.UserId)
    .OnDelete(DeleteBehavior.Cascade);
```

---

#### 3. DoctorApprovalState (enum on DoctorProfile)
**Purpose:** Track workflow state of doctor registration.

```
Enum ApprovalState
├── Pending — newly registered, awaiting admin review
├── Approved — admin approved, visible in directory
├── Rejected — admin rejected, hidden, can re-apply
```

**Where stored:** Add `ApprovalState` (int, default Pending) column to `doctor_profiles` table.

**Usage in queries:**
```csharp
// Only approved doctors visible to patients
var doctors = dbContext.DoctorProfiles
    .Where(dp => dp.ApprovalState == ApprovalState.Approved)
    .ToListAsync();

// Admin sees all pending
var pending = dbContext.DoctorProfiles
    .Where(dp => dp.ApprovalState == ApprovalState.Pending)
    .ToListAsync();
```

---

#### 4. DoctorRating & ReviewAggregate
**Purpose:** Store doctor ratings/reviews; for S1, only seed data and display, no user capture.

```
DoctorRating
├── Id (Guid, PK)
├── DoctorId (Guid, FK → DoctorProfile.Id) — many reviews per doctor (1:N)
├── Rating (int, 1-5)
├── Title (string, optional)
├── ReviewText (string, optional)
├── PatientName (string) — anon or real
├── CreatedAt (DateTime)
```

**Why separate in S1:** Captures review structure; seeder populates demo data; future sprints capture user reviews.

**EF Relationship:**
```csharp
// In DoctorProfile.cs
public ICollection<DoctorRating> Ratings { get; set; } = new List<DoctorRating>();

// In OmedicallDbContext.OnModelCreating:
modelBuilder.Entity<DoctorProfile>()
    .HasMany(dp => dp.Ratings)
    .WithOne(dr => dr.DoctorProfile)
    .HasForeignKey(dr => dr.DoctorId)
    .OnDelete(DeleteBehavior.Cascade);

// Add computed property for average
public class DoctorProfile {
    public double AverageRating => Ratings.Any() ? Ratings.Average(r => r.Rating) : 0;
    public int RatingCount => Ratings.Count;
}
```

---

### Refined User & Role Model

Existing `User` entity already has `Roles` (many-to-many via `UserRole`). Sprint 1 clarifies role semantics:

```
Role
├── Id (Guid)
├── Name (string) — "Patient", "Doctor", "Admin"
```

**Registration assigns:**
- Patient registration → adds `Patient` role
- Doctor registration → adds `Doctor` role (admin must approve before visibility)
- Admin only assigned manually

---

## Backend Architecture

### Feature Slice Organization

```
src/Api/Features/
├── Auth/  ← existing, **extended**
│   ├── AuthEndpoints.cs  (Login, GetMe — routes: POST /api/auth/login, GET /api/auth/me)
│   ├── LoginHandler.cs
│   ├── AuthContracts.cs
│   └── LoginValidator.cs
│
├── Registration/  ← **new, replaces inline registration if any**
│   ├── RegistrationEndpoints.cs  (POST /api/registration/patient, /doctor)
│   ├── PatientRegistrationHandler.cs  (DI: DbContext, PasswordHasher, JwtTokenService)
│   ├── DoctorRegistrationHandler.cs
│   ├── RegistrationContracts.cs  (PatientRegisterRequest, DoctorRegisterRequest, RegistrationResponse)
│   ├── PatientRegistrationValidator.cs
│   └── DoctorRegistrationValidator.cs
│
├── EmailVerification/  ← **new**
│   ├── EmailVerificationEndpoints.cs  (POST /api/email/verify, /password-reset/request, /password-reset/confirm)
│   ├── VerifyEmailHandler.cs  (DI: DbContext, EmailService)
│   ├── SendPasswordResetHandler.cs
│   ├── ConfirmPasswordResetHandler.cs
│   ├── EmailVerificationContracts.cs
│   └── EmailVerificationValidator.cs
│
├── PatientProfile/  ← **new**
│   ├── PatientProfileEndpoints.cs  (GET /api/patients/me/health-profile, PUT /api/patients/me/health-profile)
│   ├── PatientProfileContracts.cs  (HealthProfileDto, UpdateHealthProfileRequest)
│   └── (inline endpoints, no handler — just EF queries + updates)
│
├── DoctorProfile/  ← **new**
│   ├── DoctorProfileEndpoints.cs  (GET /api/doctors/:id/profile, PUT /api/doctors/me/profile)
│   ├── DoctorProfileContracts.cs  (DoctorDetailDto, UpdateDoctorProfileRequest)
│   └── (inline endpoints)
│
├── DoctorApproval/  ← **new (admin-only)**
│   ├── DoctorApprovalEndpoints.cs  (GET /api/admin/doctors/pending, PUT /api/admin/doctors/:id/approve, /reject)
│   ├── ApproveDoctorHandler.cs  (DI: DbContext, NotificationService)
│   ├── DoctorApprovalContracts.cs
│   └── (POST/PUT trigger user notifications via Notifications slice)
│
├── Search/  ← **extend existing Providers slice**
│   ├── ProviderSearchEndpoints.cs  (GET /api/doctors/search with filters: specialty, location, name, acceptsNewPatients, minRating)
│   ├── ProviderSearchContracts.cs  (DoctorSearchRequest, DoctorSearchResponse, DoctorSummaryDto extended with rating/count)
│   └── (inline endpoint, complex EF queries with `.Where()` chains)
│
├── Catalog/  ← existing, unchanged
├── Content/  ← existing, unchanged
├── Notifications/  ← existing, extended for approval notifications
└── Providers/  ← existing, refactored by Search slice
```

### Handler Placement Logic

**Use a Handler when:**
- Logic touches multiple tables or business rules (e.g., registration creates User + assigns Role + sends email + generates token).
- Use-case is complex enough to test in isolation (e.g., email verification token validation + password hash + JWT issue).

**Inline endpoint when:**
- Single table read/write (e.g., GET doctor profile by ID, PUT health profile).
- Filters/queries have no state-change side effects (e.g., search with 5 `.Where()` clauses).

**For Sprint 1:**
- **Handlers:** PatientRegistrationHandler, DoctorRegistrationHandler, VerifyEmailHandler, SendPasswordResetHandler, ConfirmPasswordResetHandler, ApproveDoctorHandler.
- **Inline:** All profile reads/writes, all searches.

---

### Data Flow: Registration → Verification → Visibility

#### Flow 1: Patient Registration + Email Verification

```
POST /api/registration/patient { email, password, fullName }
├─→ PatientRegistrationValidator runs
├─→ PatientRegistrationHandler.HandleAsync():
│   ├─ Check email unique (query db)
│   ├─ Hash password (BCrypt)
│   ├─ Create User with role "Patient", email_verified = false
│   ├─ Save to db
│   ├─ Generate EmailVerificationToken (32-byte random, SHA256 hash)
│   ├─ Save token to db (ExpiresAt = now + 24h)
│   └─ Call EmailService.SendVerificationEmailAsync(user, token)
└─→ Return: RegistrationResponse { userId, message: "Check your email" }

FRONTEND:
- User receives email with link: /verify-email?token=XXX&userId=YYY
- Component: VerifyEmailComponent
- User clicks link or pastes token
- POST /api/email/verify { userId, token }
├─→ VerifyEmailHandler:
│   ├─ Lookup token by userId + token hash
│   ├─ Check expiry & not yet used
│   ├─ Mark user.email_verified = true, token.is_used = true
│   ├─ Save
│   └─ Return: { success: true, message: "Email verified, you can now log in" }
└─→ FRONTEND: Redirect to /login

POST /api/auth/login { email, password }
├─→ LoginHandler:
│   ├─ Lookup user by email
│   ├─ Verify password
│   ├─ **Assert:** user.email_verified == true (return 403 if not)
│   ├─ Issue JWT (claims: sub=userId, email, roles=[Patient], email_verified=true)
│   └─ Return: LoginResponse { token, expiresAt, user: { id, email, roles } }
└─→ FRONTEND: Store token in localStorage, redirect to /dashboard
```

**Stateless Verification Design:**
- Token is ephemeral state in the database (not in JWT).
- After user verifies, flag is persisted (`user.email_verified = true`).
- On every login, server checks this flag; no refresh/expiry needed for verification state.
- Password reset follows same pattern: temp token validates identity, user sets new password, token marked used.

---

#### Flow 2: Doctor Registration + Admin Approval

```
POST /api/registration/doctor { email, password, fullName, specialties, licenseNumber, bio }
├─→ DoctorRegistrationValidator + DoctorRegistrationHandler:
│   ├─ Create User with role "Doctor", email_verified = false (will verify via email link)
│   ├─ Create DoctorProfile with ApprovalState = Pending
│   ├─ Populate specialties, license, bio
│   ├─ Generate & send email verification
│   └─ Emit event/notification to admin
└─→ Return: RegistrationResponse { doctorId, message: "Verify email & await admin approval" }

DOCTOR: Verifies email via link (same as patient flow)

ADMIN: GET /api/admin/doctors/pending
├─→ Query: DoctorProfiles.Where(dp => dp.ApprovalState == Pending).Include(dp => dp.User)
└─→ Return: List<PendingDoctorDto> { id, email, fullName, specialties, licenseNumber, createdAt }

ADMIN: PUT /api/admin/doctors/{id}/approve { comment? }
├─→ ApproveDoctorHandler:
│   ├─ Load DoctorProfile
│   ├─ Set ApprovalState = Approved
│   ├─ Create Notification for doctor: "Your profile approved"
│   ├─ Save
│   └─ Return: { success: true }
└─→ DOCTOR: Email notif (or in-app notification on next login)

PATIENT: GET /api/doctors/search or /api/medicos (via Providers list)
└─→ Query: DoctorProfiles.Where(dp => dp.ApprovalState == Approved) [+ filters]
└─→ Doctor now visible in directory
```

---

### Reused Patterns

#### JWT & Auth
- **No changes needed.** All slices call `dbContext.Users.Include(u => u.Roles)` to load roles.
- **JWT payload:** Add optional `email_verified` claim so frontend can detect unverified state (useful for UX: show "verify email" banner).
- **Role checks:** Existing `RequireAuthorization("Patient")` and `RequireAuthorization("Admin")` work as-is.

#### DbContext & Seeding
- **No migrations.** Add new `DbSet<>` entries in `OmedicallDbContext`:
  ```csharp
  public DbSet<EmailVerificationToken> EmailVerificationTokens { get; set; }
  public DbSet<PatientHealthProfile> PatientHealthProfiles { get; set; }
  public DbSet<DoctorRating> DoctorRatings { get; set; }
  ```
- **OnModelCreating:** Add fluent config for relationships above.
- **Seeder:** Populate demo patients, doctors with approval states, health profiles, ratings; demo tokens left empty (only needed for real flows).

#### Validation & Error Handling
- **Validators:** Follow existing `FluentValidation` pattern; auto-registered by assembly scan.
- **Errors:** Return `Results.ValidationProblem` for 400, `Results.Unauthorized()` for 401, `Results.Forbid()` for 403.
- **Email uniqueness:** Validation rule `RuleFor(r => r.Email).Must(email => !dbContext.Users.Any(u => u.Email == email)).WithMessage("Email already registered")`.

---

## Frontend Architecture

### New Feature Components (Standalone + Signals)

#### 1. RegisterPatientComponent
**Route:** `/register-patient`  
**Standalone:** Yes (imports `FormsModule`, `HttpClientModule`, `CommonModule`)

```typescript
@Component({
  selector: 'app-register-patient',
  standalone: true,
  imports: [FormsModule, CommonModule, RouterModule],
  template: `
    <form [formGroup]="form" (submit)="onSubmit()">
      <input formControlName="email" type="email" placeholder="Email" />
      <input formControlName="password" type="password" placeholder="Contraseña" />
      <input formControlName="fullName" type="text" placeholder="Nombre Completo" />
      
      @if (formState.submitting()) {
        <button disabled>Registrando...</button>
      } @else {
        <button type="submit">Registrarse</button>
      }
      
      @if (formState.error()) {
        <p class="error">{{ formState.error() }}</p>
      }
    </form>
  `,
  styles: [`...`]
})
export class RegisterPatientComponent {
  private http = inject(HttpClient);
  private router = inject(Router);
  private auth = inject(AuthStore);
  
  // Local form state via signal
  formState = signal({
    submitting: false,
    error: null as string | null
  });
  
  form = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', Validators.required),
    fullName: new FormControl('', Validators.required)
  });
  
  onSubmit() {
    if (!this.form.valid) return;
    
    this.formState.update(s => ({ ...s, submitting: true, error: null }));
    
    this.http.post<RegistrationResponse>(
      `${API_BASE}/api/registration/patient`,
      this.form.value
    ).subscribe({
      next: (res) => {
        this.formState.update(s => ({ ...s, submitting: false }));
        this.router.navigate(['/verify-email'], { queryParams: { userId: res.userId } });
      },
      error: (err) => {
        this.formState.update(s => ({
          ...s,
          submitting: false,
          error: err.error?.message || 'Registration failed'
        }));
      }
    });
  }
}
```

**Key patterns:**
- `signal()` for local form state (submitting, error).
- `Validators` for client-side validation.
- HTTP call via injected `HttpClient` (auth interceptor adds JWT).
- Route after success.

---

#### 2. VerifyEmailComponent
**Route:** `/verify-email?token=X&userId=Y`  
**Standalone:** Yes

```typescript
@Component({
  selector: 'app-verify-email',
  standalone: true,
  template: `
    @if (verifyState.verifying()) {
      <p>Verificando email...</p>
    } @else if (verifyState.success()) {
      <p>Email verificado! Puedes iniciar sesión.</p>
      <a routerLink="/login">Ir a Login</a>
    } @else {
      <p class="error">{{ verifyState.error() }}</p>
      <button (click)="retryVerification()">Reintentar</button>
    }
  `
})
export class VerifyEmailComponent implements OnInit {
  private http = inject(HttpClient);
  private route = inject(ActivatedRoute);
  
  verifyState = signal({
    verifying: true,
    success: false,
    error: null as string | null
  });
  
  ngOnInit() {
    const token = this.route.snapshot.queryParamMap.get('token');
    const userId = this.route.snapshot.queryParamMap.get('userId');
    
    if (!token || !userId) {
      this.verifyState.update(s => ({ ...s, verifying: false, error: 'Invalid link' }));
      return;
    }
    
    this.http.post<{ success: boolean }>(
      `${API_BASE}/api/email/verify`,
      { userId, token }
    ).subscribe({
      next: () => {
        this.verifyState.update(s => ({ ...s, verifying: false, success: true }));
      },
      error: (err) => {
        this.verifyState.update(s => ({
          ...s,
          verifying: false,
          error: err.error?.message || 'Verification failed'
        }));
      }
    });
  }
}
```

---

#### 3. PatientHealthProfileComponent
**Route:** `/profile/health` (guarded by authGuard)  
**Standalone:** Yes

```typescript
@Component({
  selector: 'app-patient-health-profile',
  standalone: true,
  template: `
    @if (profile.isLoading()) {
      <p>Cargando...</p>
    } @else {
      <form [formGroup]="form" (submit)="onSubmit()">
        <textarea formControlName="medicalHistory" placeholder="Antecedentes"></textarea>
        <textarea formControlName="allergies" placeholder="Alergias"></textarea>
        <textarea formControlName="currentMedications" placeholder="Medicamentos actuales"></textarea>
        <input formControlName="emergencyContact" placeholder="Contacto de emergencia" />
        <input formControlName="emergencyPhone" type="tel" placeholder="Teléfono emergencia" />
        
        <button type="submit" [disabled]="form.pristine || form.invalid">Guardar</button>
      </form>
    }
  `
})
export class PatientHealthProfileComponent implements OnInit {
  private http = inject(HttpClient);
  private auth = inject(AuthStore);
  
  // Declarative fetch
  profile = httpResource<HealthProfileDto>(
    computed(() => `${API_BASE}/api/patients/${this.auth.user()?.id}/health-profile`),
    { defaultValue: null }
  );
  
  form = new FormGroup({
    medicalHistory: new FormControl(''),
    allergies: new FormControl(''),
    currentMedications: new FormControl(''),
    emergencyContact: new FormControl(''),
    emergencyPhone: new FormControl('')
  });
  
  ngOnInit() {
    effect(() => {
      const prof = this.profile.value();
      if (prof) {
        this.form.patchValue(prof);
      }
    });
  }
  
  onSubmit() {
    this.http.put<HealthProfileDto>(
      `${API_BASE}/api/patients/${this.auth.user()?.id}/health-profile`,
      this.form.value
    ).subscribe({
      next: () => this.profile.reload()
    });
  }
}
```

**Key patterns:**
- `httpResource()` with `computed()` dependency (automatically refetches if userId changes).
- `effect()` to sync httpResource value → form.
- Form updates POST/PUT, then `reload()` to refresh UI.

---

#### 4. DoctorDetailComponent
**Route:** `/doctors/:id` (extends existing Providers list)  
**Standalone:** Yes

```typescript
@Component({
  selector: 'app-doctor-detail',
  standalone: true,
  template: `
    @if (doctor.isLoading()) {
      <p>Cargando perfil...</p>
    } @else if (doctor.value(); as doc) {
      <h1>{{ doc.fullName }}</h1>
      <p>{{ doc.bio }}</p>
      <p>Especialidades: {{ doc.specialties.join(', ') }}</p>
      <p>Sedes: {{ doc.locations.join(', ') }}</p>
      <p>Calificación: {{ doc.averageRating }}/5 ({{ doc.ratingCount }} reseñas)</p>
      
      @if (doc.acceptsNewPatients) {
        <button (click)="contactDoctor()">Contactar</button>
      }
      
      <div class="ratings">
        @for (rating of doc.ratings; track rating.id) {
          <div class="rating-card">
            <p>{{ rating.rating }}/5 - {{ rating.title }}</p>
            <p>{{ rating.reviewText }}</p>
            <small>por {{ rating.patientName }}</small>
          </div>
        }
      </div>
    }
  `
})
export class DoctorDetailComponent {
  private http = inject(HttpClient);
  private route = inject(ActivatedRoute);
  
  doctor = httpResource<DoctorDetailDto>(
    computed(() => {
      const id = this.route.snapshot.paramMap.get('id');
      return id ? `${API_BASE}/api/doctors/${id}/profile` : null;
    }),
    { defaultValue: null }
  );
  
  contactDoctor() {
    // Route to contact form or appointment booking (future sprint)
  }
}
```

---

#### 5. DoctorSearchComponent (extends Providers)
**Route:** `/medicos` (refactor existing Providers component)  
**Standalone:** Yes

```typescript
@Component({
  selector: 'app-doctor-search',
  standalone: true,
  template: `
    <div class="filters">
      <input formControlName="search" placeholder="Buscar por nombre" />
      <select formControlName="specialty">
        <option value="">Todas las especialidades</option>
        @for (spec of specialties(); track spec.id) {
          <option value="{{ spec.id }}">{{ spec.name }}</option>
        }
      </select>
      <select formControlName="location">
        <option value="">Todas las sedes</option>
        @for (loc of locations(); track loc.id) {
          <option value="{{ loc.id }}">{{ loc.name }}</option>
        }
      </select>
      <input formControlName="minRating" type="number" min="0" max="5" placeholder="Min. calificación" />
      <label>
        <input formControlName="acceptsNewPatients" type="checkbox" />
        Acepta pacientes nuevos
      </label>
    </div>
    
    @if (doctors.isLoading()) {
      <p>Buscando doctores...</p>
    } @else {
      <div class="doctor-grid">
        @for (doc of doctors.value(); track doc.id) {
          <div class="doctor-card">
            <img [src]="doctorPhoto(doc.id)" [fallback]="placeholderImage" />
            <h3>{{ doc.fullName }}</h3>
            <p>{{ doc.specialties.join(', ') }}</p>
            <p>⭐ {{ doc.averageRating }}/5</p>
            <a [routerLink]="['/doctors', doc.id]">Ver perfil</a>
          </div>
        }
      </div>
    }
  `
})
export class DoctorSearchComponent implements OnInit {
  private http = inject(HttpClient);
  
  filterForm = new FormGroup({
    search: new FormControl(''),
    specialty: new FormControl(''),
    location: new FormControl(''),
    minRating: new FormControl(0),
    acceptsNewPatients: new FormControl(false)
  });
  
  // Refetch on filter changes
  doctors = httpResource<DoctorSummaryDto[]>(
    computed(() => {
      const filters = this.filterForm.value;
      const params = new URLSearchParams({
        search: filters.search || '',
        specialtyId: filters.specialty || '',
        locationId: filters.location || '',
        minRating: String(filters.minRating || 0),
        acceptsNewPatients: String(filters.acceptsNewPatients || false)
      });
      return `${API_BASE}/api/doctors/search?${params}`;
    }),
    { defaultValue: [] }
  );
  
  specialties = httpResource<SpecialtyDto[]>(
    `${API_BASE}/api/catalog/specialties`,
    { defaultValue: [] }
  );
  
  locations = httpResource<LocationDto[]>(
    `${API_BASE}/api/catalog/locations`,
    { defaultValue: [] }
  );
  
  ngOnInit() {
    // Debounce filters
    this.filterForm.valueChanges
      .pipe(debounceTime(300))
      .subscribe(() => this.doctors.reload());
  }
}
```

**Key patterns:**
- `computed()` dependency rebuilds query string on filter change.
- `httpResource` auto-refetches when dependency changes.
- `debounceTime(300)` prevents excessive API calls.

---

#### 6. AdminApprovalComponent
**Route:** `/admin/doctor-approval` (guarded by authGuard + role check)  
**Standalone:** Yes

```typescript
@Component({
  selector: 'app-admin-approval',
  standalone: true,
  template: `
    @if (pendingDoctors.isLoading()) {
      <p>Cargando...</p>
    } @else {
      <table>
        <thead>
          <tr>
            <th>Email</th>
            <th>Nombre</th>
            <th>Especialidades</th>
            <th>Registrado</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          @for (doc of pendingDoctors.value(); track doc.id) {
            <tr>
              <td>{{ doc.email }}</td>
              <td>{{ doc.fullName }}</td>
              <td>{{ doc.specialties.join(', ') }}</td>
              <td>{{ doc.createdAt | date }}</td>
              <td>
                <button (click)="approve(doc.id)" [disabled]="approving[doc.id]">
                  Aprobar
                </button>
                <button (click)="reject(doc.id)" [disabled]="approving[doc.id]">
                  Rechazar
                </button>
              </td>
            </tr>
          }
        </tbody>
      </table>
    }
  `
})
export class AdminApprovalComponent {
  private http = inject(HttpClient);
  
  pendingDoctors = httpResource<PendingDoctorDto[]>(
    `${API_BASE}/api/admin/doctors/pending`,
    { defaultValue: [] }
  );
  
  approving = signal<Record<string, boolean>>({});
  
  approve(doctorId: string) {
    this.approving.update(s => ({ ...s, [doctorId]: true }));
    
    this.http.put(`${API_BASE}/api/admin/doctors/${doctorId}/approve`, {})
      .subscribe({
        next: () => {
          this.approving.update(s => ({ ...s, [doctorId]: false }));
          this.pendingDoctors.reload();
        },
        error: () => {
          this.approving.update(s => ({ ...s, [doctorId]: false }));
        }
      });
  }
  
  reject(doctorId: string) {
    this.approving.update(s => ({ ...s, [doctorId]: true }));
    
    this.http.put(`${API_BASE}/api/admin/doctors/${doctorId}/reject`, {})
      .subscribe({
        next: () => {
          this.approving.update(s => ({ ...s, [doctorId]: false }));
          this.pendingDoctors.reload();
        },
        error: () => {
          this.approving.update(s => ({ ...s, [doctorId]: false }));
        }
      });
  }
}
```

---

### Frontend Routes Update

Add to `src/app/app.routes.ts`:

```typescript
export const routes: Routes = [
  { path: '', component: Landing },
  { path: 'login', component: Login },
  { path: 'register-patient', component: RegisterPatient },
  { path: 'register-doctor', component: RegisterDoctor },
  { path: 'verify-email', component: VerifyEmail },
  { path: 'password-reset', component: PasswordReset },
  { path: 'medicos', component: DoctorSearch },  // refactored from Providers
  { path: 'medicos/:id', component: DoctorDetail },
  { path: 'profile/health', component: PatientHealthProfile, canActivate: [authGuard] },
  { path: 'dashboard', component: Dashboard, canActivate: [authGuard] },
  { path: 'admin/doctor-approval', component: AdminApproval, canActivate: [authGuard] },
  { path: 'admin', component: Admin, canActivate: [authGuard] },
  // ... existing routes
];
```

### Frontend Authentication Guard Refinement

Update `authGuard` to optionally accept required roles:

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthStore);
  const router = inject(Router);
  
  if (!auth.isAuthenticated()) {
    router.navigate(['/login'], { queryParams: { returnUrl: state.url } });
    return false;
  }
  
  // Optional role check
  const requiredRole = route.data?.['role'] as string;
  if (requiredRole && !auth.user()?.roles.includes(requiredRole)) {
    router.navigate(['/']);
    return false;
  }
  
  return true;
};

// Usage in routes:
{ path: 'admin/doctor-approval', component: AdminApproval, canActivate: [authGuard], data: { role: 'Admin' } }
```

---

## Build Order & Dependencies

### Phase 1: Extend Auth Infrastructure
1. **Add EmailVerificationToken entity** to `Domain/`.
2. **Extend User entity** with `email_verified` flag + `VerificationTokens` navigation.
3. **Update DbContext:** Add `DbSet<EmailVerificationToken>`, fluent config for 1:N relationship.
4. **Extend JwtTokenService:** Include `email_verified` claim in JWT payload.
5. **Update seeder:** Ensure demo users have `email_verified = true`.

**Why first:** Registration and verification depend on token generation and user status.

---

### Phase 2: Email Service Integration
1. **Create `Services/EmailService.cs`** with `SendVerificationEmailAsync`, `SendPasswordResetEmailAsync` methods.
2. **Configure SMTP or email provider** (SendGrid, AWS SES, etc.) in `appsettings.json` + `ServiceExtensions.cs`.
3. **Test email sending** with demo data.

**Why second:** Both registration flows (patient + doctor) need email sending.

---

### Phase 3: Registration Slice
1. **Create `Features/Registration/` folder.**
2. **Implement PatientRegistrationHandler + Validator.**
3. **Implement DoctorRegistrationHandler + Validator** (with specialty/license fields).
4. **Create RegistrationEndpoints** with POST routes.
5. **Test:** Ensure users created with correct roles, tokens generated, emails sent.

**Why third:** Core user onboarding.

---

### Phase 4: Email Verification Slice
1. **Create `Features/EmailVerification/` folder.**
2. **Implement VerifyEmailHandler** (token lookup, expiry check, user flag update).
3. **Implement SendPasswordResetHandler, ConfirmPasswordResetHandler.**
4. **Create EmailVerificationEndpoints** with POST routes.
5. **Update LoginHandler:** Check `user.email_verified` before issuing JWT.

**Why fourth:** Depends on Registration creating tokens.

---

### Phase 5: Profile Extensions
1. **Add PatientHealthProfile entity** to `Domain/`.
2. **Update DbContext** with `DbSet<PatientHealthProfile>`, 1:1 relationship.
3. **Create `Features/PatientProfile/` slice** with GET + PUT endpoints (inline).
4. **Add DoctorApprovalState enum** to `DoctorProfile` entity.
5. **Update DoctorProfile entity** with fields: `bio`, `AcceptsNewPatients`, `AverageRating` (computed).
6. **Create `Features/DoctorProfile/` slice** with GET + PUT endpoints.
7. **Add DoctorRating entity** with 1:N relationship to `DoctorProfile`.
8. **Update seeder** with demo doctors, approval states, ratings.

**Why fifth:** Depends on registration flow to have users/doctors in DB.

---

### Phase 6: Doctor Approval Workflow
1. **Create `Features/DoctorApproval/` slice.**
2. **Implement ApproveDoctorHandler** (load doctor, set state, create notification).
3. **Create DoctorApprovalEndpoints:** GET pending, PUT approve, PUT reject.
4. **Add admin-only role checks** via `RequireAuthorization("Admin")`.
5. **Update seeder:** Create a mix of Pending/Approved doctors for testing.

**Why sixth:** Depends on DoctorProfile entity + Approval state.

---

### Phase 7: Extended Search & Doctor Detail
1. **Extend `Features/Providers/` (or create `Features/Search/`)** with new search endpoint.
2. **Implement complex query:** Filter by specialty, location, name, acceptsNewPatients, minRating; include computed AverageRating + RatingCount.
3. **Create DoctorDetailEndpoint** to fetch single doctor with bio, specialties, ratings.
4. **Update seeder:** Ensure variety in specialties, locations, ratings for realistic search results.

**Why seventh:** Depends on DoctorProfile entity + ratings.

---

### Phase 8: Frontend — Core Components
1. **Create RegisterPatientComponent** with form validation, registration handler call.
2. **Create RegisterDoctorComponent** with extended fields (specialties, license, bio).
3. **Create VerifyEmailComponent** with link handling, confirmation UX.
4. **Update LoginComponent** (optional: show "verify email" prompt if 403 returned).
5. **Test:** E2E registration → verification → login flow.

**Why eighth:** Backend APIs complete; frontend can be built in parallel or after.

---

### Phase 9: Frontend — Profile & Search Components
1. **Create PatientHealthProfileComponent** with form for antecedents/allergies/meds.
2. **Create DoctorDetailComponent** with bio, ratings display, contact button.
3. **Refactor DoctorSearchComponent** from existing Providers with filters + httpResource integration.
4. **Update app routes** with new paths and guards.

**Why ninth:** Depends on Phase 7 search/detail endpoints.

---

### Phase 10: Frontend — Admin Panel
1. **Create AdminApprovalComponent** with pending doctor list + approve/reject buttons.
2. **Add role guard** to `/admin/doctor-approval` route.
3. **Wire notifications** so doctors see approval status in-app.
4. **Test:** Admin approval flow, doctor visibility after approval.

**Why tenth:** Last piece, depends on all prior work.

---

## Architectural Constraints & Implications

### EnsureCreated Limitations
- **No rollback:** Schema changes are applied atomically; if seeder fails mid-run, manual DB cleanup required.
- **Backward compatibility:** New columns must be nullable or have defaults to avoid errors on existing rows.
- **Complexity ceiling:** As schema grows, `OnModelCreating` becomes large; consider extracting entity config to extension methods (`entity.ConfigureUser()`, etc.).

**Mitigation for Sprint 1:**
- All new columns in new entities (minimal risk).
- Existing `User` table gets one new nullable column (`email_verified bool default false`).
- If breaking changes needed in future, migrate to EF Migrations (one-time conversion).

---

### JWT Token Carry-Over State
- **Verification status in JWT:** Optional `email_verified` claim allows client-side UX decisions (e.g., show "verify email" banner if `false`).
- **Role changes:** If admin promotes user during session, JWT role claim is stale until next login. Acceptable for S1; future sprints can add token refresh.

---

### Approval State Visibility
- **Query optimization:** Add database index on `DoctorProfiles.ApprovalState` to fast-filter approved doctors in search.
- **Admin audit:** Consider audit log (future: log approval/rejection with timestamp + admin user).

---

### Email Service Dependency
- **New external dependency:** SMTP/email provider (SendGrid, AWS SES, etc.) adds operational overhead.
- **Fallback for dev:** Use in-memory or console logger for `EmailService` in development (`appsettings.Development.json`).
- **Failure handling:** If email send fails, registration completes but user never receives verification link. Acceptable for S1; future: retry queue or resend link UI.

---

## Data Model Summary

```
┌─────────────────────────────────────────────────────────────┐
│ User (existing, extended)                                   │
├─────────────────────────────────────────────────────────────┤
│ Id (Guid, PK)                                               │
│ Email (string, unique)                                      │
│ PasswordHash (string)                                       │
│ FullName (string)                                           │
│ email_verified (bool, default false) ← NEW                  │
├─────────────────────────────────────────────────────────────┤
│ Relationships:                                               │
│ • Roles (1:M via UserRole)                                   │
│ • PatientProfile (1:1, optional)                            │
│ • DoctorProfile (1:1, optional)                             │
│ • PatientHealthProfile (1:1, optional) ← NEW                │
│ • VerificationTokens (1:M) ← NEW                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ EmailVerificationToken (NEW)                                │
├─────────────────────────────────────────────────────────────┤
│ Id (Guid, PK)                                               │
│ UserId (Guid, FK → User.Id)                                 │
│ Token (string)                                              │
│ TokenType (enum: EmailVerification, PasswordReset)          │
│ ExpiresAt (DateTime)                                        │
│ IsUsed (bool, default false)                                │
│ CreatedAt (DateTime)                                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ DoctorProfile (existing, extended)                          │
├─────────────────────────────────────────────────────────────┤
│ Id (Guid, PK)                                               │
│ UserId (Guid, FK → User.Id)                                 │
│ Bio (string) ← NEW                                          │
│ ApprovalState (enum: Pending, Approved, Rejected) ← NEW     │
│ AcceptsNewPatients (bool, default true) ← NEW               │
│ LicenseNumber (string) ← NEW                                │
├─────────────────────────────────────────────────────────────┤
│ Relationships:                                               │
│ • Specialties (M:M via DoctorSpecialty, existing)           │
│ • Locations (M:M via DoctorLocation, existing)              │
│ • Ratings (1:M) ← NEW                                       │
│ • User (1:1, existing)                                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ DoctorRating (NEW)                                          │
├─────────────────────────────────────────────────────────────┤
│ Id (Guid, PK)                                               │
│ DoctorId (Guid, FK → DoctorProfile.Id)                      │
│ Rating (int, 1-5)                                           │
│ Title (string, optional)                                    │
│ ReviewText (string, optional)                               │
│ PatientName (string)                                        │
│ CreatedAt (DateTime)                                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ PatientHealthProfile (NEW)                                  │
├─────────────────────────────────────────────────────────────┤
│ Id (Guid, PK)                                               │
│ UserId (Guid, FK → User.Id, unique)                         │
│ MedicalHistory (string, json)                               │
│ Allergies (string, json)                                    │
│ CurrentMedications (string, json)                           │
│ EmergencyContact (string)                                   │
│ EmergencyPhone (string)                                     │
│ UpdatedAt (DateTime)                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Sources & References

The architecture recommendations are based on patterns verified against:

1. **Vertical Slice Architecture:** [Adrian Bailador's VSA in .NET](https://adrianbailador.github.io/blog/47-vertical-slice-architecture/), [Milan Jovanovic's VSA Guide](https://www.milanjovanovic.tech/blog/vertical-slice-architecture), [GitHub VSA Template](https://github.com/nadirbad/VerticalSliceArchitecture)

2. **Email Verification & JWT:** [DEV Community: JWT + Email Verification Case Study](https://dev.to/kihuni/understanding-authentication-with-jwt-and-registration-with-email-verification-a-case-study-with-2909), [Jason Watmore's ASP.NET Core Boilerplate](https://jasonwatmore.com/post/2020/07/06/aspnet-core-3-boilerplate-api-with-email-sign-up-verification-authentication-forgot-password)

3. **EF Core Relationships:** [Microsoft Learn: EF Core Relationships](https://learn.microsoft.com/en-us/ef/core/modeling/relationships), [Code with Mukesh: EF Core Relationships Guide](https://codewithmukesh.com/blog/ef-core-relationships-one-to-one-one-to-many-many-to-many/), [Microsoft Learn: EnsureCreated](https://learn.microsoft.com/en-us/ef/core/managing-schemas/ensure-created)

4. **Angular 21 Signals & Forms:** [Angular Architects: Signal Forms Deep Dive](https://www.angulararchitects.io/blog/all-about-angulars-new-signal-forms/), [LogRocket: Angular Signal Forms](https://blog.logrocket.com/angular-signal-forms/), [Angular Blog: Announcing Angular v21](https://blog.angular.dev/announcing-angular-v21-57946c34f14b)

---

**Architecture Analysis:** 2026-06-25
