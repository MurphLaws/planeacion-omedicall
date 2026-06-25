# OmedicAll Sprint 1 Roadmap

**Created:** 2026-06-25  
**Milestone:** Sprint 1 (User Onboarding, Profiles, Extended Search)  
**Granularity:** Standard (6 phases)  
**Coverage:** 25/25 v1 requirements mapped

---

## Phases

- [ ] **Phase 1: Persistent Schema & Auth Infrastructure** - Foundation for user registration and email verification
- [ ] **Phase 2: Email Service Integration** - Enable transactional email for verification and password recovery
- [ ] **Phase 3: User Registration & Roles** - Patient and doctor self-registration with role assignment
- [ ] **Phase 4: Email Verification & Password Reset** - Stateless token-based verification and account recovery
- [ ] **Phase 5: Doctor Approval Workflow & Patient Profiles** - Admin approval gates doctor visibility; patient health record capture
- [ ] **Phase 6: Extended Search, Doctor Profiles & Ratings** - Searchable doctor directory with approval-state filtering and detailed profiles

---

## Phase Details

### Phase 1: Persistent Schema & Auth Infrastructure

**Goal:** Migrate database schema from EnsureCreated to EF Core Migrations; extend JWT to carry email-verified state and prepare token infrastructure.

**Mode:** mvp

**Depends on:** Nothing (foundation)

**Requirements:** FND-01

**Success Criteria** (what must be TRUE):
1. Database migrations can be created, applied, and rolled back safely without data loss
2. New database schema can evolve in production with migration history
3. JWT tokens carry email_verified claim so frontend knows if user must verify email
4. EmailVerificationToken entity exists with UserId, Token, TokenType, ExpiresAt, IsUsed columns
5. Demo/seeded data restores successfully after schema changes

**Plans:** TBD

---

### Phase 2: Email Service Integration

**Goal:** Abstract email delivery; configure email provider (SendGrid/SMTP); enable verification and password reset emails.

**Mode:** mvp

**Depends on:** Phase 1

**Requirements:** AUTH-03, AUTH-05 (infrastructure enablers)

**Success Criteria** (what must be TRUE):
1. Email service abstraction sends verification emails with one-time token links
2. Email service sends password reset emails with expiry-bound tokens
3. Identical response returned whether email exists or not (no enumeration)
4. Email sending is asynchronous and doesn't block registration endpoint
5. Development environment has fallback email sender (logging or in-memory) so team can work offline

**Plans:** TBD

---

### Phase 3: User Registration & Roles

**Goal:** Enable patient and doctor self-registration; create users with appropriate roles; capture ReTHUS document for doctors.

**Mode:** mvp

**Depends on:** Phase 1, Phase 2

**Requirements:** AUTH-01, AUTH-02

**Success Criteria** (what must be TRUE):
1. Patient can register with email, password, and full name; account created in unverified state
2. Doctor can register with email, password, full name, specialties, and ReTHUS registration document; account created in unverified state with Pending approval status
3. User role (Patient/Doctor) assigned at registration; visible in JWT claims and queries
4. Passwords are hashed with BCrypt before storage; plaintext never logged
5. Email uniqueness constraint enforced at database and validated server-side; duplicate registration attempt returns 400 with message (not 409)
6. Both registration forms have server-side validation: email format, password strength (min 12 chars, uppercase, digit, special char), required fields

**Plans:** TBD

---

### Phase 4: Email Verification & Password Reset

**Goal:** Verify email ownership via one-time tokens; block login until email verified; enable password recovery via secure reset links.

**Mode:** mvp

**Depends on:** Phase 3

**Requirements:** AUTH-03, AUTH-04, AUTH-05

**Success Criteria** (what must be TRUE):
1. User receives email with verification link containing token; link expires after 24 hours
2. Verification token is single-use: once redeemed, cannot be used again (UsedAt flag prevents replay)
3. Unverified user attempting login receives 403 Forbidden with message "Please verify your email"
4. Password reset request sends secure token valid for 15 minutes; identical response sent whether user exists or not
5. Password reset confirms token validity, expiry, and single-use status before accepting new password
6. User cannot log in with old password after reset completes
7. Race conditions prevented: concurrent verification requests on same token result in only one succeeding (transaction isolation)
8. No sensitive data (tokens, passwords) logged in application logs

**Plans:** TBD

---

### Phase 5: Doctor Approval Workflow & Patient Profiles

**Goal:** Gate doctor visibility until admin approves; enable patients to record medical history, allergies, and medications.

**Mode:** mvp

**Depends on:** Phase 3, Phase 4

**Requirements:** ADMN-01, ADMN-02, ADMN-03, PROF-01, PROF-02, PROF-03, PROF-04

**Success Criteria** (what must be TRUE):
1. Doctor registration creates DoctorProfile with ApprovalState=Pending; unapproved doctors do not appear in any public listing
2. Admin can view list of pending doctors including their email, name, specialties, and ReTHUS document for verification
3. Admin can approve a doctor (state → Approved) and doctor receives notification; doctor then appears in directory
4. Admin can reject a doctor (state → Rejected) and doctor receives notification; rejected doctor can re-apply
5. Patient can enter medical history, allergies (with severity), and current medications; data persists and can be edited
6. Patient profile data is encrypted at rest using EF Core value converters; encryption keys stored in secrets manager
7. Approval-state filtering happens at database layer (WHERE clause), never in frontend code
8. Audit trail exists for every approval/rejection decision: admin ID, decision, timestamp, optional reason

**Plans:** TBD

**UI hint**: yes

---

### Phase 6: Extended Search, Doctor Profiles & Ratings

**Goal:** Deliver searchable doctor directory with approval-state filtering, extended search filters, and doctor detail pages with ratings.

**Mode:** mvp

**Depends on:** Phase 5

**Requirements:** SRCH-01, SRCH-02, SRCH-03, SRCH-04, SRCH-05, SRCH-06, SRCH-07, DOC-01, DOC-02, DOC-03, DOC-04, DOC-05

**Success Criteria** (what must be TRUE):
1. Doctor search endpoint accepts filters: specialty, location, name, acceptsNewPatients, minRating; returns only approved doctors
2. Search results include doctor name, specialties, locations, average rating, patient count, accepts-new-patients flag
3. Results can be sorted by rating or patient count; frontend pagination supported via limit/offset
4. Unapproved doctors never appear in search results, even if querying API directly (enforced in database WHERE clause)
5. Doctor detail page displays bio, specialties, locations, contact info, accepts-new-patients, average rating, and seeded review list
6. Doctor detail page displays ReTHUS registration document number as compliance credential (visible to patients)
7. Search returns results in <100ms for 1000 doctors with 5 active filters (no N+1 queries; ratings/specialties preloaded)
8. Frontend displays a "Médicos Aprobados" badge to give patients confidence in directory legitimacy

**Plans:** TBD

**UI hint**: yes

---

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Persistent Schema & Auth Infrastructure | 0/5 | Not started | - |
| 2. Email Service Integration | 0/5 | Not started | - |
| 3. User Registration & Roles | 0/6 | Not started | - |
| 4. Email Verification & Password Reset | 0/8 | Not started | - |
| 5. Doctor Approval Workflow & Patient Profiles | 0/8 | Not started | - |
| 6. Extended Search, Doctor Profiles & Ratings | 0/8 | Not started | - |

---

## Coverage

**v1 Requirements Mapped:**

| Requirement | Phase | Category |
|-------------|-------|----------|
| FND-01 | 1 | Foundation |
| AUTH-01 | 3 | Authentication |
| AUTH-02 | 3 | Authentication |
| AUTH-03 | 2, 4 | Authentication |
| AUTH-04 | 4 | Authentication |
| AUTH-05 | 2, 4 | Authentication |
| PROF-01 | 5 | Patient Health Profile |
| PROF-02 | 5 | Patient Health Profile |
| PROF-03 | 5 | Patient Health Profile |
| PROF-04 | 5 | Patient Health Profile |
| ADMN-01 | 5 | Doctor Approval |
| ADMN-02 | 5 | Doctor Approval |
| ADMN-03 | 5 | Doctor Approval |
| SRCH-01 | 6 | Doctor Search |
| SRCH-02 | 6 | Doctor Search |
| SRCH-03 | 6 | Doctor Search |
| SRCH-04 | 6 | Doctor Search |
| SRCH-05 | 6 | Doctor Search |
| SRCH-06 | 6 | Doctor Search |
| SRCH-07 | 6 | Doctor Search |
| DOC-01 | 6 | Doctor Profile |
| DOC-02 | 6 | Doctor Profile |
| DOC-03 | 6 | Doctor Profile |
| DOC-04 | 6 | Doctor Profile |
| DOC-05 | 6 | Doctor Profile |

**Coverage: 25/25 ✓**

---

## Architecture Notes

**Vertical Slices Pattern:** Each phase adds new feature slices (Registration, EmailVerification, PatientProfile, DoctorApproval, Search) that follow existing patterns: handlers for complex logic, inline endpoints for reads/filters, shared OmedicallDbContext.

**Backend Layers:**
- Phase 1: Infrastructure (migrations, DbContext extensions)
- Phases 2–6: Feature slices (handlers, endpoints, validators, DTOs)

**Frontend Layers:**
- Phase 3: RegisterPatient, RegisterDoctor components
- Phase 4: VerifyEmail, PasswordReset components
- Phase 5: PatientHealthProfile component; AdminApproval component
- Phase 6: DoctorSearch (refactored), DoctorDetail components; updated routes/guards

**Critical Security Patterns Woven In:**
- Email verification tokens with expiry + single-use enforcement (Phase 4 success criteria)
- Identical responses for email enumeration prevention (Phase 2 success criteria)
- Approval-state filtering at DB layer, never frontend (Phase 5, 6 success criteria)
- Health data encryption at rest using EF Core converters (Phase 5 success criteria)
- Audit trail for approval decisions (Phase 5 success criteria)
- Transaction isolation for race condition prevention (Phase 4 success criteria)
- ReTHUS document capture at registration, verified by admin (Phase 3, 5 success criteria)

---

## Backlog

Ideas no secuenciadas, fuera del milestone activo (Sprint 1). Promueve con `/gsd:review-backlog` cuando estén listas.

### Phase 999.1: Crear y calificar reseñas de médicos (BACKLOG)

**Goal:** [Captured for future planning] — El paciente puede crear una reseña y calificar a un médico que lo atendió (contraparte de captura de DOC-04, que en S1 solo muestra ratings sembrados).
**Requirements:** REV-01
**Plans:** 0 plans

Plans:
- [ ] TBD (promote with /gsd:review-backlog when ready)

### Phase 999.2: Reserva y agendamiento de citas (BACKLOG)

**Goal:** [Captured for future planning] — El paciente puede reservar una cita con un médico desde el directorio (extiende CU-04/CU-07 con "acepta pacientes nuevos").
**Requirements:** APPT-01
**Plans:** 0 plans

Plans:
- [ ] TBD (promote with /gsd:review-backlog when ready)

### Phase 999.3: Flujo de refresh token de sesión (BACKLOG)

**Goal:** [Captured for future planning] — Renovar la sesión sin re-login usando la entidad RefreshToken existente (extiende la infraestructura de auth de las fases 1-4).
**Requirements:** AUTH-06
**Plans:** 0 plans

Plans:
- [ ] TBD (promote with /gsd:review-backlog when ready)

### Phase 999.4: Configurar API_BASE por entorno (BACKLOG)

**Goal:** [Captured for future planning] — Eliminar el hardcode de `API_BASE` a localhost en el frontend y resolverla por entorno/build, para poder desplegar las features del roadmap (deuda técnica del mapa de código).
**Requirements:** TBD
**Plans:** 0 plans

Plans:
- [ ] TBD (promote with /gsd:review-backlog when ready)

### Phase 999.5: Verificación de expiración de JWT en cliente (BACKLOG)

**Goal:** [Captured for future planning] — Parsear `exp` del JWT en el cliente, hacer auto-logout y manejar 401 al expirar el token (deuda técnica del mapa de código; complementa la auth de S1).
**Requirements:** TBD
**Plans:** 0 plans

Plans:
- [ ] TBD (promote with /gsd:review-backlog when ready)

---

*Roadmap created: 2026-06-25*
