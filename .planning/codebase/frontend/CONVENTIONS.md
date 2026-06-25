# Coding Conventions

**Analysis Date:** 2026-06-25

## Naming Patterns

**Files:**
- Standalone components: PascalCase with `.ts` extension (e.g., `Login.ts`, `App.ts`)
- Shared utilities/functions: camelCase with descriptive names (e.g., `stock-images.ts`, `auth.guard.ts`)
- Feature components: Singular PascalCase (e.g., `BlogList.ts`, `BlogDetail.ts`)
- Services/stores: descriptive names with `.store.ts` or `.guard.ts` suffix (e.g., `auth.store.ts`, `auth.guard.ts`)
- Directives: descriptive names with `.directive.ts` suffix (e.g., `img-fallback.directive.ts`)

**Functions:**
- camelCase for all functions
- Public functions are exported as named exports
- Guard functions: camelCase starting with `auth` prefix (e.g., `authGuard`)
- HTTP interceptors: camelCase ending with `Interceptor` (e.g., `authInterceptor`)
- Helper functions: descriptive verbs (e.g., `isFemaleName`, `doctorPhoto`, `hash`)

**Variables:**
- camelCase for all local variables and properties
- Protected/private class members use `protected` or `private` keywords
- Signal values use lowercase names (e.g., `email`, `password`, `loading`, `error`)
- Configuration constants: SCREAMING_SNAKE_CASE (e.g., `TOKEN_KEY`, `USER_KEY`, `API_BASE`)
- Constants exported: PascalCase objects (e.g., `STOCK`, `PORTRAITS_F`, `PORTRAITS_M`)

**Types:**
- Interfaces: PascalCase with `Dto` or `Response` suffix for data transfer (e.g., `UserDto`, `LoginResponse`, `ArticleSummary`)
- Type parameters: Single uppercase letter or descriptive PascalCase (e.g., `T`, `State`)
- Authentication state: `AuthState` interface with camelCase properties

## Code Style

**Formatting:**
- Prettier configured in `package.json`
- Print width: 100 characters
- Single quotes: enabled
- HTML files use Angular parser

**Linting:**
- TypeScript strict mode enabled in `tsconfig.json`
- Strict compiler options enforced:
  - `strict: true` - Enables all strict type checks
  - `noImplicitOverride: true` - Requires override keyword
  - `noPropertyAccessFromIndexSignature: true` - No index signature access
  - `noImplicitReturns: true` - All code paths return a value
  - `noFallthroughCasesInSwitch: true` - Switch cases must have breaks

**Angular Template Style:**
- Standalone components: `standalone: true` on all `@Component` decorators
- Imports array: Lists all required modules (e.g., `[RouterLink, CommonModule, FormsModule]`)
- Template syntax: Modern Angular 21 control flow (@if, @for, @switch, @empty, @case)
- Event binding: `(ngSubmit)="method()"` or `(click)="method()"`
- Two-way binding: `[(ngModel)]="propertyName"`
- Property binding: `[property]="value"` for inputs and attributes
- String interpolation: `{{ variable }}` or `{{ variable | pipe }}`

## Import Organization

**Order:**
1. Angular framework imports (`@angular/*`)
2. Third-party library imports (`@ngrx/*`, `rxjs`)
3. Local project imports (relative paths like `../../core/models/models`)
4. Side-effect imports last (if any)

**Path Aliases:**
- No path aliases configured - relative imports used throughout
- Import paths follow folder structure: `../../core/`, `../../shared/`, `../../features/`

**Example pattern from `src/app/features/auth/login.ts`:**
```typescript
import { Component, inject, signal } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { Router } from '@angular/router';
import { AuthStore } from '../../core/auth/auth.store';
import { ImgFallbackDirective } from '../../shared/img-fallback.directive';
import { STOCK } from '../../shared/stock-images';
```

## Error Handling

**Patterns:**
- Try/catch blocks for JSON parsing errors: `src/app/core/auth/auth.store.ts` (lines 26-30)
- Error states stored in signal store: `store.error()` property
- HTTP errors handled via `.subscribe()` error callback (lines 48-51 in auth.store.ts)
- Silent error recovery for browser storage: catch block with comment explaining fallback behavior
- User-facing error messages through store error property (e.g., 'Credenciales inválidas')
- Console error logging for unhandled bootstrap errors: `src/main.ts` (line 15) - `console.error(err)`

**Pattern example from `src/app/core/auth/auth.store.ts`:**
```typescript
http.post<LoginResponse>(`${API_BASE}/api/auth/login`, { email, password })
  .subscribe({
    next: (res) => {
      // Success handling
    },
    error: () => {
      patchState(store, { loading: false, error: 'Credenciales inválidas' });
      reject();
    }
  });
```

## Logging

**Framework:** console object (no external logging framework)

**Patterns:**
- `console.error()` for bootstrap errors: `src/main.ts` line 15
- Error handling via store error property for user-facing messages
- No debug/info logging in production code
- Comments explain fallback behavior instead of logging silent failures

## Comments

**When to Comment:**
- File headers explaining module purpose (e.g., `src/app/shared/stock-images.ts` lines 1-6)
- Business logic explanations (e.g., gender detection rationale, deterministic portrait selection)
- Configuration constants need context (e.g., token key names)
- Workarounds or non-obvious decisions (e.g., "fallback: sin usuario" in auth.store.ts)

**JSDoc/TSDoc:**
- Used for public functions: `src/app/shared/stock-images.ts` includes JSDoc comments
- Format: `/** Description */` above functions
- Example from stock-images.ts:
  ```typescript
  /** ¿El nombre corresponde a una médica? (prefijo "Dra."). */
  export function isFemaleName(name: string): boolean { ... }
  
  /** Retrato profesional estable para un médico, según género y semilla. */
  export function doctorPhoto(seed: string, female: boolean, w = 400): string { ... }
  ```

## Function Design

**Size:** Functions are kept small and focused (mostly 5-20 lines)

**Parameters:**
- Parameters are typed explicitly
- Default parameters used for optional values (e.g., `w = 400` in `doctorPhoto()`)
- No parameter objects (flat parameter lists)

**Return Values:**
- Functions return typed values explicitly
- Promise<void> used for async operations
- Boolean returns for predicates (e.g., `isFemaleName()`)
- String returns for URL generation (e.g., `doctorPhoto()`)

**Example from `src/app/shared/stock-images.ts`:**
```typescript
function hash(seed: string): number {
  let h = 0;
  for (let i = 0; i < seed.length; i++) h = (h * 31 + seed.charCodeAt(i)) | 0;
  return Math.abs(h);
}
```

## Module Design

**Exports:**
- Named exports for all public functions and classes
- Explicit `export` keyword on declarations
- Example: `export const STOCK = { ... }`
- Example: `export function isFemaleName(name: string): boolean`
- Example: `export class Login { ... }`

**Barrel Files:**
- Not used - imports are direct to source files
- Each feature/component is imported individually from its own file

**Signal-based state:**
- Angular signals with `signalStore()` for reactive state (AuthStore)
- State accessed via `store.property()` getter functions
- State mutated via methods that use `patchState()`
- Computed properties created with `withComputed()` decorator

---

*Convention analysis: 2026-06-25*
