<!-- refreshed: 2026-06-25 -->
# Architecture

**Analysis Date:** 2026-06-25

## System Overview

```text
┌──────────────────────────────────────────────────────────────────┐
│                      Angular Standalone App                       │
│              `src/main.ts` → `src/app/app.ts`                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────┐  ┌──────────────────────────────────┐ │
│  │   Features Layer     │  │    Core Services & Auth          │ │
│  │ `src/app/features/`  │  │    `src/app/core/`               │ │
│  │                      │  │                                  │ │
│  │ • Landing            │  │ • AuthStore (state mgmt)         │ │
│  │ • Login              │  │ • Auth Guard (route protect)     │ │
│  │ • Dashboard          │  │ • Auth Interceptor (token)       │ │
│  │ • Providers          │  │ • Models (types)                 │ │
│  │ • Specialties        │  │ • Config (API_BASE)              │ │
│  │ • Blog, Admin, Help  │  │                                  │ │
│  │ • Locations          │  │                                  │ │
│  └──────────────────────┘  └──────────────────────────────────┘ │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Shared Layer - Directives & Utilities                   │   │
│  │  `src/app/shared/`                                       │   │
│  │  • ImgFallbackDirective (image errors)                   │   │
│  │  • SpecialtyIcon (renders icon keys)                     │   │
│  │  • stock-images (photo generator, names)                 │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│                       HTTP Client Layer                          │
│  Angular HttpClient + httpResource (declarative) + Interceptor   │
│  `src/app/core/auth/auth.interceptor.ts` — injects Bearer token │
└──────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│              OMEDICALL API Gateway (Backend)                      │
│              http://localhost:5000 (development)                 │
│  • GET /api/catalog/specialties — Specialty[] for landing       │
│  • GET /api/providers — DoctorSummary[] for providers list      │
│  • POST /api/auth/login — LoginResponse (token + user)          │
│  • GET /api/notifications/me — NotificationDto[]                │
│  • POST /api/notifications/{id}/read — Mark read                │
└──────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| **App Root** | Layout container, navbar, footer, router outlet | `src/app/app.ts` |
| **AuthStore** | Centralized auth state, login/logout, token/user persistence | `src/app/core/auth/auth.store.ts` |
| **AuthGuard** | Route protection — redirects to /login if not authenticated | `src/app/core/auth/auth.guard.ts` |
| **AuthInterceptor** | Adds Bearer token to all API requests (except /api/auth/login) | `src/app/core/auth/auth.interceptor.ts` |
| **Landing** | Marketing homepage — specialties, featured doctors, testimonials | `src/app/features/landing/landing.ts` |
| **Login** | Email/password form + demo accounts, redirects to /dashboard | `src/app/features/auth/login.ts` |
| **Dashboard** | User panel — notifications list, marks notification as read | `src/app/features/dashboard/dashboard.ts` |
| **Providers** | Doctor directory grid, filters by specialty/location | `src/app/features/providers/providers.ts` |
| **Specialties** | Specialty listing page | `src/app/features/specialties/specialties.ts` |
| **Blog** | Articles list and detail pages | `src/app/features/blog/blog-list.ts`, `blog-detail.ts` |
| **Admin** | Admin panel (gated by authGuard) | `src/app/features/admin/admin.ts` |
| **ImgFallbackDirective** | Image fallback — shows placeholder on 404 or loading error | `src/app/shared/img-fallback.directive.ts` |
| **stock-images** | Generates doctor photos by ID + gender detection | `src/app/shared/stock-images.ts` |

## Pattern Overview

**Overall:** Standalone Angular 21 with signal-based state management (NgRx Signals) and declarative data fetching (httpResource).

**Key Characteristics:**
- **Signals & Reactivity:** Uses Angular signals (`signal()`, `computed()`) for reactive state — no RxJS Subjects needed for local state
- **Standalone Components:** All components are standalone (`standalone: true`) — no modules required
- **Declarative Data Fetching:** Uses `httpResource()` from Angular 21 — no manual subscribe/unsubscribe, automatic caching
- **Route-based Code Splitting:** Features loaded lazily via `loadComponent` in route definitions
- **Interceptor-based Auth:** HTTP interceptor automatically injects Bearer token; login/logout handled by signal store
- **Inline Styles & Templates:** Most components use inline `template` and `styles` (no separate .html/.scss files for smaller features)

## Layers

**Entry Point Layer:**
- Purpose: Bootstrap the application, setup DI, configure HTTP client with auth interceptor
- Location: `src/main.ts`
- Contains: `bootstrapApplication()` call with providers array
- Depends on: Angular core, Router, HttpClient, AuthStore
- Used by: Browser runtime

**Core Layer (Authentication & Configuration):**
- Purpose: Centralized auth state, API configuration, shared models, route protection
- Location: `src/app/core/`
- Contains: 
  - `auth.store.ts` — NgRx signal store with login/logout methods, token/user persistence
  - `auth.guard.ts` — CanActivateFn that checks isAuthenticated()
  - `auth.interceptor.ts` — Adds Bearer token to HTTP requests
  - `config.ts` — API_BASE constant
  - `models/models.ts` — TypeScript interfaces for API DTOs
- Depends on: Angular DI, HttpClient, NgRx Signals, Router
- Used by: All features, App root component

**Shared Layer (Directives & Utilities):**
- Purpose: Reusable directives and helper functions used across features
- Location: `src/app/shared/`
- Contains:
  - `img-fallback.directive.ts` — Attribute directive for image error handling
  - `specialty-icon.ts` — Component that renders icon from specialty key
  - `stock-images.ts` — Generates Unsplash photo URLs by doctor ID + gender
- Depends on: Angular common, directives
- Used by: Landing, Providers, and other feature components

**Features Layer (Pages & User Flows):**
- Purpose: Feature-specific components — each is a page or major user flow
- Location: `src/app/features/*/`
- Contains: One component per feature (landing, login, dashboard, providers, specialties, blog, admin, help, locations)
- Depends on: Core (AuthStore, models, config), Shared (directives, utilities), HttpClient
- Used by: Router (lazy loaded)

**Layout Layer (App Shell):**
- Purpose: Global navigation structure, header, footer, router outlet
- Location: `src/app/app.ts` (component) + `src/app/app.html` (template) + `src/app/app.scss` (styles)
- Contains: Navigation links, auth conditional UI (login button vs. dashboard link + user name), footer
- Depends on: Router, AuthStore
- Used by: Entry point (bootstrap)

## Data Flow

### Primary Request Path: Landing → View Doctors → Login → Dashboard

1. **Page Load** (`src/main.ts:9`)
   - `bootstrapApplication(App)` → zoned-less change detection, router, HTTP client with auth interceptor

2. **Landing Component Rendered** (`src/app/app.routes.ts:5`)
   - Route `''` loads `Landing` component
   - `Landing` calls `httpResource()` for specialties & doctors (async, cached)
   - Renders top 8 specialties + 3 featured doctors (sorted by rating)

3. **User Clicks "Ver médicos"** → Routes to `/medicos` (`src/app/app.routes.ts:8`)
   - `Providers` component loads
   - Calls `httpResource()` for full doctor list
   - Renders grid of all doctors with accept-patients flag

4. **User Clicks "Ingresar"** → Routes to `/login` (`src/app/app.routes.ts:6`)
   - `Login` component renders
   - User enters email/password or clicks demo account chip
   - Form submission calls `auth.login(email, password)` (`src/app/core/auth/auth.store.ts:37`)

5. **Login Method Executes** (`src/app/core/auth/auth.store.ts:37`)
   - POST to `${API_BASE}/api/auth/login` with credentials
   - HTTP response: `LoginResponse { accessToken, expiresAt, user }`
   - `patchState(store, { token, user, loading: false })`
   - Stores token + user in `localStorage`
   - Router navigates to `/dashboard`

6. **Auth Interceptor** (`src/app/core/auth/auth.interceptor.ts:5`)
   - For all subsequent requests (except login endpoint itself):
   - Clones request with `Authorization: Bearer ${token}` header
   - Backend validates token, returns protected data

7. **Dashboard Renders** (`src/app/features/dashboard/dashboard.ts:60`)
   - Shows user's name from `auth.user()?.fullName`
   - Shows user's roles as badges
   - Calls `httpResource()` for `/api/notifications/me`
   - Lists notifications; user can click "Marcar leída" to POST `/api/notifications/{id}/read`
   - After POST, calls `notifications.reload()` to refresh list

8. **Logout** (`src/app/app.ts:17` + `src/app/core/auth/auth.store.ts:55`)
   - User clicks "Salir" button
   - Calls `auth.logout()`
   - Clears token + user from state and localStorage
   - Navigates to home (`/`)

### Alternative: Public Pages (No Login Required)

- **Landing** (`/`) — Fetches specialties & featured doctors, always public
- **Login** (`/login`) — Public form
- **Specialties** (`/especialidades`), **Providers** (`/medicos`), **Blog** — No auth required, httpResource() called without token (API allows public access)
- **Admin** (`/admin`), **Dashboard** (`/dashboard`) — Protected by `authGuard` → redirect to `/login`

**State Management:**
- **Global State:** `AuthStore` (signal store) — token, user, loading, error, isAuthenticated computed signal
- **Component Local State:** Landing/Providers/Dashboard use `httpResource()` declaratively; no local state management needed
- **Persistence:** Token + user stored in `localStorage` on login; restored on page reload from `auth.store.ts:21-30` (try/catch for safety)
- **Reactivity:** All state changes flow through Angular signals (`store.user()`, `store.token()`, computed getters like `auth.isAuthenticated()`)

## Key Abstractions

**AuthStore (NgRx Signals):**
- Purpose: Single source of truth for authentication state
- Examples: `src/app/core/auth/auth.store.ts`
- Pattern: Signal store with `withState()` (initial + localStorage-restored state), `withMethods()` (login/logout), `withComputed()` (isAuthenticated/roles derived signals)
- Used by: Every component that needs auth info; AuthGuard; AuthInterceptor

**httpResource (Angular 21):**
- Purpose: Declarative, cached HTTP data fetching for GET requests
- Examples: Used in `Landing`, `Providers`, `Dashboard` to fetch specialties, doctors, notifications
- Pattern: `httpResource<T>(url, { defaultValue })` returns signal with `.value()`, `.error()`, `.isLoading()`, `.reload()` methods
- Benefit: No manual subscription/unsubscription; automatic refetch on dependency change; built-in caching

**ImgFallbackDirective:**
- Purpose: Gracefully handle image load errors (404 or network failures)
- Examples: Used in Landing, Providers on doctor photos
- Pattern: Attribute directive `[fallback]="placeholderId"` — on error, src becomes placeholder URL

**stock-images Utility:**
- Purpose: Generate consistent, deterministic doctor photo URLs from ID + gender
- Examples: `doctorPhoto(d.id, isFemaleName(d.fullName))` → Unsplash URL with seed
- Pattern: Maps doctor names to likely gender, then fetches Unsplash image with seed for determinism

## Entry Points

**Application Entry:**
- Location: `src/main.ts`
- Triggers: Browser loads index.html → Angular CLI bootstraps main.ts
- Responsibilities: 
  - Call `bootstrapApplication(App, { providers: [...] })`
  - Configure zoned-less change detection (performance)
  - Register Router with lazy-loaded routes
  - Register HttpClient with auth interceptor
  - Catch bootstrap errors

**Route Entry Points (Lazy-Loaded Features):**
- `''` → Landing (`src/app/features/landing/landing.ts`)
- `'login'` → Login (`src/app/features/auth/login.ts`)
- `'especialidades'` → Specialties (`src/app/features/specialties/specialties.ts`)
- `'medicos'` → Providers (`src/app/features/providers/providers.ts`)
- `'sedes'` → Locations (`src/app/features/locations/locations.ts`)
- `'ayuda'` → Help (`src/app/features/help/help.ts`)
- `'blog'` → BlogList (`src/app/features/blog/blog-list.ts`)
- `'blog/:slug'` → BlogDetail (`src/app/features/blog/blog-detail.ts`)
- `'dashboard'` → Dashboard (guarded, `src/app/features/dashboard/dashboard.ts`)
- `'admin'` → Admin (guarded, `src/app/features/admin/admin.ts`)

**Route Guard:**
- `authGuard` (`src/app/core/auth/auth.guard.ts`) on `/dashboard`, `/admin` — checks `auth.isAuthenticated()`, redirects to `/login` if false

## Architectural Constraints

- **Threading:** Single-threaded event loop (browser); async operations via Promises/RxJS Observables; zoned-less change detection enabled for better performance
- **Global State:** `AuthStore` is the only global mutable state; provided in root injector (`providedIn: 'root'`); token/user also stored in localStorage for persistence
- **Circular Imports:** None detected; clear unidirectional dependency: Features → Core → (Angular)
- **API Base URL:** Hardcoded in `src/app/core/config.ts` as `http://localhost:5000` — needs environment-based override for production
- **Lazy Loading:** All feature components lazy-loaded via `loadComponent()` in routes — except App shell (loaded eagerly)
- **Signals:** All state reactive via Angular signals; no RxJS BehaviorSubjects for local state
- **Standalone:** No NgModules; purely standalone component architecture

## Anti-Patterns

### Hardcoded API_BASE

**What happens:** API_BASE is hardcoded in `src/app/core/config.ts` to `http://localhost:5000`

**Why it's wrong:** 
- Development and production have different API URLs
- Builds get locked to localhost; can't be deployed without code change
- Environment-specific configuration not possible

**Do this instead:** 
- Inject API_BASE from environment config or build-time substitution
- Example: `export const API_BASE = process.env['API_BASE'] || 'http://localhost:5000'`
- Or use Angular's environment files: `environment.ts` vs. `environment.prod.ts`
- Or use build-time variable replacement (e.g., `ng build --configuration=production --define=API_BASE=https://api.omedicall.co`)

### localStorage for Auth Token (Without Expiry Check)

**What happens:** Token stored in localStorage indefinitely; never checked if expired

**Why it's wrong:**
- Token may expire server-side but client continues using stale token
- API calls fail silently with 401 — user sees "no data" instead of "session expired, login again"
- No refresh token mechanism to get new token automatically

**Do this instead:**
- Parse JWT payload to extract `exp`; compare to current time on app load
- Implement refresh token endpoint: POST /api/auth/refresh → new accessToken
- Interceptor catches 401 → call refresh endpoint → retry original request
- If refresh fails, clear localStorage and redirect to login

### Form Validation Missing (Login Component)

**What happens:** Login form has no client-side validation feedback; only HTML5 `required`

**Why it's wrong:**
- Users don't see real-time validation errors for invalid email format
- Can submit incomplete/malformed credentials unnecessarily
- UX is poor compared to showing "Invalid email" before API call

**Do this instead:**
- Use Angular's `FormGroup` + `Validators.email` + `Validators.required`
- Show error messages dynamically: `@if (form.get('email')?.hasError('email')) { Invalid email }`
- Disable submit button until form is valid

### No Loading State on Notifications (Dashboard)

**What happens:** Notifications list has no loading skeleton or spinnier while fetching

**Why it's wrong:**
- User doesn't know if data is loading or empty
- Perceived performance is poor on slow networks

**Do this instead:**
- Check `notifications.isLoading()` signal
- Show spinner or skeleton placeholder: `@if (notifications.isLoading()) { <spinner /> }`

## Error Handling

**Strategy:** Minimal error handling; most errors logged to console only

**Patterns:**
- **Login Errors:** Caught in `auth.store.ts:48-50` — stores error message to `state.error`; Login component displays via `@if (store.error())`
- **HTTP Errors:** Not explicitly handled; 4xx/5xx responses likely cause httpResource to set `.error()` signal (not tested)
- **Bootstrap Errors:** Caught in `main.ts:15` with `.catch(err => console.error(err))`
- **Image Load Errors:** Handled by ImgFallbackDirective — swaps src to placeholder URL

**Missing:**
- Global HTTP error interceptor for 401 (expired token) → no auto-refresh
- 404 page for unknown routes (only wildcard redirect to home)
- Network timeout handling
- User-facing error toast/modal notifications for API failures

## Cross-Cutting Concerns

**Logging:** 
- None structured; only console.error() in bootstrap error handler
- No request/response logging in interceptor
- Feature components don't log their lifecycle

**Validation:**
- Client-side: HTML5 form validation only (required, email type)
- No custom validators (e.g., no "email already exists" check before signup)
- Server-side validation assumed to be done by API

**Authentication:**
- Centralized via AuthStore + authGuard + authInterceptor
- No 2FA, no CSRF tokens, no session timeout
- Token stored in localStorage (vulnerable to XSS if app has injection bugs)

---

*Architecture analysis: 2026-06-25*
