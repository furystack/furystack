# Changelog

## [2.0.6] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

## [2.0.5] - 2026-11-14

### Dependencies

- Patch release to include updated FuryStack dependency versions

### ⬆️ Dependencies

- Updated dependencies

## [2.0.4] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

## [2.0.3] - 2026-08-26

### ⬆️ Dependencies

- Updated dependencies
- Raised dev `typescript` to `^7.0.2`, `@types/node` to `^26.1.1`, and `vitest` to `^4.1.10`. No source changes — dev-tooling bump only.

## [2.0.2] - 2026-06-05

### 👷 CI

- Raised the minimum supported Node.js to `>=24.0.0` (Node 24 LTS) in `engines`, dropping Node 22.

### ⬆️ Dependencies

- Bumped dev `vitest` to `^4.1.8`. No source changes — dev-tooling bump only.

## [2.0.1] - 2026-05-21

### 📚 Documentation

- Rewrote JSDoc on `I18nService` and `createLanguage` to follow the new value-test guidance: dropped restate-the-type narration, kept intent / trade-offs / constraints, and added type-only imports for cross-file `{@link}` targets.

### ⬆️ Dependencies

- Bump dev `vitest` to `^4.1.5`.
- Bumped `@types/node` to `^25.9.1` and `vitest` to `^4.1.7`. No source changes — dev-tooling bump only.

## [2.0.0] - 2026-04-25

### 💥 Breaking Changes

`I18NService` is no longer a shared library-level DI token. See the [v7 migration guide](../../docs/migrations/v7-functional-di.md) for rationale, recipes, and pitfalls.

- Removed the shared `I18NService` DI token and the `useI18N(injector, ...languages)` helper.
- Added `defineI18N<TKeys>(defaultLanguage, ...additionalLanguages)` — mints a per-app singleton token that preserves literal-key inference. Declare it once at module scope:
  ```ts
  export const AppI18n = defineI18N(en, de)
  const service = injector.get(AppI18n)
  ```
- `I18NServiceImpl` is still exported for direct instantiation in tests.

## [1.0.38] - 2026-04-17

### ⬆️ Dependencies

- Raised `@types/node` to ^25.6.0, `typescript` to ^6.0.3, and `vitest` to ^4.1.4 so package development matches the workspace toolchain.

## [1.0.37] - 2026-03-27

### ⬆️ Dependencies

- Updated `vitest` to ^4.1.2

## [1.0.36] - 2026-03-25

### 📦 Build

- Removed deprecated `baseUrl` from tsconfig.json for TypeScript 6 compatibility

### ⬆️ Dependencies

- Upgraded `typescript` from ^5.9.3 to ^6.0.2
- Upgraded `vitest` from ^4.1.0 to ^4.1.1

## [1.0.35] - 2026-03-19

### ✨ Features

- Updated development dependencies and TypeScript project references.

### ⬆️ Dependencies

- Upgraded `vite` from ^7.3.1 to ^8.0.0 for improved build performance and new features
- Upgraded `vitest` from ^4.0.18 to ^4.1.0
- Upgraded `@vitest/coverage-istanbul` from ^4.0.18 to ^4.1.0

## [1.0.34] - 2026-03-07

### ⬆️ Dependencies

- Updated `@types/node` from `^25.3.1` to `^25.3.5`

## [1.0.33] - 2026-03-06

### 📦 Build

- Updated TypeScript project references

## [1.0.32] - 2026-03-03

### ⬆️ Dependencies

- Updated `@furystack/utils` with EventHub listener error handling

## [1.0.31] - 2026-02-26

### ⬆️ Dependencies

- Bumped `@types/node` from ^25.3.0 to ^25.3.1

## [1.0.30] - 2026-02-19

### ⬆️ Dependencies

- Updated `@furystack/inject`

## [1.0.29] - 2026-02-11

### ⬆️ Dependencies

- Bump `vitest` from `^4.0.17` to `^4.0.18`
- Bump `@types/node` from `^25.0.10` to `^25.2.3`
- Updated internal dependencies

## [1.0.28] - 2026-02-09

### ⬆️ Dependencies

- Updated `@furystack/*` dependencies

## [1.0.27] - 2026-01-26

### 🔧 Chores

- Standardized author format, improved keywords, removed obsolete `gitHead`, added `engines` (Node 22+) and `sideEffects: false`

## [1.0.26] - 2026-01-26

### ⬆️ Dependencies

- Updated `@furystack/inject` with fix for singleton injector reference being overwritten by child injectors

## [1.0.25] - 2026-01-22

### ⬆️ Dependencies

- Dependency updates

### 🔧 Chores

- Migrated to centralized changelog management system
