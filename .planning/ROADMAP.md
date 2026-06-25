# OmedicAll Sprint 1 — Roadmap

**Created:** 2026-06-25  
**Milestone:** Sprint 1 (Onboarding, Profiles, Extended Search)  
**Granularity:** Standard (6 phases)  
**Mode:** MVP (Vertical Slices, Parallel Feature Teams)  
**Coverage:** 25/25 v1 requirements mapped

---

## Phases

- [ ] **Phase 1: Fundación** - Shared infrastructure: EF Migrations, email service, verification tokens, role scaffolding
- [ ] **Phase 2: Registro de Paciente** - Patient self-registration with email verification end-to-end
- [ ] **Phase 3: Registro y Aprobación de Médico** - Doctor self-registration, ReTHUS document, admin approval workflow end-to-end
- [ ] **Phase 4: Perfil de Salud del Paciente** - Patient health history, allergies, medications, demographics end-to-end
- [ ] **Phase 5: Búsqueda de Médicos** - Extended doctor search with filters, approval-state gating end-to-end
- [ ] **Phase 6: Perfil Completo del Médico** - Doctor bio, education, specialties, ratings, ReTHUS display end-to-end

---

## Phase Details

### Phase 1: Fundación

**Goal:** Establish shared infrastructure (EF Migrations, email service, verification tokens, role scaffolding) enabling all feature phases to execute independently.

**Mode:** mvp

**Depends on:** Nothing (foundation phase)

**Requirements:** FND-01, AUTH-03, AUTH-04, AUTH-05

**Success Criteria** (what must be TRUE):
1. EF Core Migrations successfully created, applied to database, and reversible without data loss
2. EmailVerificationToken entity persists with UserId, Token, TokenType (Verification/PasswordReset), ExpiresAt, IsUsed columns
3. Email service abstraction sends verification and password-reset emails asynchronously (SendGrid or SMTP configured)
4. User.email_verified flag defaults false; set to true only after successful token redemption
5. Verification token is single-use and expires after 24 hours; redeemed tokens cannot be reused
6. Password reset token valid for 15 minutes; identical response returned for existing/non-existing emails (no enumeration)
7. Patient, Doctor, Admin roles seeded in database; User entity has Roles relationship
8. LoginHandler rejects unverified accounts with 403 Forbidden; verified users proceed normally

**Plans:** TBD

---

### Phase 2: Registro de Paciente

**Goal:** Patients can self-register with email and password, receive verification email, and log in after verification end-to-end.

**Mode:** mvp

**Depends on:** Phase 1

**Requirements:** AUTH-01

**Success Criteria** (what must be TRUE):
1. Patient fills registration form (email, password, full name); submits via POST /api/registration/patient
2. Server validates: email format, password strength (min 8 chars, uppercase, digit), email not duplicate
3. User created with email_verified=false, Patient role assigned, verification token generated and emailed
4. Patient receives email with one-time verification link (expires 24h); link contains token + userId query params
5. Patient clicks link, verification endpoint redeems token, sets email_verified=true, marks token as used
6. Patient logs in with verified email; unverified account login is rejected (403)
7. Frontend shows success message: "Account created! Please check your email to verify." then redirects to verify form
8. Resend verification link feature available (optional: Phase 2.1)

**Plans:** TBD

**UI hint:** yes

---

### Phase 3: Registro y Aprobación de Médico

**Goal:** Doctors can self-register with ReTHUS professional number; admin approves visibility; both independent of patient features.

**Mode:** mvp

**Depends on:** Phase 1

**Requirements:** AUTH-02, ADMN-01, ADMN-02, ADMN-03

**Success Criteria** (what must be TRUE):
1. Doctor fills registration form (email, password, full name, specialties multi-select, ReTHUS number); submits via POST /api/registration/doctor
2. Server validates: email format, password strength, email not duplicate, specialties array non-empty, ReTHUS format valid
3. User created with email_verified=false, Doctor role assigned; DoctorProfile created with ApprovalState=Pending
4. Doctor receives verification email same as patient; must verify email to proceed
5. Admin can view list of pending doctors: GET /api/admin/doctors/pending returns email, name, specialties, ReTHUS number
6. Admin clicks "Approve Doctor" button: PUT /api/admin/doctors/{id}/approve sets ApprovalState=Approved, sends notification to doctor
7. Admin clicks "Reject Doctor" button: PUT /api/admin/doctors/{id}/reject sets ApprovalState=Rejected, sends notification to doctor
8. Only doctors with ApprovalState=Approved appear in any public query (directory, search); Pending/Rejected filtered at database layer
9. Rejected doctor can re-register with same email (old account archived or soft-deleted)

**Plans:** TBD

**UI hint:** yes

---

### Phase 4: Perfil de Salud del Paciente

**Goal:** Patients can record and edit their health history: demographics, medical antecedents, allergies with severity, current medications.

**Mode:** mvp

**Depends on:** Phase 1

**Requirements:** PROF-01, PROF-02, PROF-03, PROF-04

**Success Criteria** (what must be TRUE):
1. Patient navigates to "Complete Profile" or "My Health Profile" page
2. Form displays sections: Demographics, Medical History, Allergies, Current Medications
3. Demographics section: birth_date (date picker), sex (dropdown: M/F/Other), emergency_contact (text), phone (text); all persist to User or PatientProfile
4. Medical History section: text area for prior surgeries, chronic conditions, treatments; stored as single JSON field or text blob
5. Allergies section: table with add/edit/delete; columns: allergen name, severity dropdown (Mild/Moderate/Severe); can have multiple
6. Medications section: table with add/edit/delete; columns: medication name, dosage (text), frequency (text); can have multiple
7. All changes saved via PUT /api/patients/me/health-profile; GET returns full profile as JSON
8. Profile displays last-edited timestamp; patient can revert to previous versions (optional: Phase 4.1)

**Plans:** TBD

**UI hint:** yes

---

### Phase 5: Búsqueda de Médicos

**Goal:** Visitors can search for doctors with extended filters (specialty, location, name, accepts-new-patients, rating, patient-count); only approved doctors visible.

**Mode:** mvp

**Depends on:** Phase 1

**Requirements:** SRCH-01, SRCH-02, SRCH-03, SRCH-04, SRCH-05, SRCH-06, SRCH-07

**Success Criteria** (what must be TRUE):
1. Search page displays filter bar: specialty (dropdown/multi-select), location/sede (dropdown/multi-select), name (text search box)
2. Additional toggles: "Accepts New Patients" (checkbox), sort dropdown (Rating/Patient Count, Ascending/Descending)
3. GET /api/doctors/search?specialty=X&location=Y&name=Z&acceptsNew=true&sortBy=rating&sortOrder=desc returns matching doctors
4. Query applies WHERE ApprovalState = 'Approved' before any other filters; unapproved doctors never returned
5. Results display per doctor: name, specialties, location, accepts-new-patients flag, average rating (0-5 stars), patient count
6. Results paginated: ?limit=20&offset=0; total count returned for pagination UI
7. Empty state shown if no doctors match (e.g., "No doctors match your criteria")
8. Page title badge shows "Médicos Aprobados" for compliance transparency
9. Performance: query returns <100ms for 1000-doctor dataset with 5 active filters (indexes on ApprovalState, Specialty, Location)

**Plans:** TBD

**UI hint:** yes

---

### Phase 6: Perfil Completo del Médico

**Goal:** Visitors can view detailed doctor profiles: bio, education, specialties, locations, contact, ratings, and ReTHUS professional registration.

**Mode:** mvp

**Depends on:** Phase 1

**Requirements:** DOC-01, DOC-02, DOC-03, DOC-04, DOC-05

**Success Criteria** (what must be TRUE):
1. Doctor detail page accessible via /doctors/{id}; GET /api/doctors/{id} returns complete profile
2. Profile displays: name, bio/professional summary (text), education/experience (list), specialties, practice locations
3. Shows accepts-new-patients status (boolean flag), phone, email, website/contact URL
4. Displays professional registration number (ReTHUS) with verification badge; "Inscrito en ReTHUS" label for compliance
5. Reviews section shows: average rating (0-5 stars with count), list of seeded reviews (patient name, date, rating, comment)
6. All fields except reviews are editable by the doctor via PUT /api/doctors/me/profile (authenticated, Doctor role required)
7. Patient-facing pages show read-only profile; edit forms restricted to profile owner
8. Search results link to detail page; detail page includes breadcrumb or back link to search results

**Plans:** TBD

**UI hint:** yes

---

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Fundación | 0/1 | Not started | - |
| 2. Registro de Paciente | 0/1 | Not started | - |
| 3. Registro y Aprobación de Médico | 0/1 | Not started | - |
| 4. Perfil de Salud del Paciente | 0/1 | Not started | - |
| 5. Búsqueda de Médicos | 0/1 | Not started | - |
| 6. Perfil Completo del Médico | 0/1 | Not started | - |

---

## Coverage

**v1 Requirements Mapped:**

| Requirement | Phase | Category |
|-------------|-------|----------|
| FND-01 | 1 | Foundation |
| AUTH-01 | 2 | Authentication |
| AUTH-02 | 3 | Authentication |
| AUTH-03 | 1 | Authentication |
| AUTH-04 | 1 | Authentication |
| AUTH-05 | 1 | Authentication |
| PROF-01 | 4 | Patient Health Profile |
| PROF-02 | 4 | Patient Health Profile |
| PROF-03 | 4 | Patient Health Profile |
| PROF-04 | 4 | Patient Health Profile |
| ADMN-01 | 3 | Doctor Approval |
| ADMN-02 | 3 | Doctor Approval |
| ADMN-03 | 3 | Doctor Approval |
| SRCH-01 | 5 | Doctor Search |
| SRCH-02 | 5 | Doctor Search |
| SRCH-03 | 5 | Doctor Search |
| SRCH-04 | 5 | Doctor Search |
| SRCH-05 | 5 | Doctor Search |
| SRCH-06 | 5 | Doctor Search |
| SRCH-07 | 5 | Doctor Search |
| DOC-01 | 6 | Doctor Profile |
| DOC-02 | 6 | Doctor Profile |
| DOC-03 | 6 | Doctor Profile |
| DOC-04 | 6 | Doctor Profile |
| DOC-05 | 6 | Doctor Profile |

**Coverage: 25/25 ✓**

---

## Architecture Notes

**Vertical Slices for Parallel Execution:** Each phase (1-6) is an independent, end-to-end vertical slice combining backend (handlers, endpoints, validators) and frontend (components, forms, pages). Phase 1 is shared infrastructure; Phases 2-6 depend ONLY on Phase 1, enabling 5 feature teams to work in parallel.

**Backend Patterns:**
- Phase 1: Infrastructure (Migrations, EmailService, TokenService, DbContext extensions, Role scaffolding)
- Phases 2-6: Feature slices (each with handler for registration/complex logic, inline endpoints for reads/filters, DTOs, validators)

**Frontend Patterns:**
- Phase 2: RegisterPatient component (form, validation, success/error states)
- Phase 3: RegisterDoctor component + AdminApprovalPanel component
- Phase 4: PatientHealthProfile component (form with sections, edit/delete for list items)
- Phase 5: DoctorSearch component (filter form, results grid, pagination)
- Phase 6: DoctorDetail page (profile display, read-only fields, edit routes for owner)

**Data Entities:**
- Phase 1: User.email_verified flag, EmailVerificationToken, Role scaffolding
- Phase 3: DoctorProfile.ApprovalState enum (Pending/Approved/Rejected)
- Phase 4: PatientHealthProfile (demographics, allergies, medications JSON)
- Phase 5: DoctorProfile.AverageRating computed property (from seeded DoctorRating)
- Phase 6: DoctorRating seeded with sample reviews; DoctorProfile.bio, specialties, locations

**Critical Constraints:**
1. Approval-state filtering at database layer (WHERE clause), never in code or frontend
2. Email verification tokens single-use + expiring (24h)
3. No enumeration attacks (identical response for existing/non-existing emails on password reset)
4. ReTHUS document capture + display for compliance
5. Role-based access control (Doctor can edit own profile; Admin approves; Patient views search/profiles)

---

*Roadmap created: 2026-06-25*  
*Structure: Vertical MVP for parallel feature team execution*
