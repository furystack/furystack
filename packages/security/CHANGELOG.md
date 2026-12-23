# Changelog

## [8.0.6] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

## [8.0.5] - 2026-11-14

### 🧹 Chores

- Cleaned up `PasswordCheckResult` by removing an obsolete TODO from the failed-result reason type.

### Dependencies

- Patch release to include updated FuryStack dependency versions

### 🐛 Bug Fixes

- `resetPasswordForUser` now removes the reset token after a successful password reset so tokens cannot be reused
- `checkPasswordForUser` performs a dummy verification when the user does not exist to reduce username timing differences

### ⬆️ Dependencies

- Updated dependencies

### Documentation

- Added cross-link to the in-repo [full-stack monorepo guide](../../docs/getting-started/fullstack-monorepo.md) for password/auth bootstrap and first-user seeding patterns

## [8.0.4] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

## [8.0.3] - 2026-08-26

### ⬆️ Dependencies

- Updated dependencies
- Raised dev `typescript` to `^7.0.2`, `@types/node` to `^26.1.1`, and `vitest` to `^4.1.10`. No source changes — dev-tooling bump only.

## [8.0.2] - 2026-06-05

### 👷 CI

- Raised the minimum supported Node.js to `>=24.0.0` (Node 24 LTS) in `engines`, dropping Node 22.

### ⬆️ Dependencies

- Bumped dev `vitest` to `^4.1.8`. No source changes — dev-tooling bump only.

## [8.0.1] - 2026-05-21

### 📚 Documentation

- Rewrote JSDoc on the error classes (`PasswordComplexityError`, `UnauthenticatedError`), the model types (`PasswordCredential`, `PasswordResetToken`), and the bundled password-complexity rules (`containsLowercase`, `containsUppercase`, `minLength`, `maxLength`) to follow the new value-test guidance: dropped restate-the-type narration, kept intent / trade-offs / constraints.

### ⬆️ Dependencies

- Bump dev `vitest` to `^4.1.5`.
- Bumped `@types/node` to `^25.9.1` and `vitest` to `^4.1.7`. No source changes — dev-tooling bump only.

## [8.0.0] - 2026-04-25

### 💥 Breaking Changes

Password policy, hasher, and authenticator are now DI tokens, not `@Injectable` classes. See the [v7 migration guide](../../docs/migrations/v7-functional-di.md) for rationale, recipes, and pitfalls.

- Removed the `@Injectable`-based `PasswordAuthenticator` and `CryptoPasswordHasher` classes. Resolve them as tokens via `injector.get(PasswordAuthenticator)` / `injector.get(CryptoPasswordHasher)`.
- Added `SecurityPolicy` interface + token. `usePasswordPolicy(injector, overrides?)` binds the settings, the hasher defaults, and the authenticator token.
- `PasswordCredentialStore` and `PasswordResetTokenStore` are now throw-by-default `StoreToken`s. Apps must `injector.bind(…, factory)` a persistent implementation before resolving anything downstream.

## [7.0.9] - 2026-04-17

### ⬆️ Dependencies

- Raised `@types/node` to ^25.6.0, `typescript` to ^6.0.3, and `vitest` to ^4.1.4 so package development matches the workspace toolchain.

## [7.0.8] - 2026-03-27

### ⬆️ Dependencies

- Updated `vitest` to ^4.1.2

## [7.0.7] - 2026-03-25

### 📦 Build

- Removed deprecated `baseUrl` from tsconfig.json for TypeScript 6 compatibility

### ⬆️ Dependencies

- Upgraded `typescript` from ^5.9.3 to ^6.0.2
- Upgraded `vitest` from ^4.1.0 to ^4.1.1

## [7.0.6] - 2026-03-19

### ✨ Features

- Updated `@furystack/core` dependency to the latest major version.

### ⬆️ Dependencies

- Upgraded `vite` from ^7.3.1 to ^8.0.0 for improved build performance and new features
- Upgraded `vitest` from ^4.0.18 to ^4.1.0
- Upgraded `@vitest/coverage-istanbul` from ^4.0.18 to ^4.1.0

## [7.0.5] - 2026-03-10

### ⬆️ Dependencies

- Updated `@furystack/core` dependency to the new major version

## [7.0.4] - 2026-03-07

### ⬆️ Dependencies

- Updated `@types/node` from `^25.3.1` to `^25.3.5`

## [7.0.3] - 2026-03-06

### ⬆️ Dependencies

- Updated internal FuryStack dependencies

## [7.0.2] - 2026-03-03

### ⬆️ Dependencies

- Updated `@furystack/utils` with EventHub listener error handling

## [7.0.1] - 2026-02-26

### ⬆️ Dependencies

- Updated internal `@furystack/*` dependencies
- Bumped `@types/node` from ^25.3.0 to ^25.3.1

## [7.0.0] - 2026-02-26

### 💥 Breaking Changes

- `PasswordAuthenticator` now operates through the Repository DataSet layer instead of direct `PhysicalStore` access, ensuring authorization hooks and entity-sync events are triggered for credential and reset-token mutations
- Requires DataSets for `PasswordCredential` and `PasswordResetToken` to be registered via `getRepository(injector).createDataSet()` before instantiating `PasswordAuthenticator`

### 🔄 Migration

**Before:**

```typescript
addStore(injector, new InMemoryStore({ model: PasswordCredential, primaryKey: 'userName' }))
usePasswordPolicy(injector)
```

**After:**

```typescript
addStore(injector, new InMemoryStore({ model: PasswordCredential, primaryKey: 'userName' })).addStore(
  new InMemoryStore({ model: PasswordResetToken, primaryKey: 'token' }),
)
getRepository(injector).createDataSet(PasswordCredential, 'userName')
getRepository(injector).createDataSet(PasswordResetToken, 'token')
usePasswordPolicy(injector)
```

### 📦 Dependencies

- Added `@furystack/repository` for repository layer enforcement

## [6.0.38] - 2026-02-22

### ⬆️ Dependencies

- Updated `@furystack/core` dependency

## [6.0.37] - 2026-02-19

### ⬆️ Dependencies

- Updated `@furystack/core`

## [6.0.36] - 2026-02-11

### ⬆️ Dependencies

- Bump `vitest` from `^4.0.17` to `^4.0.18`
- Bump `@types/node` from `^25.0.10` to `^25.2.3`
- Updated internal dependencies

## [6.0.35] - 2026-02-09

### ⬆️ Dependencies

- Updated `@furystack/core` dependency
- Updated `@furystack/*` dependencies

## [6.0.34] - 2026-01-26

### 🔧 Chores

- Standardized author format, improved keywords, removed obsolete `gitHead`, added `engines` (Node 22+) and `sideEffects: false`

## [6.0.33] - 2026-01-26

### ⬆️ Dependencies

- Updated `@furystack/inject` with fix for singleton injector reference being overwritten by child injectors

## [6.0.32] - 2026-01-22

### ⬆️ Dependencies

- Dependency updates

### 📚 Documentation

- Improved README with clearer examples and better structure

### 🔧 Chores

- Migrated to centralized changelog management system
