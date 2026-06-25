# Feature Research: OmedicAll Sprint 1 (Onboarding & Directory)

**Domain:** Healthcare provider directory with patient/provider onboarding
**Researched:** 2026-06-25
**Confidence:** HIGH

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist for both patient and provider onboarding, and for provider discovery. Missing these = incomplete registration or unusable directory.

| Feature | Why Expected | Complexity | Field/State Details |
|---------|--------------|------------|---------------------|
| **Patient Registration (Email + Password)** | Cannot use platform without account; universal pattern across digital health | LOW | **Fields:** email (unique, validated), password (min 8 chars, complexity), confirm password; **Validation:** email uniqueness, password strength on client + server, optional terms acceptance |
| **Patient Email Verification** | Confirms email ownership; ensures account isn't hijacked with fake address | MEDIUM | **Fields:** verification token (JWT or 6-digit code), expiry timestamp, verified boolean flag on User; **UX:** send verification email on signup, link/code redirects to verify endpoint, auto-verify on link click |
| **Provider Self-Registration (Email + Password + Professional Data)** | Self-serve onboarding reduces friction; providers expect to register without waiting for admin | MEDIUM | **Fields:** email, password, full name, professional ID (license number), specialties (multi-select), locations/sedes served (multi-select), phone, practice type (MD/DO/DDS/other); **State:** account created as PENDING until admin approval |
| **Doctor Approval/Rejection Workflow** | Healthcare regulation requires verification; doctors not visible until approved; patients expect directory to contain only legitimate providers | MEDIUM | **States for provider account:** PENDING (just registered), ACTIVE (approved + visible), REJECTED (admin denied), SUSPENDED (previously active, now hidden); **Admin actions:** Approve (PENDING→ACTIVE), Reject (PENDING→REJECTED with optional reason), Suspend (ACTIVE→SUSPENDED); **Display:** Only ACTIVE providers appear in search/directory |
| **Patient Health Profile (Demographics + Medical History)** | Reduces clinic intake friction; providers see relevant patient history before visit | MEDIUM | **Fields:** date of birth, gender (M/F/Other), blood type (optional), chronic conditions (multi-select tags or open list), past surgeries (text list with dates), **CRITICAL allergies (multi-select or free text, marked as CRITICAL if life-threatening), **current medications (list of med names + dosages + frequency); **Note:** Intended as intermediate-level profile — captures essentials but not full EMR history |
| **Doctor Search by Extended Filters** | Patients expect to narrow results by relevant criteria; reduces browsing burden | MEDIUM | **Filterable fields:** specialty (multi-select), location/sede (multi-select), accepts-new-patients (boolean toggle), rating threshold (slider/min rating), number-of-patients-seen (patients can prefer experienced doctors); **Text search:** doctor name, city/neighborhood; **Sorting options:** rating (high→low), patient count (high→low), name (A→Z), distance (if geo enabled) |
| **Full Doctor Profile Page** | Standard in healthcare directories; shows credentials, practice details, how to contact | MEDIUM | **Fields displayed:** full name, photo, specialties & locations served, years of experience, medical school/residency (education), board certifications (list), accepts-new-patients flag, contact phone/email, practice address, average rating (5-star), total review count, rating distribution (% 5-star, 4-star, etc.); **Reviews section:** Read-only list of recent reviews (seeded data only in S1); no creation UI |
| **Doctor Profile with Ratings Display** | Standard expectation in competitive healthcare directories; drives appointment booking | LOW | **Rating model:** 5-star scale, aggregate average (e.g., 4.6/5.0), count of ratings (e.g., "142 ratings"), recent reviews displayed (timestamp, text, rating). **Research finding:** 9x more patients schedule when ratings visible; 93% of patients find reviews important |
| **Provider Visibility Based on Approval State** | Safety requirement in healthcare; prevents unvetted providers from appearing | LOW | **Logic:** Query filters to `WHERE approvalState = 'ACTIVE'` before returning doctor list; unapproved/rejected doctors never returned in search or list endpoints (even if admin fetches full list separately) |

### Differentiators (Competitive Advantage)

Features that set OmedicAll apart from basic directories but are not strictly required for launch.

| Feature | Value Proposition | Complexity | Implementation Notes |
|---------|-------------------|------------|---------------------|
| **Persistent Health Profile Auto-Fill** | Once patient saves health profile, every future clinic visit pre-populates patient's known history; reduces clinic wait and data entry | MEDIUM | Clinic/provider can retrieve via `/api/patients/{patientId}/health-profile` on intake; profile data persists for all future visits with any provider; **S1 out of scope:** actual form auto-fill in clinic interface (deferred to appointment/clinic S2) |
| **Provider Credential Verification History** | Transparency: patients see when provider credentials were last verified and by whom; builds trust | HIGH | **Fields on provider record:** lastVerifiedDate, verifiedBy (admin who approved), verificationStatus (AUTO_VERIFIED vs MANUAL_REVIEWED); **Display:** Optional UI showing "Credentials verified [date]"; **Backend:** timestamp each approval action; **S1 note:** Manual approval only; auto-verification deferred to S2 |
| **Doctor Availability Indicator** | "Accepting new patients" toggle + patient count = quick gauge of how booked a doctor is; patients prefer less-saturated doctors | LOW | **Field:** acceptsNewPatients boolean, patientCount (integer); **Display:** Badge on doctor card ("Accepting new patients" / "Not accepting") + "45 patients seen"; **S1 status:** seeded in doctor records, no edit UI for doctors yet |
| **Allergy Severity Tagging** | Instead of flat list, mark critical allergies vs. minor intolerances; reduces prescription errors in clinic | LOW | **Fields on allergy:** name, severity (CRITICAL, MODERATE, MILD), reaction description; **UX:** critical allergies highlighted in red on patient profile detail; **Clinic impact:** prescribing system flags critical allergies at order time (S2+) |
| **Medication-Allergy Contraindication Warnings** | Display warnings when a medication conflicts with patient's known allergies; safety net | HIGH | **Scope:** S1 only displays warnings in patient health profile read view; prescribing system integration (S2+); **Implementation:** match medication against allergy list using simple name matching (e.g., "Penicillin allergy" + "Amoxicillin prescription" flag); **Data dependency:** requires allergy + medication fields present |
| **Search Bookmark / "Save Doctor"** | Let patients mark doctors as favorites without appointment; reduces re-search friction | LOW | **Table:** UserSavedDoctor (userId, doctorId, createdAt); **UI:** heart icon on doctor card, persisted across sessions; **Value:** drive repeat visits, build habit |
| **Recently Viewed Doctor List** | Dashboard shows last 5 doctors viewed; speeds up return visits | LOW | **Storage:** client-side session/localStorage or UserDoctorView table (timestamp, doctorId); **Display:** dashboard widget showing avatars; auto-expire after 30 days |

### Anti-Features (Commonly Requested, Often Problematic)

Features that seem valuable but create complexity, scope creep, or regulatory/liability issues that S1 should NOT build.

| Feature | Why Requested | Why Problematic | Alternative / S1 Approach |
|---------|---------------|-----------------|---------------------------|
| **Patient Review & Rating Submission** | "Let patients review doctors" sounds natural; drives engagement | Introduces moderation burden, liability risk (false allegations), requires review guidelines, spam/abuse handling, legal review. Review creation is a full use case (CU-05 or later sprint) | **S1:** Display seeded/demo review data only; no patient-facing review form; creation deferred to later sprint |
| **Real-Time Doctor Availability / Appointment Slot Display** | "Show available time slots" seems useful for discovery | Requires tight integration with clinic scheduling system; stale data causes booking mismatches; requires WebSocket or polling for real-time sync | **S1:** Static accepts-new-patients flag only; actual scheduling/availability is CU-05+; profile shows contact info to inquire manually |
| **Automatic Doctor Credential Verification** | "Auto-verify from state licensing board" reduces manual work | Requires API integration with state licensing boards (each state different); rate-limited/expensive calls; async verification queues; compliance with data access laws | **S1:** Manual admin approval only; provider must self-attest credentials; auto-verification flagged as future enhancement (S2+) |
| **Social Proof Widgets** | "Show Google reviews on our profile" or "Pull Healthgrades ratings" | Legal/IP issues; depends on third-party API access; rating aggregation from external sources often stale; liability if external data is wrong | **S1:** Use seeded internal ratings only; external provider integration deferred to S3+ |
| **Multi-Language Profile (i18n for Doctor Bio/Education)** | "Support Spanish/Portuguese bios" expands TAM | Adds schema complexity (translations, fallback logic); requires translation management; bio changes need re-translation; conditional rendering logic | **S1:** Single language (Spanish) for all profiles; i18n infrastructure deferred to S2+ |
| **Doctor Directory Download (CSV/PDF Export)** | "Let admin export all doctors" for reports | Increases HIPAA compliance burden (access logs, data retention); export format must be carefully spec'd to avoid PII leakage; feature rarely used by S1 | **S1:** Admin list only; no export; analytics deferred to S3+ |
| **Bulk Provider Import (CSV)** | "Upload doctor list via CSV" speeds up data entry | Data quality issues (dupes, typos, incomplete licensing); requires validation + conflict resolution UI; easy to seed bad data at scale | **S1:** Manual admin entry (UI form) or seeded demo data; bulk import deferred to S2+ when compliance processes are in place |

## Feature Dependencies

```
Patient Registration (CU-01)
    ├──requires──> Email Verification Infrastructure
    │                  └──shared──> Provider Registration (CU-02)
    │
    └──enables──> Patient Health Profile (CU-03)
                      └──enhances──> Doctor Profile (CU-07)

Provider Registration (CU-02)
    ├──requires──> Approval Workflow
    │                  └──gates──> Provider Visibility in Directory
    │
    └──enables──> Doctor Search (CU-04)
                      └──displays──> Full Doctor Profile (CU-07)

Doctor Search (CU-04)
    ├──requires──> Doctor Profile Fields (bio, specialties, locations)
    ├──requires──> Approval State Filter (only show ACTIVE)
    ├──enhances──> Ratings Display (if ratings present)
    └──gates──> Full Doctor Profile View (CU-07)
```

### Dependency Notes

- **Email Verification requires infrastructure:** Both patient (CU-01) and provider (CU-02) registration depend on email send capability. Build once, reuse for both.
- **Approval Workflow gates visibility:** Providers cannot appear in search (CU-04) until ACTIVE. Must implement before any doctor data is seeded as ACTIVE.
- **Doctor Search enables Profile:** Patients discover doctors via search filters; clicking a result opens full profile. Search is the gateway to CU-07.
- **Patient Health Profile enhances Doctor Profile flow:** After booking (future), clinic can pre-fill patient intake from saved profile. Not a hard requirement for S1 UX, but architecture should allow retrieval.
- **Ratings Display conflicts with review creation:** S1 shows ratings but doesn't allow creation. Must carefully hide any "Write a review" UI; reserve for S2.

## Field-Level Specifications

### Patient Registration (CU-01)

```
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  passwordHash VARCHAR(255) NOT NULL,
  fullName VARCHAR(255),
  role ENUM('patient', 'provider', 'admin') DEFAULT 'patient',
  emailVerified BOOLEAN DEFAULT FALSE,
  emailVerificationToken VARCHAR(255),
  emailVerificationTokenExpiresAt TIMESTAMP,
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP
)

Validations:
- email: valid format (RFC 5322), unique check via DB query
- password: min 8 chars, at least 1 uppercase, 1 lowercase, 1 number, 1 special char
- fullName: optional on registration, required before first clinic visit
```

### Provider Registration (CU-02)

```
CREATE TABLE providers (
  id UUID PRIMARY KEY,
  userId UUID UNIQUE NOT NULL REFERENCES users(id),
  licenseNumber VARCHAR(50) UNIQUE NOT NULL,
  licenseState VARCHAR(2), -- US state code
  specialties UUID[] NOT NULL, -- array of specialty IDs
  locations UUID[] NOT NULL, -- array of location/sede IDs
  phone VARCHAR(20),
  practiceType ENUM('MD', 'DO', 'DDS', 'NP', 'PA', 'OTHER'),
  
  -- Approval workflow
  approvalState ENUM('PENDING', 'ACTIVE', 'REJECTED', 'SUSPENDED') DEFAULT 'PENDING',
  approvalRequestedAt TIMESTAMP DEFAULT NOW(),
  approvalProcessedAt TIMESTAMP,
  approvalProcessedBy UUID REFERENCES users(id), -- admin who approved/rejected
  approvalReason TEXT, -- for rejection reason
  
  createdAt TIMESTAMP,
  updatedAt TIMESTAMP
)

Validations:
- licenseNumber: required, must be valid format for state (state-specific validation deferred to S2)
- specialties: min 1, max 5 specialties
- locations: min 1, max 10 locations
- phone: E.164 format or basic validation
```

### Patient Health Profile (CU-03)

```
CREATE TABLE patientHealthProfiles (
  id UUID PRIMARY KEY,
  patientId UUID UNIQUE NOT NULL REFERENCES users(id),
  
  -- Demographics
  dateOfBirth DATE,
  gender ENUM('M', 'F', 'OTHER', 'PREFER_NOT_SAY'),
  bloodType ENUM('O+', 'O-', 'A+', 'A-', 'B+', 'B-', 'AB+', 'AB-', 'UNKNOWN'),
  
  -- Medical history
  chronicConditions TEXT[], -- array of condition tags: "Hypertension", "Diabetes Type 2", etc.
  pastSurgeries TEXT, -- free-form text: "Appendectomy (2015), Knee surgery (2019)"
  
  -- CRITICAL section
  allergies: [
    { name: "Penicillin", severity: "CRITICAL", reaction: "Anaphylaxis" },
    { name: "Latex", severity: "MODERATE", reaction: "Rash" }
  ],
  
  -- Current medications
  currentMedications: [
    { name: "Metformin", dosage: "500mg", frequency: "Twice daily" },
    { name: "Lisinopril", dosage: "10mg", frequency: "Once daily" }
  ],
  
  completedAt TIMESTAMP, -- null if in-progress
  lastUpdatedAt TIMESTAMP,
  createdAt TIMESTAMP
)

Validations:
- At least one chronic condition, allergy, or medication to mark profile as "completed"
- Allergy severity: one of CRITICAL, MODERATE, MILD
- Medications must have name, dosage format optional but recommended
```

### Doctor Profile (CU-07) — Display Fields

```
Existing fields (from Providers/Doctors table):
- id, fullName, photo, gender
- specialties (array of Specialty objects with ID + name)
- locations (array of Location objects with ID + name + address)
- acceptsNewPatients BOOLEAN
- yearsOfExperience INTEGER (computed from licensingDate)
- licenseNumber VARCHAR

NEW fields to add:
- medicalSchool VARCHAR(255) -- "Harvard Medical School"
- residencyTraining VARCHAR(255) -- "Massachusetts General Hospital, Internal Medicine"
- boardCertifications TEXT[] -- ["American Board of Internal Medicine", "Subspecialty in Cardiology"]
- phone VARCHAR(20)
- email VARCHAR(255) -- provider contact email (separate from user account email)

Rating display (aggregate from reviews table):
- averageRating DECIMAL(3,2) -- e.g., 4.6
- totalRatings INT -- e.g., 142
- ratingDistribution: { 5: 85, 4: 45, 3: 12, 2: 0, 1: 0 } -- count per star level
- recentReviews [{ rating, text, authorName, createdAt }, ...] -- last 5-10 reviews
```

### Doctor Search (CU-04) — Filter & Sort Parameters

```
GET /api/providers/search?
  specialties=uuid1,uuid2          # multi-select
  locations=uuid3,uuid4             # multi-select
  name=Smith                         # text search (doctor name)
  city=Boston                        # text search (location/city)
  acceptsNewPatients=true           # boolean toggle
  minRating=3.5                      # filter by min average rating
  minPatientCount=50                 # filter by patient count seen
  sortBy=rating|patientCount|name|distance  # sort key
  sortOrder=asc|desc

Response: [ { id, name, photo, specialties, locations, acceptsNewPatients, rating, patientCount }, ... ]
```

## MVP Definition

### Launch With (Sprint 1)

Core features to validate patient + provider onboarding + discovery:

- [x] Patient registration (email + password + verification)
- [x] Provider registration (email + password + license + specialties + locations)
- [x] Doctor approval/rejection workflow (admin panel + approval states)
- [x] Doctor search by specialty, location, accepts-new-patients, rating, patient count
- [x] Full doctor profile page (credentials, education, bio, contact, ratings, reviews display)
- [x] Patient health profile (demographics, medical history, allergies, medications)
- [x] Email verification infrastructure (shared by patient + provider registration)
- [x] Provider visibility filter (only ACTIVE doctors in search)

### Add After Validation (v1.x)

Features to add once onboarding flow is validated:

- [ ] Provider credential verification history (lastVerifiedDate, verifiedBy display)
- [ ] Patient health profile retrieval by provider (clinic intake pre-fill API)
- [ ] Search bookmarking / "Save Doctor" favorite list
- [ ] Recently viewed doctors list on dashboard
- [ ] Allergy severity tagging (critical/moderate/mild with visual highlights)
- [ ] Appointment availability indicator (real-time slot display placeholder)

### Deferred (v2+)

Features explicitly out of scope for S1:

- [ ] Patient review & rating creation (CU-05, separate sprint)
- [ ] Automatic doctor credential verification from state boards (S2, regulatory complexity)
- [ ] Doctor scheduling system & appointment booking (CU-05+)
- [ ] Doctor availability/slot display (requires clinic system integration)
- [ ] Multi-language support for doctor profiles (i18n)
- [ ] Social proof aggregation (Google/Healthgrades reviews)
- [ ] Bulk provider import (CSV)
- [ ] Export/analytics features

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority | Rationale |
|---------|------------|---------------------|----------|-----------|
| Patient Registration | HIGH | LOW | P1 | Core onboarding; unblocks dashboard access |
| Email Verification | HIGH | MEDIUM | P1 | Required for both patient + provider signup; security |
| Provider Registration | HIGH | MEDIUM | P1 | Core onboarding; gates doctor directory population |
| Approval Workflow | HIGH | MEDIUM | P1 | Healthcare compliance; prevents unvetted doctors from showing |
| Doctor Search (Extended Filters) | HIGH | MEDIUM | P1 | Core value proposition; enables patient discovery |
| Doctor Profile Display | HIGH | MEDIUM | P1 | Completes discovery flow; shows credentials + contact |
| Ratings Display | MEDIUM | LOW | P1 | Drives 9x more booking clicks; seeded data only |
| Patient Health Profile | MEDIUM | MEDIUM | P2 | SHOULD-have; reduces clinic friction; not blocking for launch |
| Allergy Severity Tagging | MEDIUM | LOW | P2 | Safety enhancement; can add after MVP if time permits |
| Credential Verification History | MEDIUM | MEDIUM | P2 | Transparency/trust feature; nice-to-have for v1 |
| Save Doctor / Bookmarking | LOW | LOW | P3 | Engagement feature; deferred unless MVP is early |
| Real-time Availability | LOW | HIGH | P3 | Out of S1 scope; requires clinic system integration |
| Review Creation | LOW | HIGH | P3 | Explicit anti-feature for S1; deferred to CU-05 |
| Bulk Import | LOW | HIGH | P3 | Deferred; use manual seeding in S1 |

## Sources

**Healthcare Provider Directory Standards & Verification:**
- [Building a Provider Directory: Credibility, Data, and Workflows - ConsumerSearch.com](https://www.consumersearch.com/health-beauty/building-provider-directory-credibility-data-workflows)
- [Provider credentialing verification | Moxo](https://www.moxo.com/process/provider-credentialing-verification)
- [Ensuring Provider Directory Accuracy for Improved Patient Access - Verisys](https://verisys.com/blog/provider-directory-accuracy-patient-access/)

**Patient Health Profile Fields & Medical History:**
- [Patient Profiles in Healthcare - Noterro](https://www.noterro.com/glossary-definition/patient-profile)
- [Clinical Profile Guide- A snapshot of the patient's health status - Elation Health](https://help.elationhealth.com/s/article/clinical-profile-record-patient-medical-history)
- [Medical History - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK534249/)

**Doctor Search Patterns & Filters:**
- [Find a Doctor by Specialty – Show all Doctors by Name | Healthgrades](https://www.healthgrades.com/specialty-directory)
- [Find a Doctor Digital Experience: Best Practices Search and Filtering - Perficient](https://blogs.perficient.com/2019/11/07/find-a-doctor-digital-experience-best-practices-search-and-filtering/)
- [Using a Doctors Directory to Compare Providers by Specialty - ConsumerSearch.com](https://www.consumersearch.com/health-beauty/using-doctors-directory-compare-providers-specialty)

**Doctor Profile Information & Credentials:**
- [Doctor Bio Examples That Convert Patients Into Bookings - ZocDoc](https://www.zocdoc.com/resources/blog/article/doctor-bio-examples/)
- [How to Learn More About Your Doctor - UF Health](https://ufhealth.org/care-sheets/how-to-learn-more-about-your-doctor/)

**Ratings & Review Display:**
- [What Are Doctor Ratings, and Why Are They Important? - Healthline](https://www.healthline.com/health/online-doctor-ratings)
- [Doctor Rating and Review Sites: Reliable? - WebMD](https://www.webmd.com/health-insurance/using-doctor-ratings-sites)
- [Hospital Patient Survey Star Rating - 5 Star Scale | Medicare](https://www.medicare.gov/care-compare/resources/hospital/patient-survey-rating/)

---

*Feature research for: OmedicAll Sprint 1 (CU-01, CU-02, CU-03, CU-04, CU-07)*
*Researched: 2026-06-25*
