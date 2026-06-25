# OmedicAll Sprint 1 — Project State

**Date:** 2026-06-25  
**Milestone:** Sprint 1  
**Current Phase:** 1 (Persistent Schema & Auth Infrastructure)

---

## Project Reference

**Core Value:** Un paciente puede encontrar al médico adecuado —filtrando por lo que le importa y viendo un perfil confiable— y registrarse para empezar a usar la plataforma.

**Current Focus:** Establishing persistent schema via EF Core Migrations, setting up token infrastructure for email verification and password recovery, and preparing JWT to carry email-verified state.

**Stack:**
- Backend: .NET 10 + ASP.NET Core Minimal APIs + EF Core 10 + PostgreSQL (Npgsql)
- Frontend: Angular 21 + NgRx Signals + httpResource + standalone components
- Existing Patterns: Vertical Slices (backend), standalone feature components (frontend), JWT Bearer auth (stateless)

---

## Current Position

| Aspect | Value |
|--------|-------|
| **Roadmap** | Created; 6 phases, 25/25 requirements mapped |
| **Phase** | 1 of 6 |
| **Phase Status** | Awaiting implementation |
| **Plans** | Not yet generated (pending `/gsd:plan-phase 1`) |
| **Progress** | 0% (planning complete, execution pending) |

**Next Steps:**
1. Create Phase 1 plan via `/gsd:plan-phase 1`
2. Build FND-01: Migrate to EF Core Migrations + extend JWT + EmailVerificationToken entity
3. Validate migrations apply cleanly on dev + test databases

---

## Key Decisions & Rationale

| Decision | Rationale | Status |
|----------|-----------|--------|
| 6-phase structure (not 7 or 5) | Natural delivery boundaries: migrations → email → registration → verification → approval+profiles → search+detail. Standard granularity (5-8 phases); this maps cleanly. | Approved |
| Email verification tokens separate from JWT | Stateless API design: JWT expires 24h but email verification is persistent flag. Token is ephemeral DB entity, flag is user property. | Applied in Phase 1 entity design |
| Identical enumeration responses | Prevent attackers from discovering registered emails/doctors by timing or error messages. Phase 2 enforces identical response, async send. | Embedded in Phase 2 success criteria |
| Approval-state filtering at DB layer | Never trust frontend to enforce; filter `WHERE DoctorProfile.ApprovalState = Approved` in all queries. Regulatory risk (healthcare directory). | Embedded in Phase 5 & 6 success criteria |
| Health data encryption at rest | HIPAA-adjacent compliance; EF Core value converters + secrets manager for keys. Phase 5. | Embedded in Phase 5 success criteria |
| ReTHUS document capture at registration | Colombian law (Ley 1164 de 2007); doctors must have registration credential. Captured in Phase 3, verified by admin in Phase 5. | Embedded in Phase 3 & 5 success criteria |
| Vertical Slices for all phases | Reuse existing pattern: handlers for complex logic, inline for reads. New slices: Registration, EmailVerification, PatientProfile, DoctorApproval, Search. | Applied in Phase structure |
| No refresh token flow in S1 | Acceptable deferral; JWT carries user role but doesn't auto-refresh. Phase 4 allows manual password recovery. | Noted in Phase 4 scope |

---

## Pitfalls & Mitigations

**Critical Pitfalls Addressed in Success Criteria:**

1. **Email Verification Token Without Expiry/Single-Use** → Phase 4 success criteria require ExpiresAt, IsUsed, validation on every request
2. **Email Enumeration** → Phase 2 success criteria require identical response, async send
3. **Unapproved Doctors Visible** → Phase 5 & 6 success criteria require DB-layer filtering
4. **Sensitive Health Data Unencrypted** → Phase 5 success criteria require EF Core encryption + HTTPS
5. **Race Condition on Verification** → Phase 4 success criteria require transaction isolation
6. **EnsureCreated Schema Change Trap** → Phase 1 is entire goal (migrate to Migrations)
7. **Plaintext Passwords in Logs** → Phase 3 & 4 success criteria require no logging of credentials
8. **Client-Side-Only Validation** → Phase 3 success criteria require server-side FluentValidation
9. **No Approval Audit Trail** → Phase 5 success criteria require ApprovalAudit table + logging
10. **N+1 Queries on Search** → Phase 6 success criteria specify sub-100ms response via preloading

---

## Accumulated Context

### Email Verification State Machine

```
User Registration
├─ Creates User with email_verified = false
├─ Generates EmailVerificationToken (ExpiresAt = now + 24h, IsUsed = false)
└─ Sends email with link

Email Link Click
├─ User navigates to /verify-email?token=X&userId=Y
├─ Frontend POST /api/email/verify { userId, token }
├─ Backend validates:
│  ├─ Token exists and belongs to user
│  ├─ Token not yet used (IsUsed = false)
│  ├─ Token not expired (ExpiresAt >= now)
│  └─ Atomic transaction: set token.IsUsed = true, user.email_verified = true
└─ Frontend redirects to /login

Login Attempt
├─ User enters credentials
├─ LoginHandler checks user.email_verified
└─ If false → return 403 "Please verify email"; if true → issue JWT with email_verified claim
```

### Doctor Approval State Machine

```
Doctor Registration
└─ Creates DoctorProfile with ApprovalState = Pending

Admin Reviews
├─ Admin views GET /api/admin/doctors/pending
├─ Sees email, name, specialties, ReTHUS document
└─ Chooses Approve or Reject

Approve Path
├─ PUT /api/admin/doctors/{id}/approve
├─ Sets ApprovalState = Approved
├─ Creates Notification for doctor
├─ Creates ApprovalAudit (admin, decision, timestamp)
└─ Doctor now appears in search: WHERE ApprovalState = Approved

Reject Path
├─ PUT /api/admin/doctors/{id}/reject
├─ Sets ApprovalState = Rejected
├─ Creates Notification for doctor
├─ Creates ApprovalAudit (admin, decision, timestamp)
└─ Doctor cannot appear in search; can re-apply
```

### Patient Health Profile Structure

```
PatientHealthProfile (1:1 with User)
├─ MedicalHistory (JSON, encrypted)
├─ Allergies (JSON, encrypted, includes severity)
├─ CurrentMedications (JSON, encrypted)
├─ EmergencyContact (name)
├─ EmergencyPhone (phone)
└─ UpdatedAt (timestamp)

Encryption:
  - EF Core value converters on MedicalHistory, Allergies, CurrentMedications
  - Encryption key from Azure Key Vault / AWS Secrets Manager (never in code)
  - Transparent: user sees plaintext in UI, encrypted in DB
```

### Search Query Optimization

```
GET /api/doctors/search?specialty=X&location=Y&name=Z&minRating=4&acceptsNewPatients=true

Query Structure:
├─ Filter WHERE ApprovalState = Approved (security)
├─ Include(u => u.DoctorProfile.Ratings) (avoid N+1)
├─ Include(u => u.DoctorProfile.Specialties) (avoid N+1)
├─ Include(u => u.DoctorProfile.Locations) (avoid N+1)
├─ Select() projection to DTO (avoid unused fields)
├─ AsNoTracking() (read-only, faster)
└─ Indices: (ApprovalState), (Specialty), (Location)
```

---

## Blockers & Dependencies

**None at Planning stage.** All 6 phases have clear, sequential dependencies:
- Phase 1 (migrations) must complete before Phase 2 (email service)
- Phase 2 (email) must complete before Phase 3 (registration)
- Phase 3 (registration) must complete before Phase 4 (verification)
- Phases 4 & 5 have no hard blocker on each other (can be parallel if team capacity allows)
- Phase 6 (search/detail) depends on Phase 5 (approval + ratings)

---

## Performance & Scale Assumptions

**For S1 MVP:**
- Doctors: ~500 seeded (no capture/creation yet)
- Patients: ~100 seeded
- Ratings: ~1000 (aggregated)
- Search: target <100ms with 5 filters active

**Caching:** Not implemented in S1. If search becomes slow in production, Phase 7 (future) will add Redis caching.

**Database:** PostgreSQL 15 with EF Core Migrations for versioning. No sharding needed for S1 scope.

---

## Confidence & Known Gaps

**High Confidence Areas:**
- Vertical Slice pattern (already proven in codebase)
- JWT + Bearer auth (existing Auth slice)
- EF Core 10 + PostgreSQL (standard stack)
- Angular 21 + signals + httpResource (already in use)

**Medium Confidence (Spike Recommended During Phase):**
- Email token state machine under concurrent requests (test race conditions)
- Encryption key rotation strategy (acceptable for S1 to defer)
- Search performance with 1000 doctors (run profiler during Phase 6)

**Deferred to S2:**
- Refresh token flow (auto-renew sessions without re-login)
- Email queue/retry (async send failures currently unhandled)
- Doctor rating capture (only seeded in S1)
- Notification delivery channels (email/SMS, only in-app in S1)

---

## Communication & Continuity

**Handoff to `/gsd:plan-phase 1`:**
This roadmap is the contract. Phase 1 plan will decompose FND-01 into executable plans. Each plan specifies must_haves (migrations created, DTOs defined, tests passing), assumptions (EnsureCreated can be safely removed), and dependencies (backup prod data before migration).

**Session Continuity:**
If roadmap is approved, use `/gsd:plan-phase 1` immediately to begin Phase 1 work. STATE.md will be updated at each phase transition with current progress, decisions made, and new context learned.

---

*State initialized: 2026-06-25*
