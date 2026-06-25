# Technology Stack

**Analysis Date:** 2026-06-25

## Languages

**Primary:**
- TypeScript 5.9.2 - Application logic and components

**Secondary:**
- HTML/CSS (SCSS) - Templates and styling
- JavaScript - Runtime (via TypeScript compilation)

## Runtime

**Environment:**
- Node.js 22 (Alpine Linux in Docker) - Build environment
- Browser - Angular application runs in the browser via Fetch API

**Package Manager:**
- npm - Dependency management
- Lockfile: `package-lock.json` present (CI uses `npm ci`)

## Frameworks

**Core:**
- Angular 21.0.0 - Frontend framework with standalone components
  - @angular/core: Core application framework
  - @angular/common: Common directives and services
  - @angular/router: Routing (defined in `src/app/app.routes.ts`)
  - @angular/forms: Form handling
  - @angular/animations: UI animations
  - @angular/platform-browser: DOM rendering
  - @angular/build: Official build system (replaces ng-webpack)

**State Management:**
- @ngrx/signals 21.0.0 - Reactive state management (used in `src/app/core/auth/auth.store.ts`)

**HTTP & Data:**
- HttpClient (built-in @angular/common/http) - REST API communication with Bearer token auth
- httpResource (Angular 21 signal-based API) - Declarative data fetching in components

**Testing:**
- Vitest 4.0.8 - Unit test runner (configured via `vitest.config.ts`)
- @vitest/coverage-v8 4.0.8 - Coverage reporting
- jsdom 25.0.0 - DOM environment for tests
- Angular @angular/build:unit-test builder - Test harness

**Build/Dev:**
- Vite 7.0.0 - Build tool (configured via `vite.config.ts` with @analogjs/vite-plugin-angular)
- @angular/compiler-cli 21.0.0 - Angular template and decorator compilation
- @angular/cli 21.0.0 - CLI tooling (deprecated ng commands still work)

## Key Dependencies

**Critical:**
- rxjs 7.8.0 - Reactive programming for Angular observables and subscriptions
- tslib 2.3.0 - TypeScript runtime helpers (importHelpers: true in tsconfig.json)

**Infrastructure:**
- @analogjs/vite-plugin-angular - Integration between Vite and Angular (new build pipeline)

## Configuration

**Environment:**
- API Base URL: Defined in `src/app/core/config.ts` as `API_BASE = 'http://localhost:5000'`
- Configurable at build time via Dockerfile `--build-arg API_BASE` and sed substitution in `src/app/core/config.ts`
- Railway/production deployments: Docker passes `API_BASE` at build time; Nginx template substitutes `${PORT}` at startup

**Build:**
- `angular.json` - Angular CLI configuration (entry: `src/main.ts`, output: `dist/omedicall-frontend/browser`)
- `tsconfig.json` - TypeScript configuration (strict mode, ES2022 target, importHelpers enabled)
- `tsconfig.app.json` - Application-specific TS config
- `tsconfig.spec.json` - Test-specific TS config
- `vite.config.ts` - Vite configuration for dev server and build optimization
- `Dockerfile` - Multi-stage build (Node.js 22 build → Nginx Alpine production)
- `nginx.conf` - Nginx template for SPA routing (envsubst substitutes `${PORT}`)

## Platform Requirements

**Development:**
- Node.js 22.x LTS
- npm 10.x or higher
- Git for version control

**Production:**
- Docker runtime (Alpine-based Nginx)
- Environment variable: `PORT` (injected by Railway; defaults to 80 in Dockerfile)
- API server accessible at configured `API_BASE` URL (default: `http://localhost:5000` for local dev)

## Build Output

- Output path: `dist/omedicall-frontend/browser/` (standard Angular 21 output)
- Hashing: All assets in production build (`outputHashing: all` in angular.json)
- Bundle budgets enforced: 500KB warning / 1MB error (initial), 8KB warning / 16KB error (component styles)
- Served via Nginx with SPA fallback routing (try_files $uri $uri/ /index.html)

## Tooling

**Formatting:**
- Prettier - Code formatting (configured in `package.json` with printWidth: 100, singleQuote: true)
- Custom parser for HTML: `angular` parser for `*.html` files
- EditorConfig (`.editorconfig`) - 2-space indents, UTF-8, single quotes in TypeScript

**Development Server:**
- Vite dev server (via `npm start` → `ng serve`)
- Zoneless change detection enabled (provideZonelessChangeDetection in bootstrap)

---

*Stack analysis: 2026-06-25*
