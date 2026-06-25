# Research Summary: OmedicAll Sprint 1

**Domain:** Healthcare provider directory with patient/provider onboarding and search  
**Researched:** 2026-06-25  
**Overall Confidence:** HIGH

---

## Executive Summary

Sprint 1 executes the core onboarding and directory discovery flows for OmedicAll using the existing Vertical Slice Architecture + EF Core + Angular Signals stack, adding zero new major dependencies. The architecture is **additive only**: six new feature slices (Registration, EmailVerification, PatientProfile, DoctorProfile, DoctorApproval, Search) layer cleanly onto the existing Auth + Catalog + Providers infrastructure.

**Key insight:** Email verification in a stateless JWT API requires ephemeral token state in the database (separate from JWT), then persists the verification flag to User.email_verified. Doctor approval is implemented as an enum state (Pending/Approved/Rejected) on DoctorProfile, queryable in all read paths. Both patterns reuse existing Vertical Slice structure (handlers for complex logic, inline endpoints for reads/filters).

**Build sequence:** Auth extensions → Email infrastructure → Registration → Verification → Profile entities → Approval workflow → Search/detail pages. Total estimated build time: 8–10 sprints (3-week iterations), assuming 5 FTE backend + 3 FTE frontend.

---

## Key Findings

### Stack
**Recommendation:** Keep all existing tech (ASP.NET Core 10 Minimal APIs, EF Core 10 with EnsureCreated, Angular 21 standalone signals, JWT Bearer). Add SendGrid for email delivery (free tier); no other dependencies needed.  
**Why:** Existing patterns are proven, well-integrated. Email is the only cross-cutting addition; SendGrid is minimal, reliable, free for MVP.

### Architecture
**Recommendation:** Implement six new feature slices under `Features/` (Registration, EmailVerification, PatientProfile, DoctorProfile, DoctorApproval, Search). Add four new entities to EF Core: EmailVerificationToken, PatientHealthProfile, DoctorRating, and ApprovalState enum on DoctorProfile.  
**Why:** Slices own their DTOs and endpoints; shared entities live in Domain + DbContext. Handlers for registration (multi-table, sends email), verification (token validation), approval (emits notification). Inline endpoints for all reads/filters (search, profile detail). No circular dependencies; all slices depend only on Infrastructure + Domain.

### Features
**Recommendation:** Six new features in Sprint 1 (patient registration, doctor registration, email verification, health profile, approval workflow, extended search). All are table stakes except health profile (SHOULD priority, but unblocks patient value on day 1).  
**Why:** Registration + verification + approval = gating for visibility (approved doctors only appear in directory). Search + profile detail = patient core workflow (find doctor, see reviews/bio, contact). Health profile = nice-to-have but adds patient stickiness.

### Pitfalls
**Critical:** Email verification state vs. JWT state (token expires 24h, but verification flag is persistent). Doctor approval visibility (only approved doctors in directory — must be enforced in ALL queries). EnsureCreated schema changes (new entities are safe; modifications to existing columns can break if not nullable/have defaults).  
**Moderate:** Hardcoded API_BASE in frontend (locks build to localhost — fix before production). No token expiry check on client (user sees stale data if token expires server-side). No refresh token mechanism (S2 feature, acceptable for S1).

---

## Implications for Roadmap

Suggested phase structure and ordering:

### Phase 1: Auth Infrastructure Extensions (Weeks 1–2)
**Goal:** Enable JWT to carry email-verified state; add EmailVerificationToken entity.  
**Deliverables:**
- EmailVerificationToken entity + 1:M relationship to User
- User.email_verified flag (default false)
- JwtTokenService includes `email_verified` claim

**Addresses:** CU-01 prerequisite (infrastructure for verification tokens)  
**Avoids:** Building registration before token scaffold exists

---

### Phase 2: Email Service Integration (Weeks 1–2, parallel with Phase 1)
**Goal:** Plug in email provider; abstract EmailService interface.  
**Deliverables:**
- EmailService abstraction (SendAsync, SendVerificationAsync, SendPasswordResetAsync)
- SendGrid integration (or SMTP via MailKit)
- appsettings config + seeded test email for dev

**Addresses:** CU-01, CU-02, password reset enablers  
**Avoids:** Registering users without ability to send verification emails

---

### Phase 3: Patient Registration (Weeks 2–3)
**Goal:** Self-serve patient signup with email + password.  
**Deliverables:**
- PatientRegistrationHandler (creates User + Patient role, generates token, sends email)
- PatientRegistrationValidator (email unique, password strong)
- POST /api/registration/patient endpoint
- Frontend RegisterPatientComponent (form, validation, error display)

**Addresses:** CU-01  
**Avoids:** Approval workflow (patients don't need approval) **Query optimization:** Index on `User.Email`

---

### Phase 4: Email Verification (Weeks 3–4)
**Goal:** Verify email ownership; block unverified login.  
**Deliverables:**
- VerifyEmailHandler (token lookup, expiry check, mark used, set User.email_verified)
- SendPasswordResetHandler, ConfirmPasswordResetHandler (reuse token infra)
- POST /api/email/verify, POST /api/email/password-reset/request, POST /api/email/password-reset/confirm
- LoginHandler checks User.email_verified (return 403 if not)
- Frontend VerifyEmailComponent, PasswordResetComponent

**Addresses:** CU-01 completion + password reset infrastructure  
**Avoids:** Unverified accounts cluttering user base

---

### Phase 5: Doctor Registration & Approval State (Weeks 4–5)
**Goal:** Doctors self-register; admin approves before visibility.  
**Deliverables:**
- DoctorRegistrationHandler (creates User + Doctor role + DoctorProfile with ApprovalState=Pending)
- DoctorRegistrationValidator (license number format, specialty multi-select)
- Add ApprovalState enum to DoctorProfile (Pending, Approved, Rejected)
- POST /api/registration/doctor endpoint
- Seed demo doctors with mixed approval states
- Frontend RegisterDoctorComponent

**Addresses:** CU-02 registration step  
**Avoids:** Unapproved doctors appearing in directory **Query optimization:** Index on `DoctorProfile.ApprovalState`

---

### Phase 6: Doctor Approval Admin Workflow (Weeks 5–6)
**Goal:** Admin panel to approve/reject pending doctors; trigger notifications.  
**Deliverables:**
- ApproveDoctorHandler (load doctor, set state, create notification for doctor)
- DoctorApprovalEndpoints: GET /api/admin/doctors/pending, PUT /api/admin/doctors/{id}/approve, PUT /api/admin/doctors/{id}/reject
- AdminApprovalComponent (list pending, buttons for approve/reject, real-time reload)
- Add role guard: `RequireAuthorization("Admin")` on approval endpoints

**Addresses:** CU-02 approval step  
**Avoids:** Incomplete doctors visible to patients; admin unable to reject bad actors

---

### Phase 7: Patient Health Profile (Weeks 6–7)
**Goal:** Patients record medical history, allergies, current meds.  
**Deliverables:**
- PatientHealthProfile entity (1:1 with User)
- Update DbContext with DbSet + fluent config
- GET /api/patients/me/health-profile, PUT /api/patients/me/health-profile endpoints (inline)
- Seed demo profiles for test patients
- Frontend PatientHealthProfileComponent (form with textarea for history/allergies/meds)

**Addresses:** CU-03 (patient profile feature)  
**Avoids:** Clinic intake friction; enables doctor to see patient context before visit

---

### Phase 8: Doctor Profile Enhancement & Ratings (Weeks 7–8)
**Goal:** Display doctor bio, specialties, ratings on detail page.  
**Deliverables:**
- Add fields to DoctorProfile: bio, acceptsNewPatients (boolean, default true)
- DoctorRating entity (1:M with DoctorProfile)
- Add computed properties: DoctorProfile.AverageRating, RatingCount
- GET /api/doctors/{id}/profile, PUT /api/doctors/me/profile endpoints
- Seed demo doctors with ratings; frontend displays bio + specialties + average rating + review list

**Addresses:** CU-07 (doctor profile display + reviews)  
**Avoids:** Empty doctor profiles; patients have no data to evaluate

---

### Phase 9: Extended Doctor Search (Weeks 8–9)
**Goal:** Filterable doctor directory with approval-state gating.  
**Deliverables:**
- GET /api/doctors/search?specialty=X&location=Y&name=Z&minRating=4&acceptsNewPatients=true
- Complex EF query: filter by ApprovalState=Approved, apply filters, include ratings for averaging
- DoctorSearchComponent (filter form + doctor grid, httpResource with computed deps)
- Refactor existing Providers list to use new search endpoint

**Addresses:** CU-04 (extended search)  
**Avoids:** Browsing all doctors; patients can't find right specialist  
**Query optimization:** Index on (ApprovalState, Specialty, Location); avoid N+1 with `.Include(dp => dp.Ratings)`

---

### Phase 10: Integration & Testing (Weeks 9–10)
**Goal:** E2E workflows, seeded demo data, production hardening.  
**Deliverables:**
- E2E tests: patient register → verify → login → view profile → search → view doctor detail
- E2E tests: doctor register → await approval → appear in search
- Admin E2E: approve/reject doctors
- Load test search endpoint (100 doctors, 5 filters, 100 concurrent searches)
- Security review: email uniqueness constraint, token expiry, approval-state queries
- Deploy to staging; test email flow

**Addresses:** All CUs  
**Avoids:** Production bugs, approval state leaks, unverified accounts

---

## Phase Ordering Rationale

1. **Auth infrastructure first** (Phase 1) — all downstream features need JWT + token framework
2. **Email second** (Phase 2) — critical blocker; both registration paths depend on it
3. **Patient registration** (Phase 3) — simplest onboarding; validates handler pattern
4. **Verification** (Phase 4) — completes patient flow; enables password reset
5. **Doctor registration** (Phase 5) — introduces ApprovalState; requires Phase 3/4 pattern
6. **Approval workflow** (Phase 6) — makes doctors visible; admin-only, low user-facing risk
7. **Health profile** (Phase 7) — independent of doctor features; enhances patient value
8. **Doctor profile + ratings** (Phase 8) — prepares data for search display
9. **Search refinement** (Phase 9) — final UX feature; all entities ready
10. **Testing + integration** (Phase 10) — validates all flows work together

## Research Flags for Phases

**Phase 1–2:** Standard patterns (JWT + email service), no deeper research needed.

**Phase 3–4:** **Registration handlers** — recommended to draft one (PatientRegistrationHandler) before full build to validate DI wiring, token generation, email send sequencing. Spending 4 hours on a spike will reveal assumptions.

**Phase 5:** **Doctor approval state — enum vs. separate table** — current plan uses enum (Pending/Approved/Rejected) on DoctorProfile. If future sprints add approval reason/timestamp/admin comment, may need dedicated ApprovalLog entity. Acceptable as-is for S1; revisit in S2 planning.

**Phase 6:** **Notification triggering** — current plan calls Notifications slice (existing) to emit approval notification. Verify that Notifications slice supports arbitrary notification types (not just dashboard-only).

**Phase 7:** **Health profile JSON serialization** — MedicalHistory, Allergies, CurrentMedications stored as JSON strings in PostgreSQL. Consider: fixed schema (class per field) vs. dynamic JSON (flexible but harder to query). Current plan is dynamic JSON; revisit if advanced filtering needed in S2.

**Phase 8:** **Rating aggregation caching** — DoctorProfile.AverageRating computed on every read from RatingCount. If doctors have 1000+ ratings, consider caching in Redis (S2 feature). Acceptable as-is for S1 (assume <100 ratings per doctor).

**Phase 9:** **Search performance** — GET /api/doctors/search with 5 filters + included ratings. **Recommended spike:** Run 1000-doctor dataset with profiler, ensure sub-100ms response. If slow, add database indices and/or implement pagination + aggregation caching.

**Phase 10:** **E2E email verification link handling** — verify email link format (token + userId in query params) works across all environments (dev, staging, prod). Consider: short-lived (12h) vs. longer tokens (24h), one-time-use (current) vs. reusable, resend link UI (S1 nice-to-have).

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| **Stack** | HIGH | All tech already in project; SendGrid is minimal, proven |
| **Architecture** | HIGH | Vertical Slice pattern established; new slices follow existing Auth/Catalog model |
| **Features** | HIGH | CUs well-defined in PROJECT.md; dependencies clear |
| **Build Order** | HIGH | Sequential dependencies validated (Phase N depends only on Phase N-1) |
| **Pitfalls** | MEDIUM | Email token state machine (token expires vs. flag persistent) is subtle; needs careful testing |

---

## Gaps to Address Later

**S1 (acceptable deferred):**
- Token refresh endpoint (clients can't auto-refresh expired token — S2)
- Email queue/retry (synchronous only; if SendGrid fails, user doesn't know to retry — S2)
- Doctor rating capture (seeded only; patients can't rate — S2)
- Appointment/messaging (out of scope)

**Post-S1 improvements:**
- Structured logging (Serilog) + log aggregation
- Unit + integration test suite (currently no automated tests)
- Migrate from EnsureCreated to EF Migrations (schema versioning)
- Cache doctor search results in Redis
- Implement refresh token flow (long-lived tokens in localStorage are vulnerable)

---

**Research Complete:** 2026-06-25
