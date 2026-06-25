# External Integrations

**Analysis Date:** 2026-06-25

## APIs & External Services

**OMEDICALL Backend (Internal):**
- Base URL configured in `src/app/core/config.ts`
  - Default: `http://localhost:5000`
  - Build-time configurable via Docker `--build-arg API_BASE`
- HTTP Client: Angular HttpClient with Fetch API (`provideHttpClient(withFetch())` in `src/main.ts`)
- Authentication: Bearer token in Authorization header (managed by `authInterceptor`)

**API Endpoints:**
- `POST /api/auth/login` - User authentication (returns `accessToken`, `expiresAt`, `user`)
  - File: `src/app/core/auth/auth.store.ts` (line 40)
  - Request: `{ email: string, password: string }`
  - Response: `LoginResponse` (token + user data)
  - Token stored in localStorage with key `omedicall.token`

- `GET /api/catalog/specialties` - List of medical specialties
  - Files: `src/app/features/landing/landing.ts`, `src/app/features/admin/admin.ts`
  - Default value: empty array `[]`
  - Response type: `Specialty[]` with id, name, description, iconKey

- `GET /api/catalog/locations` - List of clinic/hospital locations
  - File: `src/app/features/locations/locations.ts`
  - Default value: empty array `[]`
  - Response type: `Location[]` with id, name, address, city, isVirtual, phone

- `GET /api/providers` - List of doctors/providers
  - Files: `src/app/features/landing/landing.ts`, `src/app/features/admin/admin.ts`
  - Default value: empty array `[]`
  - Response type: `DoctorSummary[]` with id, fullName, primarySpecialtyName, locationName, ratingAverage, consultationFee, photoUrl, isAcceptingPatients

- `GET /api/content/articles` - List of blog articles
  - Files: `src/app/features/blog/blog-list.ts`, `src/app/features/admin/admin.ts`
  - Default value: empty array `[]`
  - Response type: `ArticleSummary[]` with id, title, slug, summary, featuredImageUrl, category, authorName, publishedAt

- `GET /api/content/articles/{slug}` - Individual blog article details
  - File: `src/app/features/blog/blog-detail.ts`
  - Response type: `ArticleDetail` (extends ArticleSummary, includes body)

- `GET /api/notifications/me` - User notifications (authenticated)
  - File: `src/app/features/dashboard/dashboard.ts`
  - Default value: empty array `[]`
  - Response type: `NotificationDto[]` with id, title, message, isRead, createdAt

- `POST /api/notifications/{id}/read` - Mark notification as read (authenticated)
  - File: `src/app/features/dashboard/dashboard.ts` (line 71)
  - Request body: empty `{}`

## Data Storage

**No Direct Database Connection:**
- Frontend does not connect directly to databases
- All data flows through OMEDICALL backend API gateway

**Local Storage:**
- Browser localStorage used for authentication persistence:
  - Key `omedicall.token` - JWT access token
  - Key `omedicall.user` - Serialized UserDto (id, email, fullName, roles)
- Populated by `AuthStore` on successful login
- Cleared on logout

**No Caching Service:**
- Caching handled implicitly by browser HTTP cache and Angular's httpResource signal-based reactivity
- No Redis or dedicated cache layer configured

## Authentication & Identity

**Auth Provider:**
- Custom backend authentication (OMEDICALL API)
- Flow: Email/password login via `POST /api/auth/login`
- Token Type: Bearer token (JWT assumed based on naming)

**Implementation:**
- Location: `src/app/core/auth/auth.store.ts` - NgRx Signals-based auth store
- Token Management:
  - Stored in localStorage after login
  - Attached to all requests (except login endpoint) via `authInterceptor` in `src/app/core/auth/auth.interceptor.ts`
  - Cleared from localStorage on logout
  - Restored from localStorage on app bootstrap (initialState in auth.store.ts line 21)

**Guards:**
- Auth guard exists (`src/app/core/auth/auth.guard.ts`) - Protects authenticated routes

## Monitoring & Observability

**Error Tracking:**
- Not detected - No Sentry, Datadog, or similar configured

**Logs:**
- Console logging only: `console.error()` on bootstrap failure in `src/main.ts` (line 15)
- No structured logging framework detected
- Auth errors logged to auth.store with error message: "Credenciales inválidas"

**Analytics:**
- Not detected - No Google Analytics, Mixpanel, or similar

## CI/CD & Deployment

**Hosting:**
- Docker containerization for production
- Target: Railway (supports PORT environment variable, auto-substituted in nginx.conf via envsubst)
- Nginx Alpine container serves built Angular application with SPA routing

**Build Pipeline:**
- Multi-stage Docker build:
  1. Build stage: Node.js 22 Alpine compiles Angular/TypeScript
  2. Runtime stage: Nginx Alpine serves compiled assets
- Environment variables: `API_BASE` (build-time), `PORT` (runtime)

**CI Pipeline:**
- Not detected in frontend repo - Backend deployment likely orchestrates frontend builds
- Dockerfile supports Railway deployments with PORT injection

## External CDNs & Resources

**Google Fonts:**
- Preconnect: `https://fonts.googleapis.com`
- Preconnect: `https://fonts.gstatic.com`
- Font imports: 
  - Lexend (weights 400, 500, 600, 700, 800)
  - Inter (weights 400, 500, 600, 700)
- Declared in `src/index.html` (lines 11-13)

## Environment Configuration

**Required Environment Variables:**
- `API_BASE` (build-time only) - Backend API URL
  - Default: `http://localhost:5000`
  - Injected into `src/app/core/config.ts` at build time via sed substitution in Dockerfile
  - Railway production: Passed via `--build-arg API_BASE=<production-url>`

- `PORT` (runtime only) - Nginx listen port
  - Default: 80 (set in Dockerfile)
  - Railway: Auto-injected
  - Template variable: `${PORT}` in `nginx.conf` substituted by envsubst at container startup

**Secrets Location:**
- No .env files detected in frontend repo
- Token secrets stored in browser localStorage (client-side only)
- Backend credentials not present in frontend codebase

## Webhooks & Callbacks

**Incoming:**
- Not detected - Frontend is purely a client application

**Outgoing:**
- Not detected - All communication is request/response via HTTP REST API

## Third-Party Integrations Summary

| Service | Purpose | Type | Status |
|---------|---------|------|--------|
| OMEDICALL Backend API | User auth, data (doctors, specialties, articles, notifications) | Internal API | Required |
| Google Fonts | Typography (Lexend, Inter) | CDN | Required |
| Docker / Nginx | Container & serving | Infrastructure | Required |
| Railway | Cloud deployment platform | Hosting | Optional (supports Docker) |

---

*Integration audit: 2026-06-25*
