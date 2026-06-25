# Testing Patterns

**Analysis Date:** 2026-06-25

## Test Framework

**Runner:**
- Vitest 4.0.8
- Config: `vite.config.ts`
- Environment: jsdom (DOM simulation for browser APIs)
- Angular integration: @analogjs/vite-plugin-angular

**Assertion Library:**
- Vitest built-in assertions (expect, describe, it)
- No external assertion library required

**Run Commands:**
```bash
npm test              # Run all tests via ng test (configured in package.json)
npm test -- --watch  # Watch mode (inferred from standard vitest patterns)
npm test -- --coverage  # Coverage report via @vitest/coverage-v8
```

## Test File Organization

**Location:**
- Co-located with source files in same directory
- Example: `src/app/shared/stock-images.spec.ts` adjacent to `src/app/shared/stock-images.ts`

**Naming:**
- `.spec.ts` extension for all test files
- Example: `stock-images.spec.ts`

**Structure:**
```
src/
├── app/
│   ├── shared/
│   │   ├── stock-images.ts          (source)
│   │   └── stock-images.spec.ts     (test)
```

**Test discovery:**
- tsconfig.spec.json includes all `src/**/*.spec.ts` files (lines 8-11)
- Only spec files are included in test compilation, not app compilation

## Test Structure

**Suite Organization:**
```typescript
import { describe, it, expect } from 'vitest';
import { isFemaleName, doctorPhoto } from './stock-images';

describe('stock-images', () => {
  it('detecta médicas por el prefijo "Dra."', () => {
    expect(isFemaleName('Dra. Patricia Morales')).toBe(true);
    expect(isFemaleName('Dr. Andrés Castro')).toBe(false);
    expect(isFemaleName('')).toBe(false);
  });

  it('doctorPhoto es determinista para la misma semilla', () => {
    expect(doctorPhoto('seed-1', true)).toBe(doctorPhoto('seed-1', true));
  });

  it('doctorPhoto devuelve un retrato de Unsplash', () => {
    expect(doctorPhoto('abc', false)).toMatch(/^https:\/\/images\.unsplash\.com\/photo-/);
  });
});
```

**Patterns:**
- Setup: Direct imports at top of file, no beforeEach hooks (tests are data-driven)
- Teardown: Not needed - pure functions with no side effects
- Assertion pattern: Direct `expect()` calls with chainable matchers
- Multiple assertions per test when testing related behavior (lines 5-8 in stock-images.spec.ts)

## Mocking

**Framework:** Not detected - vitest provides built-in mocking

**Patterns:**
- Pure functions tested directly without mocks
- No external dependencies in unit tests for stock-images.ts
- Stores (AuthStore) use dependency injection so they can be mocked in component tests

**What to Mock:**
- HTTP clients (AuthStore uses HttpClient)
- Router (LoginComponent injects Router)
- Angular services (AuthStore via inject())

**What NOT to Mock:**
- Pure utility functions (isFemaleName, doctorPhoto, hash)
- Type definitions and interfaces
- Constants (STOCK, PORTRAITS_F, PORTRAITS_M)

**Example (current test - no mocks needed):**
```typescript
// stock-images.spec.ts tests pure functions directly
// No HTTP, no router, no side effects
it('detecta médicas por el prefijo "Dra."', () => {
  expect(isFemaleName('Dra. Patricia Morales')).toBe(true);
});
```

## Fixtures and Factories

**Test Data:**
- Inline test data: Hard-coded test strings and seed values
- Example from stock-images.spec.ts:
  ```typescript
  expect(isFemaleName('Dra. Patricia Morales')).toBe(true);
  expect(isFemaleName('Dr. Andrés Castro')).toBe(false);
  expect(doctorPhoto('seed-1', true)).toBe(doctorPhoto('seed-1', true));
  ```
- Data-driven approach: Multiple assertions per test case

**Location:**
- No shared fixture files detected
- Test data embedded in test files
- Constants defined in source files (STOCK, PORTRAITS_F, PORTRAITS_M) available for test use

## Coverage

**Requirements:** No coverage enforcement detected in configuration

**View Coverage:**
```bash
npm test -- --coverage  # @vitest/coverage-v8 installed but no explicit config
```

**Current state:**
- Only 1 test file exists: `src/app/shared/stock-images.spec.ts`
- 22 TypeScript source files with minimal test coverage
- Coverage gaps: Components, stores, guards, interceptors, directives are untested

## Test Types

**Unit Tests:**
- Scope: Pure functions tested in isolation
- Approach: Direct function calls with assertions
- Example: `stock-images.spec.ts` tests utility functions
- Tools: Vitest with jsdom environment
- Framework: Vitest built-in expect and describe/it

**Integration Tests:**
- Not detected - no integration test files or patterns
- Would require mocking HTTP and routing

**E2E Tests:**
- Not used - no e2e testing framework configured
- No Playwright, Cypress, or similar configuration

## Common Patterns

**Async Testing:**
- Not demonstrated in current test files
- Would use async test functions when testing AuthStore.login()
- Pattern (not yet in codebase):
  ```typescript
  it('async example', async () => {
    const result = await asyncFunction();
    expect(result).toBe(expected);
  });
  ```

**Error Testing:**
```typescript
// Pattern from stock-images.spec.ts
it('detecta que un nombre vacío no es un nombre femenino', () => {
  expect(isFemaleName('')).toBe(false);
});

// Error path testing would follow:
it('handles invalid input gracefully', () => {
  expect(() => functionThatCouldError(badInput)).not.toThrow();
});
```

**Determinism Testing:**
```typescript
// Pattern from stock-images.spec.ts - testing pure function consistency
it('doctorPhoto es determinista para la misma semilla', () => {
  expect(doctorPhoto('seed-1', true)).toBe(doctorPhoto('seed-1', true));
});
```

## Test Execution Environment

**TypeScript Configuration for Tests:**
- `tsconfig.spec.json` extends base `tsconfig.json`
- Output directory: `./out-tsc/spec`
- Includes: All `src/**/*.d.ts` and `src/**/*.spec.ts` files
- Excluded from app build: Spec files are excluded from `tsconfig.app.json`

**Vitest Configuration:**
- `vite.config.ts` configures test environment:
  ```typescript
  test: {
    globals: true,        // describe, it, expect available globally
    environment: 'jsdom'  // DOM APIs simulated for browser testing
  }
  ```

**Dependencies for Testing:**
- vitest@^4.0.8 - Test runner
- @vitest/coverage-v8@^4.0.8 - Coverage reporting
- jsdom@^25.0.0 - DOM simulation

---

*Testing analysis: 2026-06-25*
