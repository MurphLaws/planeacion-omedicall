# OmedicAll Sprint 1 — Project State

**Date:** 2026-06-25  
**Milestone:** Sprint 1  
**Current Phase:** 1 (Fundación)  
**Structure:** Vertical Slices, Parallel Feature Teams (Phases 2-6 independent, all depend on Phase 1)

---

## Project Reference

**Core Value:** Un paciente puede encontrar al médico adecuado —filtrando por lo que le importa y viendo un perfil confiable— y registrarse para empezar a usar la plataforma.

**Current Focus:** Establishing shared infrastructure (Phase 1: EF Migrations, email service, verification tokens, role scaffolding) as the foundation. After Phase 1 completes, 5 feature teams execute Phases 2-6 in parallel (patient registration, doctor registration + approval, health profile, search, doctor profile).

**Stack:**
- Backend: .NET 10 + ASP.NET Core Minimal APIs + EF Core 10 + PostgreSQL (Npgsql)
- Frontend: Angular 21 + NgRx Signals + httpResource + standalone components
- Existing Patterns: Vertical Slices (backend), standalone feature components (frontend), JWT Bearer auth (stateless)

---

## Current Position

| Aspect | Value |
|--------|-------|
| **Roadmap** | Created; 6 vertical phases, 25/25 requirements mapped, Phase 1 → Phases 2-6 (no cross-dependencies) |
| **Phase** | 1 of 6 (Fundación — foundation for all teams) |
| **Phase Status** | Awaiting implementation plan |
| **Plans** | Not yet generated (pending `/gsd:plan-phase 1`) |
| **Progress** | 0% (planning complete, execution pending) |
| **Team Structure** | 1 team on Phase 1 (worked example); 5 parallel teams on Phases 2-6 after Phase 1 completes |

**Next Steps:**
1. Approve roadmap (vertical structure for parallel team execution)
2. Create Phase 1 plan via `/gsd:plan-phase 1`
3. Execute Phase 1: Migrations, EmailService, EmailVerificationToken entity, Role scaffolding
4. After Phase 1 merges, spawn parallel plans: `/gsd:plan-phase 2`, `/gsd:plan-phase 3`, `/gsd:plan-phase 4`, `/gsd:plan-phase 5`, `/gsd:plan-phase 6`

---

## Roadmap Structure (Vertical)

```
Phase 1: Fundación (shared infrastructure)
│
├─→ Phase 2: Registro de Paciente (independent, full-stack)
├─→ Phase 3: Registro y Aprobación de Médico (independent, full-stack)
├─→ Phase 4: Perfil de Salud del Paciente (independent, full-stack)
├─→ Phase 5: Búsqueda de Médicos (independent, full-stack)
└─→ Phase 6: Perfil Completo del Médico (independent, full-stack)

All feature phases depend ONLY on Phase 1.
NO cross-dependencies between Phases 2-6.
Teams can execute in parallel after Phase 1 completes.
```

---

## Key Decisions & Rationale

| Decision | Rationale | Status |
|----------|-----------|--------|
| 6-phase vertical structure | Derived from requirements; each phase is end-to-end (backend + frontend). Phase 1 is shared; Phases 2-6 are independent feature slices. Enables parallel team execution. | Approved |
| Phase 1: Shared Foundation | Migrations, email service, verification tokens, roles. Completed first as worked example. Only blocker for other phases. | Design complete |
| Phases 2-6: Feature Slices | Patient registration, doctor registration + approval, health profile, search, doctor profile. Each team owns their slice end-to-end. | Design complete |
| No cross-dependencies | Phase 2 doesn't need Phase 3; Phase 4 doesn't need Phase 5. All depend only on Phase 1. Enables true parallelism. | Design enforced |
| Email verification tokens | Stateless API design: JWT expires 24h, verification flag is persistent. Token is ephemeral DB entity (EmailVerificationToken), flag is User.email_verified. | Embedded in Phase 1 |
| Identical enumeration responses | Prevent email/doctor discovery attacks. Phase 1 (password reset) enforces async send, identical response. | Embedded in Phase 1 |
| Approval-state filtering at DB | Never trust frontend. All queries filter `WHERE DoctorProfile.ApprovalState = Approved` at SQL layer. Regulatory requirement (healthcare). | Embedded in Phases 3, 5, 6 |
| ReTHUS document capture | Colombian law (Ley 1164 de 2007). Captured at Phase 3 (doctor registration), verified by admin in Phase 3 (approval workflow). | Design complete |
| Vertical Slices pattern | Reuse existing: handlers for complex logic (registration, approval), inline endpoints for reads (profile, search). | Applied to all phases |

---

## Pitfalls & Mitigations (MVP Focus)

**Addressed in Success Criteria:**

1. **Email token without expiry/single-use** → Phase 1: ExpiresAt (24h), IsUsed flag, validation on every request
2. **Email enumeration** → Phase 1: Identical response on password reset, async send
3. **Unapproved doctors visible** → Phase 3 & 5: WHERE ApprovalState = Approved at SQL layer (not code)
4. **Sensitive health data unencrypted** → Phase 4 success criteria require EF Core encryption
5. **Race condition on verification** → Phase 1: Atomic transaction (set token.IsUsed + user.email_verified together)
6. **EnsureCreated schema changes fail** → Phase 1 entire goal: migrate to EF Migrations
7. **Plaintext passwords logged** → Phase 1 & 2: No logging of credentials
8. **Client-side-only validation** → All phases: Server-side FluentValidation required
9. **No approval audit trail** → Phase 3: ApprovalAudit table, timestamp, admin ID
10. **N+1 queries on search** → Phase 5: Include() for ratings/specialties, indices on (ApprovalState, Specialty, Location)

---

## Accumulated Context

### Foundation Phase (Phase 1) Technical Scope

**Entities & Infrastructure:**
- Migrations infrastructure: EF Core Migrations created, versioned, rollbackable
- EmailVerificationToken: UserId, Token, TokenType (Verification/PasswordReset), ExpiresAt, IsUsed
- User.email_verified: flag (default false), set true only after token redemption
- Role entity + scaffolding: Patient, Doctor, Admin roles seeded
- EmailService abstraction: SendAsync, SendVerificationAsync, SendPasswordResetAsync
- TokenService: Generate EmailVerificationToken (24h TTL for verification, 15min for password reset)

**Workflows Enabled:**
```
Patient Registration (Phase 2 will use):
  RegisterPatient → Create User (email_verified=false) → Generate token → Send email
  → User clicks link → Verify token → Set email_verified=true → Can now login

Doctor Registration (Phase 3 will use):
  RegisterDoctor → Create User + DoctorProfile (ApprovalState=Pending, email_verified=false)
  → Generate token → Send email → User verifies → ApprovalState remains Pending until admin approves

Admin Approval (Phase 3 will use):
  Admin views pending doctors → Clicks Approve → ApprovalState=Approved → Doctor visible in search

Password Reset (All phases):
  User clicks "Forgot Password" → Requests token → Email sent → Clicks link → Verifies token → Sets password
```

### Vertical Slice Examples (for team reference)

**Phase 2: Registro de Paciente**
```
Backend:
├─ Handler: PatientRegistrationHandler (complex: create user, generate token, send email)
├─ Endpoint: POST /api/registration/patient (inline)
├─ Validator: PatientRegistrationValidator (email unique, password strong)
└─ DTO: RegisterPatientRequest, RegisterPatientResponse

Frontend:
├─ Component: RegisterPatientComponent (form, validation, success/error states)
├─ Page: /register/patient (route)
└─ Service: PatientRegistrationService (API call)
```

**Phase 3: Registro y Aprobación de Médico**
```
Backend:
├─ Handler: DoctorRegistrationHandler (create user, doctor profile, generate token)
├─ Handler: ApproveDoctorHandler (set state, create audit, notification)
├─ Endpoint: POST /api/registration/doctor
├─ Endpoint: GET /api/admin/doctors/pending (inline, filtered)
├─ Endpoint: PUT /api/admin/doctors/{id}/approve, /reject
├─ Validator: DoctorRegistrationValidator (ReTHUS format, specialties)
└─ DTO: RegisterDoctorRequest, DoctorApprovalRequest, DoctorApprovalResponse

Frontend:
├─ Component: RegisterDoctorComponent (form + file upload for ReTHUS)
├─ Component: AdminApprovalPanelComponent (list, approve/reject buttons)
├─ Page: /register/doctor, /admin/doctors/approval
└─ Service: DoctorRegistrationService, DoctorApprovalService
```

**Phase 4: Perfil de Salud del Paciente**
```
Backend:
├─ Endpoint: GET /api/patients/me/health-profile (inline)
├─ Endpoint: PUT /api/patients/me/health-profile (inline)
├─ Entity: PatientHealthProfile (1:1 with User, encrypted fields)
└─ DTO: PatientHealthProfileRequest, PatientHealthProfileResponse

Frontend:
├─ Component: PatientHealthProfileComponent (form with sections: demographics, history, allergies, meds)
├─ Page: /patients/profile/health
└─ Service: PatientHealthProfileService
```

**Phase 5: Búsqueda de Médicos**
```
Backend:
├─ Endpoint: GET /api/doctors/search (inline, complex query with filters + approval-state)
├─ Query: WHERE ApprovalState = Approved, filters on specialty/location/name/rating/patient-count
├─ Index: (ApprovalState), (Specialty), (Location)
└─ DTO: DoctorSearchRequest, DoctorSearchResult

Frontend:
├─ Component: DoctorSearchComponent (filter form, results grid, pagination)
├─ Page: /doctors (refactored from existing Providers page)
└─ Service: DoctorSearchService
```

**Phase 6: Perfil Completo del Médico**
```
Backend:
├─ Endpoint: GET /api/doctors/{id} (inline, returns full profile + ratings)
├─ Endpoint: PUT /api/doctors/me/profile (handler, doctor-only, authenticated)
├─ Entity: DoctorProfile extended (bio, specialties, locations, contact, accepts-new-patients)
├─ Entity: DoctorRating (1:M, seeded with sample reviews)
└─ DTO: DoctorDetailResponse, DoctorProfileUpdateRequest

Frontend:
├─ Component: DoctorDetailComponent (display-only, read profile + reviews)
├─ Component: DoctorEditProfileComponent (edit-only, owner-only)
├─ Page: /doctors/{id}, /doctors/me/edit
└─ Service: DoctorService
```

---

## Database Schema Overview (Post-Phase 1)

```sql
-- Phase 1 additions/changes:
ALTER TABLE [User] ADD email_verified BIT DEFAULT 0;  -- Initially false for all

CREATE TABLE EmailVerificationToken (
  Id INT PRIMARY KEY,
  UserId INT NOT NULL,
  Token VARCHAR(255) UNIQUE NOT NULL,
  TokenType VARCHAR(50) NOT NULL,  -- 'Verification' or 'PasswordReset'
  ExpiresAt DATETIME NOT NULL,
  IsUsed BIT DEFAULT 0,
  CreatedAt DATETIME DEFAULT GETUTCDATE(),
  UsedAt DATETIME NULL,
  FOREIGN KEY (UserId) REFERENCES [User](Id)
);

-- Indices for Phase 5 & 6 search performance:
CREATE INDEX idx_DoctorProfile_ApprovalState ON DoctorProfile(ApprovalState);
CREATE INDEX idx_DoctorProfile_Specialty ON DoctorProfile(Specialty);  -- if denormalized
CREATE INDEX idx_DoctorProfile_Location ON DoctorProfile(Location);     -- if denormalized
```

---

## Blockers & Dependencies (Parallel Execution)

**Hard Dependency Chain:**
- Phase 1 must complete before any feature phase starts (Phase 1 provides shared infra)

**Parallel Execution Windows:**
- After Phase 1 merges: Teams can pick up Phases 2, 3, 4, 5, 6 in any order
- No inter-feature dependencies (Phase 2 doesn't block Phase 3, etc.)
- All feature phases merge to main, then next milestone starts

---

## Performance & Scale Assumptions (S1 MVP)

**Seeding:**
- Doctors: ~500 (static seeded data)
- Patients: ~100 (demo accounts)
- Ratings: ~1000 total (aggregated per doctor)
- Specialties: ~20
- Locations (sedes): ~10

**SLA Targets:**
- Login: <100ms
- Search (5 active filters): <100ms (with indices)
- Doctor detail: <50ms
- Registration: <500ms (includes email send async)

**Caching:** Not in S1 scope. If search becomes slow, Phase 7 (future) will add Redis.

**Database:** PostgreSQL 15 + EF Core Migrations. Connection pooling via Npgsql defaults.

---

## Confidence & Known Gaps

**High Confidence:**
- Vertical Slice pattern (proven in codebase)
- JWT + Bearer auth (existing Auth slice)
- EF Core 10 + PostgreSQL (standard)
- Angular 21 + signals (already in use)
- Email integration (SendGrid/SMTP straightforward)

**Medium Confidence (Spike During Phase):**
- Email token state machine under concurrent requests (recommend load test: 100 concurrent verifications)
- Encryption key rotation (acceptable to defer to S2)
- Search performance with 1000 doctors (run profiler during Phase 5)

**Deferred to S2:**
- Refresh token flow (auto-renew JWT without re-login)
- Email queue/retry (async failures currently unhandled)
- Doctor rating capture (only seeded in S1)
- Notification delivery (email/SMS; only in-app in S1)

---

## Team & Communication

**Execution Model:**
1. **Phase 1:** 1 team (frontend lead + backend lead) as worked example. Demonstrates GSD workflow: discuss → plan → execute → verify → PR.
2. **Phases 2-6:** 5 parallel teams (or 1 team cycling through features). Each team:
   - Reads Phase details in ROADMAP.md
   - Runs `/gsd:plan-phase N` to get detailed plan
   - Executes plan: backend handler + frontend component
   - Creates PR with backend + frontend commits
   - Merges to main

**Handoff Sequence:**
- Phase 1 → Phase 1 plan via `/gsd:plan-phase 1` → execute → PR → merge
- After merge → Phases 2-6 plans spawn in parallel (5x `/gsd:plan-phase`)
- Each feature team executes independently
- Final integration testing across all 6 phases before release

---

*State initialized: 2026-06-25*  
*Structure: Vertical MVP for parallel feature team execution*  
*Last updated: 2026-06-25 after roadmap regeneration*
