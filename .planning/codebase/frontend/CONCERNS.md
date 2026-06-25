# Codebase Concerns

**Analysis Date:** 2026-06-25

## Tech Debt

**Hardcoded API Base URL:**
- Issue: API endpoint is hardcoded to `http://localhost:5000` in development config
- Files: `src/app/core/config.ts`
- Impact: Cannot dynamically switch API endpoints without rebuilding. Build process depends on environment substitution (via envsubst) to work in production, but the source code still has hardcoded localhost
- Fix approach: Use environment-aware configuration loading at runtime (e.g., read from window config or environment variables injected at build time). Consider implementing a factory function that reads from `window.API_BASE` or similar, allowing post-deployment configuration without rebuilds.

**Limited Error State Handling in httpResource:**
- Issue: Components using `httpResource()` don't handle error states - only defaultValue for initial state
- Files: `src/app/features/landing/landing.ts`, `src/app/features/providers/providers.ts`, `src/app/features/specialties/specialties.ts`, `src/app/features/admin/admin.ts`, `src/app/features/blog/blog-list.ts`, `src/app/features/dashboard/dashboard.ts`
- Impact: When API calls fail, users see "Cargando…" indefinitely or empty lists. No error message or retry capability for end users
- Fix approach: Enhance httpResource calls to track and display error states. Add error slot to templates with retry buttons. Consider wrapper utility for consistent error handling across all data fetching

**Login Component Password Demo Credentials Visible:**
- Issue: Demo credentials and password are hardcoded and displayed in UI
- Files: `src/app/features/auth/login.ts` (lines 72-86)
- Impact: Security risk in production if code isn't removed. Even if this is intentional for sandbox, credentials are visible in source
- Fix approach: Wrap demo section in environment check (DEV only), or remove entirely before production deployment. Store credentials in secure config, not templates

**No CSRF Protection:**
- Issue: No CSRF token implementation or validation
- Files: All POST endpoints in `src/app/features/dashboard/dashboard.ts` (markRead), `src/app/core/auth/auth.store.ts` (login)
- Impact: Form-based attacks possible if app is vulnerable to CSRF
- Fix approach: Implement CSRF token middleware in HTTP interceptor. Backend should issue CSRF token with login response and validate on state-changing requests

## Known Bugs

**Unused Import in Main:**
- Symptoms: Unused import in bootstrap
- Files: `src/main.ts` (line 15) - error handler logs but doesn't prevent app initialization
- Trigger: App initialization error
- Workaround: Error is caught but silently logged to console

**Blog Slug Handling Edge Case:**
- Symptoms: Blog detail loads with undefined slug if route parameter is missing
- Files: `src/app/features/blog/blog-detail.ts` (lines 40, 44)
- Trigger: Navigate to `/blog/` without slug
- Workaround: Guard against undefined slug in httpResource URL construction (already done with `this.slug() ?`), but 404 still occurs

## Security Considerations

**localStorage Token Storage:**
- Risk: JWT tokens stored in plain localStorage without expiration validation
- Files: `src/app/core/auth/auth.store.ts` (lines 21-31, 44-45, 57-58)
- Current mitigation: Tokens are HttpOnly-safe on server side, but frontend stores access token in localStorage (can be accessed by XSS)
- Recommendations: 
  - Validate token expiration before use (check `expiresAt` field from login response)
  - Implement token refresh mechanism
  - Consider httpOnly cookie storage if backend supports it
  - Add Content Security Policy headers to prevent XSS

**No Input Validation on Login Form:**
- Risk: Email and password fields accept any input - minimal client-side validation
- Files: `src/app/features/auth/login.ts` (lines 41-59)
- Current mitigation: HTML5 `required` and `type=email` attributes only
- Recommendations: 
  - Add explicit email regex validation
  - Add minimum password length check
  - Provide user-friendly validation messages

**External Image URLs Not Validated:**
- Risk: Stock images from Unsplash and fallback images loaded from external CDNs without integrity checking
- Files: `src/app/shared/stock-images.ts`, `src/app/features/landing/landing.ts` (lines 388-392)
- Current mitigation: Fallback directive provides clinic image on failure
- Recommendations: 
  - Add Subresource Integrity (SRI) attributes for critical images
  - Consider proxying images through backend for additional validation

**No Rate Limiting on API Calls:**
- Risk: Frontend can make unlimited requests to backend endpoints
- Files: All httpResource calls throughout app
- Current mitigation: None
- Recommendations: 
  - Implement client-side request debouncing/throttling
  - Add retry logic with exponential backoff for failed requests
  - Consider implementing rate-limit aware error handling based on 429 responses

## Performance Bottlenecks

**Large Landing Page Component:**
- Problem: Landing component is 431 lines with inline styles and all data fetching
- Files: `src/app/features/landing/landing.ts`
- Cause: Monolithic component design with template, logic, and styles all in one file
- Improvement path: 
  - Extract featured doctors, top specialties, testimonials into separate child components
  - Move large style block to external SCSS file
  - Consider lazy-loading below-the-fold sections

**No Image Optimization:**
- Problem: External images not optimized for different screen sizes
- Files: Multiple feature components using image display
- Cause: Using Unsplash image URLs with fixed width parameters, no responsive srcset
- Improvement path: 
  - Implement picture element with multiple image sources
  - Use modern image formats (WebP) with fallbacks
  - Consider using Angular imageOptimize directive (if available in v21)

**httpResource Refetches Entire Lists:**
- Problem: Dashboard reload() refetches entire notifications list instead of patching changed item
- Files: `src/app/features/dashboard/dashboard.ts` (line 72)
- Cause: No partial update support in httpResource API
- Improvement path: 
  - Implement optimistic UI updates that patch local state
  - Only refetch if notification list is small or if partial updates fail

**No Pagination on Large Lists:**
- Problem: Admin panel and providers list load all records at once
- Files: `src/app/features/admin/admin.ts`, `src/app/features/providers/providers.ts`
- Cause: API likely returns all records without pagination
- Improvement path: 
  - Implement cursor-based or offset pagination
  - Load items incrementally as user scrolls (infinite scroll)
  - Add page size parameter to queries

## Fragile Areas

**AuthStore with Promise-based API:**
- Files: `src/app/core/auth/auth.store.ts` (lines 37-54)
- Why fragile: Mixing Promises with RxJS subscriptions. Observable error not fully typed, generic error message
- Safe modification: 
  - Use signal-based state instead of Promise wrapping
  - Properly type error responses from backend
  - Test all error paths (network error, invalid credentials, server 500)
- Test coverage: Only one test file exists (stock-images.spec.ts), no auth store tests

**Route Protection Based on isAuthenticated Signal:**
- Files: `src/app/core/auth/auth.guard.ts`, `src/app/app.routes.ts`
- Why fragile: Guard depends on client-side signal state which can be cleared on page reload. No backend validation required for protected routes
- Safe modification: 
  - Backend must validate every request to protected endpoints
  - Guard should also check token validity, not just existence
  - Add pre-check to validate token before allowing navigation
- Test coverage: No tests for auth guard

**Unsplash Image Pool Dependency:**
- Files: `src/app/shared/stock-images.ts` (lines 20-32)
- Why fragile: Only 3 male and 5 female portrait IDs. If Unsplash removes/changes these photos, all doctors display broken images
- Safe modification: 
  - Host critical images locally instead of relying on Unsplash
  - Implement image fallback strategy that doesn't degrade UX
  - Monitor for 404s in production
- Test coverage: Determinism tested, but not image availability

**Timezone Handling in Date Displays:**
- Files: Components using DatePipe (e.g., `src/app/features/blog/blog-detail.ts` line 21, dashboard line 28)
- Why fragile: `{{ date | date:'short' }}` uses browser timezone without explicit handling
- Safe modification: 
  - Standardize on UTC timestamps from backend
  - Use explicit timezone directives in date pipes
  - Test in multiple timezones

## Scaling Limits

**No API Request Caching:**
- Current capacity: Each component refetches same data independently
- Limit: Multiple components fetch `/api/providers`, `/api/catalog/specialties` etc. without sharing
- Scaling path: 
  - Implement HTTP cache headers (Cache-Control)
  - Use ngrx or local signal cache to share fetched data
  - Add request deduplication middleware

**Single httpResource Instance Per Component:**
- Current capacity: Each feature component creates independent resource instances
- Limit: Landing loads doctors AND specialties independently, admin loads all three
- Scaling path: 
  - Create shared data service with singleton resources
  - Share resources across components via dependency injection
  - Implement cache invalidation strategy

**localStorage Token Storage Limit:**
- Current capacity: localStorage has ~5-10MB limit
- Limit: If user data or cached responses grow, storage quota could exceed
- Scaling path: 
  - Monitor storage usage
  - Implement storage quota management
  - Consider sessionStorage for session-only data

## Dependencies at Risk

**Analog/Vite Plugin Angular Version Alignment:**
- Risk: @analogjs/vite-plugin-angular required for vite compatibility, but Analog may not keep pace with Angular releases
- Impact: Future Angular updates may break build process
- Migration plan: 
  - Monitor Analog releases for Angular 21+ support
  - Consider native Angular vite support if/when available
  - Have fallback plan to use Angular CLI builder

**Vitest and Vite Alignment:**
- Risk: vitest ^4 and vite ^7 recently aligned (commit a224426), earlier versions were incompatible
- Impact: Dependency updates could introduce breaking changes
- Migration plan: 
  - Lock vitest/vite versions carefully
  - Test each version bump in CI before promoting
  - Document compatibility matrix

**Unsplash API Rate Limits:**
- Risk: Using Unsplash images without API key means no rate limit guarantees
- Impact: Images may fail to load if CDN experiences issues or rate limits apply
- Migration plan: 
  - Register Unsplash API key for production
  - Implement image serving proxy on backend
  - Host critical portraits locally

## Missing Critical Features

**No Data Refresh/Sync Mechanism:**
- Problem: Data loaded once on component init, never refetches unless user manually reloads
- Blocks: Real-time features, notifications about doctor availability changes
- Fix approach: 
  - Add periodic polling for critical data
  - Implement WebSocket connection for real-time updates
  - Add manual refresh button on data-heavy pages

**No Offline Support:**
- Problem: App requires constant internet connectivity
- Blocks: Users cannot view cached information while offline
- Fix approach: 
  - Implement service worker for offline caching
  - Store critical data (doctors, specialties) in IndexedDB
  - Show offline indicator and graceful degradation

**No Accessibility Features Beyond ARIA Basics:**
- Problem: Limited ARIA labels, no keyboard navigation testing, no screen reader testing
- Blocks: Non-visual users cannot navigate effectively
- Fix approach: 
  - Add comprehensive ARIA labels to interactive elements
  - Test with screen readers (NVDA, JAWS)
  - Implement keyboard-only navigation support

**No Analytics or Telemetry:**
- Problem: No way to track user behavior or errors in production
- Blocks: Can't identify performance issues or UX problems
- Fix approach: 
  - Add Google Analytics or equivalent
  - Implement error tracking (Sentry)
  - Add page view tracking for landing metrics

## Test Coverage Gaps

**No Auth Store Tests:**
- What's not tested: Login success/failure, logout, token persistence, error scenarios
- Files: `src/app/core/auth/auth.store.ts`
- Risk: Auth broken in production undetected, token handling bugs in edge cases
- Priority: High

**No Auth Guard Tests:**
- What's not tested: Guard redirect logic, authenticated vs unauthenticated users, navigation
- Files: `src/app/core/auth/auth.guard.ts`
- Risk: Unauthorized access to protected routes, broken redirects
- Priority: High

**No Component Integration Tests:**
- What's not tested: Component data loading, error states, user interactions
- Files: All feature components (`src/app/features/**/*.ts`)
- Risk: UI broken in production, API errors not handled
- Priority: Medium

**No HTTP Interceptor Tests:**
- What's not tested: Token injection, auth header presence, non-login endpoints
- Files: `src/app/core/auth/auth.interceptor.ts`
- Risk: Token not sent to protected endpoints, auth failures in production
- Priority: High

**No E2E Tests:**
- What's not tested: Full user flows (login → browse → navigate)
- Files: No e2e test suite configured
- Risk: Broken routes, navigation failures, session management issues
- Priority: Medium

---

*Concerns audit: 2026-06-25*
