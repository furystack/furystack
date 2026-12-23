# Changelog

## [9.0.6] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

## [9.0.5] - 2026-11-14

### Dependencies

- Patch release to include updated FuryStack dependency versions

### ⬆️ Dependencies

- Updated dependencies

## [9.0.4] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

## [9.0.3] - 2026-08-26

### ⬆️ Dependencies

- Raised dev `typescript` to `^7.0.2` and `vitest` to `^4.1.10`. No source changes — dev-tooling bump only.
- Updated dependencies

## [9.0.2] - 2026-06-05

### 👷 CI

- Raised the minimum supported Node.js to `>=24.0.0` (Node 24 LTS) in `engines`, dropping Node 22.

### ⬆️ Dependencies

- Bumped dev `vitest` to `^4.1.8`. No source changes — dev-tooling bump only.

## [9.0.1] - 2026-05-21

### 📚 Documentation

- Rewrote JSDoc on `Logger`, `LoggerCollection`, and the log entry types to follow the new value-test guidance: dropped restate-the-type narration, kept intent / trade-offs / constraints around scoping and listener error handling.

### ⬆️ Dependencies

- Bump dev `vitest` to `^4.1.5`.
- Bumped `vitest` to `^4.1.7`. No source changes — dev-tooling bump only.

## [9.0.0] - 2026-04-25

### 💥 Breaking Changes

Logger internals migrated to functional DI. See the [v7 migration guide](../../docs/migrations/v7-functional-di.md) for rationale, recipes, and pitfalls.

- `useLogging(injector, ...loggers)` and `getLogger(injector)` keep their public shapes; each entry may be a `Logger` instance or a `Token<Logger, 'singleton'>`. Internally the helper now uses `injector.bind(LoggerRegistry, ...)` + `injector.invalidate(LoggerCollection)` instead of `setExplicitInstance`.
- Custom loggers are declared via `defineService({ name, lifetime: 'singleton', factory: () => yourLogger })` — the `@Injectable({ lifetime: 'singleton' })` decorator pattern no longer exists.
- **Removed `AbstractLogger`.** Custom loggers now compose `createLogger(backend)` instead of extending a base class. `backend` is a `LoggerBackend = <TData>(entry: LeveledLogEntry<TData>) => Promise<void>` that persists one leveled entry; `createLogger` wires level convenience methods, `withScope`, and the error-isolation escalation ladder (`error` → `fatal`; `fatal` persistence failures fall back to `console.error`). See the README for a full recipe.
- Added `useScopedLogger(ctx)` helper for use inside `defineService` factories: returns a `ScopedLogger` whose scope is the owning service's token name.

## [8.1.5] - 2026-04-17

### ⬆️ Dependencies

- Raised `typescript` to ^6.0.3 and `vitest` to ^4.1.4 so package builds and tests track the workspace toolchain.

## [8.1.4] - 2026-03-27

### ⬆️ Dependencies

- Updated `vitest` to ^4.1.2

## [8.1.3] - 2026-03-25

### 📦 Build

- Removed deprecated `baseUrl` from tsconfig.json for TypeScript 6 compatibility

### ⬆️ Dependencies

- Upgraded `typescript` from ^5.9.3 to ^6.0.2
- Upgraded `vitest` from ^4.1.0 to ^4.1.1

## [8.1.2] - 2026-03-19

### ⬆️ Dependencies

- Upgraded `vite` from ^7.3.1 to ^8.0.0 for improved build performance and new features
- Upgraded `vitest` from ^4.0.18 to ^4.1.0
- Upgraded `@vitest/coverage-istanbul` from ^4.0.18 to ^4.1.0

## [8.1.1] - 2026-03-06

### ⬆️ Dependencies

- Updated internal FuryStack dependencies

## [8.1.0] - 2026-03-03

### 🐛 Bug Fixes

- `AbstractLogger.fatal()` now catches errors from `addEntry()` and logs them via `console.error` instead of letting them propagate — fatal log persistence failures no longer crash the caller

### 🧪 Tests

- Added test verifying `fatal()` does not throw when `addEntry()` fails

## [8.0.30] - 2026-02-11

### ⬆️ Dependencies

- Bump `vitest` from `^4.0.17` to `^4.0.18`
- Updated internal dependencies

## [8.0.29] - 2026-02-09

### ⬆️ Dependencies

- Updated `@furystack/*` dependencies

## [8.0.28] - 2026-01-26

### 🔧 Chores

- Standardized author format, improved keywords, removed obsolete `gitHead`, added `engines` (Node 22+) and `sideEffects: false`

## [8.0.27] - 2026-01-26

### ⬆️ Dependencies

- Updated `@furystack/inject` with fix for singleton injector reference being overwritten by child injectors

## [8.0.26] - 2026-01-22

### ⬆️ Dependencies

- Dependency updates

### 📚 Documentation

- Improved README with clearer examples and better structure

### 🔧 Chores

- Migrated to centralized changelog management system
