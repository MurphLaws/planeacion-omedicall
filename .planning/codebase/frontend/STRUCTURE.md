# Codebase Structure

**Analysis Date:** 2026-06-25

## Directory Layout

```
frontend/
├── .git/                           # Git repository
├── .github/                        # (if present) GitHub Actions CI/CD
├── .planning/                      # GSD planning directory
│   └── codebase/                   # Generated codebase docs (THIS OUTPUT)
├── .vscode/                        # VSCode workspace settings
├── public/                         # Static assets served as-is (images, favicon, etc.)
├── src/
│   ├── main.ts                     # Application bootstrap entry point
│   ├── index.html                  # HTML template
│   ├── styles.scss                 # Global styles (CSS variables, resets)
│   └── app/
│       ├── app.ts                  # Root component (layout, navbar, footer)
│       ├── app.html                # Root template (header, main, footer, router-outlet)
│       ├── app.scss                # Root styles
│       ├── app.routes.ts           # Route definitions (lazy-loaded features)
│       ├── core/                   # Shared core services, auth, models
│       │   ├── auth/
│       │   │   ├── auth.store.ts   # NgRx Signal Store for auth state
│       │   │   ├── auth.guard.ts   # Route guard (CanActivateFn)
│       │   │   └── auth.interceptor.ts  # HTTP interceptor (Bearer token)
│       │   ├── models/
│       │   │   └── models.ts       # TypeScript interfaces (API DTOs)
│       │   └── config.ts           # Configuration (API_BASE URL)
│       ├── features/               # Feature pages (lazy-loaded routes)
│       │   ├── landing/            # Homepage
│       │   │   └── landing.ts      # Component + inline template/styles
│       │   ├── auth/               # Authentication pages
│       │   │   └── login.ts        # Login form (email, password, demo accounts)
│       │   ├── dashboard/          # User dashboard (gated by authGuard)
│       │   │   └── dashboard.ts    # User panel, notifications
│       │   ├── providers/          # Doctor directory
│       │   │   └── providers.ts    # Doctor grid, filtering
│       │   ├── specialties/        # Medical specialties
│       │   │   └── specialties.ts  # Specialties list
│       │   ├── blog/               # Blog pages
│       │   │   ├── blog-list.ts    # Articles list
│       │   │   └── blog-detail.ts  # Article detail view
│       │   ├── admin/              # Admin panel (gated by authGuard)
│       │   │   └── admin.ts        # Admin utilities
│       │   ├── help/               # Help / FAQ
│       │   │   └── help.ts         # Help page content
│       │   └── locations/          # Medical centers / locations
│       │       └── locations.ts    # Locations grid
│       └── shared/                 # Shared directives, components, utilities
│           ├── img-fallback.directive.ts  # Image error fallback handler
│           ├── specialty-icon.ts    # Icon renderer component
│           └── stock-images.ts     # Photo URL generator + name utilities
│           └── stock-images.spec.ts # Tests for stock-images
├── angular.json                    # Angular CLI configuration
├── tsconfig.json                   # TypeScript config (root)
├── tsconfig.app.json               # TypeScript config for app
├── tsconfig.spec.json              # TypeScript config for tests
├── vite.config.ts                  # Vite build configuration (with Angular plugin)
├── package.json                    # Dependencies, scripts
├── package-lock.json               # Locked dependency versions
├── Dockerfile                      # Docker image definition
├── docker-compose.yml              # (if present) Local Docker Compose setup
├── nginx.conf                      # Nginx reverse proxy config for production
├── .dockerignore                   # Docker build ignore list
├── .editorconfig                   # Editor formatting rules
├── .gitignore                      # Git ignore patterns
├── README.md                       # Project documentation
└── ...
```

## Directory Purposes

**public/**
- Purpose: Static assets (images, fonts, favicon) copied to dist/ as-is
- Contains: Usually `favicon.ico`, stock images, icons
- Deployed: Served by web server

**src/**
- Purpose: All source code
- Contains: TypeScript, HTML templates, styles

**src/main.ts**
- Purpose: Entry point; bootstraps Angular application
- Contains: `bootstrapApplication()` with providers (Router, HttpClient, AuthStore)

**src/app/**
- Purpose: Main application code
- Contains: Root component, core services, features, shared utilities

**src/app/core/**
- Purpose: Singleton services and shared configuration
- Contains: `AuthStore`, `authGuard`, `authInterceptor`, API models, config constants
- Accessed by: All features via Angular DI

**src/app/core/auth/**
- Purpose: Authentication state and HTTP middleware
- Contains: Signal store, route guard, HTTP interceptor
- Used by: Features that need auth info; HTTP client automatically

**src/app/core/models/**
- Purpose: TypeScript interfaces for API data
- Contains: `UserDto`, `LoginResponse`, `DoctorSummary`, `ArticleSummary`, `NotificationDto`, etc.
- Used by: Features, AuthStore, httpResource calls

**src/app/features/**
- Purpose: Feature-specific pages and user flows
- Contains: One component per route (lazy-loaded)
- Pattern: Each feature is a standalone component with inline template + styles

**src/app/features/landing/** → `src/app/features/landing/landing.ts`
- Purpose: Marketing homepage
- Fetches: Specialties, featured doctors
- Routes: `''` (root)

**src/app/features/auth/** → `src/app/features/auth/login.ts`
- Purpose: Authentication page
- Routes: `'/login'`

**src/app/features/dashboard/** → `src/app/features/dashboard/dashboard.ts`
- Purpose: Authenticated user panel
- Fetches: Notifications, user data
- Routes: `'/dashboard'` (guarded by authGuard)

**src/app/features/providers/** → `src/app/features/providers/providers.ts`
- Purpose: Doctor directory
- Fetches: All doctors
- Routes: `'/medicos'`

**src/app/features/specialties/** → `src/app/features/specialties/specialties.ts`
- Purpose: Medical specialties listing
- Routes: `'/especialidades'`

**src/app/features/blog/** → `src/app/features/blog/blog-list.ts`, `blog-detail.ts`
- Purpose: Articles / health blog
- Routes: `'/blog'` (list), `'/blog/:slug'` (detail)

**src/app/features/admin/** → `src/app/features/admin/admin.ts`
- Purpose: Admin utilities
- Routes: `'/admin'` (guarded by authGuard)

**src/app/features/help/** → `src/app/features/help/help.ts`
- Purpose: Help / FAQ page
- Routes: `'/ayuda'`

**src/app/features/locations/** → `src/app/features/locations/locations.ts`
- Purpose: Medical centers and locations
- Routes: `'/sedes'`

**src/app/shared/**
- Purpose: Reusable directives, components, and utilities
- Contains: `ImgFallbackDirective`, `SpecialtyIcon`, `stock-images` utility
- Used by: Multiple features

## Key File Locations

**Entry Points:**
- `src/main.ts` — Bootstrap application
- `src/index.html` — HTML template (Angular replaces `<app-root></app-root>`)

**Configuration:**
- `tsconfig.json` — TypeScript compiler options
- `tsconfig.app.json` — App-specific TypeScript config
- `vite.config.ts` — Build tool configuration (Vite + Angular plugin)
- `angular.json` — Angular CLI configuration
- `src/app/core/config.ts` — API_BASE and other app constants

**Core Logic:**
- `src/app/core/auth/auth.store.ts` — Authentication state machine
- `src/app/core/auth/auth.guard.ts` — Route protection logic
- `src/app/core/auth/auth.interceptor.ts` — HTTP token injection
- `src/app/app.routes.ts` — Route definitions and lazy-load configuration

**Testing:**
- `src/app/shared/stock-images.spec.ts` — Test suite for stock-images utility
- `tsconfig.spec.json` — Test-specific TypeScript config

## Naming Conventions

**Files:**
- Feature components: `{feature-name}.ts` (e.g., `landing.ts`, `dashboard.ts`)
- Models: `models.ts` for DTOs; domain models in component files if small
- Utilities: `{utility-name}.ts` (e.g., `stock-images.ts`)
- Directives: `{name}.directive.ts` (e.g., `img-fallback.directive.ts`)
- Tests: `{name}.spec.ts` (e.g., `stock-images.spec.ts`)
- Styling: `{name}.scss` (e.g., `app.scss`)

**Components:**
- Class names: PascalCase (e.g., `Landing`, `Dashboard`, `ImgFallbackDirective`)
- Selector prefix: `app-` (e.g., `app-root`, `app-landing`, `app-dashboard`)
- Standalone: `standalone: true` for all components

**Functions & Variables:**
- camelCase (e.g., `authGuard`, `isAuthenticated`, `httpResource`, `patchState`)
- Constants: UPPERCASE (e.g., `TOKEN_KEY`, `USER_KEY`, `API_BASE`)

**Routes:**
- Spanish path names (e.g., `especialidades`, `medicos`, `sedes`, `ayuda`, `blog`)
- English component names (e.g., `Specialties`, `Providers`, `Locations`, `Help`, `Blog`)

## Where to Add New Code

**New Feature (Page/Route):**
1. Create directory: `src/app/features/{feature-name}/`
2. Create component: `src/app/features/{feature-name}/{feature-name}.ts`
3. Add to routes: `src/app/app.routes.ts` → `{ path: '{route}', loadComponent: () => import(...).then(m => m.ComponentName) }`
4. Add to navbar if needed: `src/app/app.html`

Example for new "Appointments" feature:
```typescript
// src/app/features/appointments/appointments.ts
@Component({
  selector: 'app-appointments',
  standalone: true,
  imports: [/* dependencies */],
  template: `...`,
  styles: `...`
})
export class Appointments { }
```

Then in `src/app/app.routes.ts`:
```typescript
{ path: 'mis-citas', loadComponent: () => import('./features/appointments/appointments').then(m => m.Appointments) }
```

**New Shared Directive/Component:**
1. Create file: `src/app/shared/{name}.directive.ts` or `src/app/shared/{name}.ts`
2. Export from `src/app/shared/`
3. Import in feature components that need it

Example:
```typescript
// src/app/shared/highlight.directive.ts
@Directive({
  selector: '[appHighlight]',
  standalone: true,
  host: { '[style.backgroundColor]': 'color' }
})
export class HighlightDirective { }
```

Then in a feature:
```typescript
import { HighlightDirective } from '../../shared/highlight.directive';

@Component({
  imports: [HighlightDirective],
  template: `<p appHighlight>This is highlighted</p>`
})
export class MyFeature { }
```

**New Core Service:**
1. Create file: `src/app/core/{service-name}.ts`
2. Use `@Injectable({ providedIn: 'root' })`
3. Inject via constructor: `constructor(private svc = inject(MyService))`

Example:
```typescript
// src/app/core/notification.service.ts
@Injectable({ providedIn: 'root' })
export class NotificationService {
  constructor(private http = inject(HttpClient)) {}
  
  notify(title: string, message: string): void {
    // implementation
  }
}
```

**New Utility Function:**
1. Add to existing file (e.g., `stock-images.ts`) or create new `src/app/shared/{utility}.ts`
2. Export as named function
3. Import in components that use it

Example in `src/app/shared/dates.ts`:
```typescript
export function formatDate(date: Date): string {
  return date.toLocaleDateString('es-CO');
}
```

**New Test:**
1. Create `.spec.ts` file next to component/utility
2. Use vitest/jsdom configuration from `vite.config.ts`
3. Run: `npm run test`

## Special Directories

**node_modules/**
- Purpose: Installed npm packages
- Generated: Yes (run `npm install` to regenerate)
- Committed: No (in .gitignore)
- Size: ~500MB typically

**.git/**
- Purpose: Git repository metadata
- Generated: Yes (tracked by Git)
- Committed: No (hidden from commits)

**dist/**
- Purpose: Production build output
- Generated: Yes (run `ng build` or `npm run build`)
- Committed: No (in .gitignore)
- Deployed: Contents served by web server

**.planning/codebase/**
- Purpose: GSD-generated codebase documentation (ARCHITECTURE.md, STRUCTURE.md, etc.)
- Generated: Yes (by /gsd-map-codebase command)
- Committed: Yes
- Used by: /gsd-plan-phase and /gsd-execute-phase to understand codebase patterns

**public/**
- Purpose: Static assets
- Generated: No (manually added)
- Committed: Yes
- Served: As-is by web server

## Environment & Build Configuration

**Angular CLI Build:**
```bash
npm run build                    # Production build (optimized)
npm run build -- --configuration=development  # Dev build (unoptimized)
ng serve                         # Local dev server with hot reload
npm start                        # Alias for ng serve
npm run watch                    # Watch mode
```

**Vite Build:**
- `vite.config.ts` uses `@analogjs/vite-plugin-angular` for Angular support
- Tests run via Vitest: `npm run test`
- Coverage: `npm run test -- --coverage`

**TypeScript:**
- Strict mode enabled (`"strict": true`)
- Target: ES2022
- No implicit overrides, returns, or fallthrough cases

**Source Maps:**
- Dev: Enabled (faster rebuild, debugging)
- Prod: Disabled (smaller bundles)

---

*Structure analysis: 2026-06-25*
