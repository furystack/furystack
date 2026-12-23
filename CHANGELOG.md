# Changelog

## [9.0.7] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

### 📚 Documentation

- Expanded `AGENTS.md` with repository structure, build/test commands, infrastructure prerequisites, and release workflow guidance.
- Clarified that repo-level files require a version bump for the private root `furystack` workspace.

### 🐛 Bug Fixes

- Fixed the `review-changes` skill to resolve reviewer prompts from the repository root and to support OpenCode's `general` subagents.
- Updated the `reviewer-prettier` agent to use the existing `yarn format:check` and `yarn format` scripts.

### 🔧 Chores

- Moved on-demand agent skills from `.cursor/skills/` to `.agents/skills/` for OpenCode discovery.

## [9.0.6] - 2026-11-14

### 📚 Documentation

- Updated repository docs and the root package catalog to match the current workspace layout and packages, and removed stale pipeline TODO comments.

### Documentation

- Improved root onboarding with links to the public FuryStack getting-started guides, prerequisites, and recommended package starting points
- Added `CONTRIBUTING.md` and `CONTEXT-MAP.md` and aligned repository orientation docs for new users and contributors
- Added an in-repo [full-stack monorepo guide](docs/getting-started/fullstack-monorepo.md) covering common + ackend + rontend layout, auth/store/dataset bootstrap, first-run seeding, request validation, and frontend↔backend dev/prod wiring
- Updated README.md and CONTEXT-MAP.md to point to the versioned in-repo onboarding guide alongside public getting-started links

### ⬆️ Dependencies

- Patch release to include updated `@furystack/security` and `@furystack/rest-service` dependencies.
- Updated dependencies

### 🐛 Bug Fixes

- Patch release for rest-service session cookie attribute fix.
- Patch release for request body size limit enforcement in `@furystack/rest-service`
- Patch release to include updated `@furystack/rest-service` dependency
- Patch release to include updated `@furystack/rest-service` dependency.

## [9.0.5] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

### ✨ Features

- Added new package for Shades Monaco integration: `@furystack/shades-monaco`
- Extended the Showcase app with Monaco and CodeMirror examples

## [9.0.4] - 2026-08-26

### ⬆️ Dependencies

- Updated `ws` to `^8.21.1`
- Updated `typescript-eslint` to `^8.64.0`
- Updated `vite` to `^8.1.5`
- Updated `eslint-plugin-jsdoc` to `^63.2.0`
- Updated `lint-staged` to `^17.1.0`
- Updated `@typescript-eslint/utils` to `^8.64.0`
- Updated `@typescript-eslint/rule-tester` to `^8.64.0`
- Updated `@aws-sdk/client-s3` to `^3.1090.0`
- Updated `@aws-sdk/s3-request-presigner` to `^3.1090.0`
- Updated `monaco-editor` to `^0.56.0`
- Updated dependencies
- Updated root dev tooling: added `@typescript/native` (`npm:typescript@^7.0.2`) for TypeScript 7 preview, pinned the build `typescript` package to `npm:@typescript/typescript6@^6.0.2`, and bumped `eslint` `^10.7.0`, `typescript-eslint` `^8.63.0`, `eslint-plugin-jsdoc` `^63.0.13`, `vitest` `^4.1.10`, `@vitest/coverage-istanbul` `^4.1.10`, `vite` `^8.1.4`, `prettier` `^3.9.5`, and `lint-staged` `^17.0.8`.

### 🔧 Chores

- Upgraded the Yarn release to `4.17.1` (`packageManager` field, `.yarnrc.yml`, and `.yarn/releases/`).

## [9.0.3] - 2026-06-05

### 👷 CI

- Updated the CI test matrices (GitHub `build-test`, `showcase-ui-tests` and Azure Pipelines) to run on Node `24.x` and `26.x`, dropping `22.x` and `25.x`. Single-run pipelines (release, version check, changelog check) stay on Node `24.x`.
- Raised the minimum supported Node.js to `>=24.0.0` (Node 24 LTS) in `engines`, dropping Node 22.

### ⬆️ Dependencies

- Updated root dev tooling: `eslint` `^10.4.1`, `typescript-eslint` `^8.60.1`, `eslint-plugin-jsdoc` `^63.0.1`, `lint-staged` `^17.0.7`, `vite` `^8.0.16`, `vitest` `^4.1.8`, and `@vitest/coverage-istanbul` `^4.1.8`.

### 🔧 Chores

- Upgraded the Yarn release to `4.16.0` (`packageManager` field and `.yarnrc.yml`).

### ✨ Features

### Distributed task management subsystem

This release introduces the distributed task management stack across several new packages:

- `@furystack/task-runner` — transport-agnostic primitive for submitting, running, and observing distributed tasks, with a replay-based continuation engine, DAG composition (`spawnChild` / `awaitChildren`), an in-process queue adapter, a REST + WebSocket surface, a blob retention sweeper, and testing helpers.
- `@furystack/redis-task-runner` — Redis Streams queue adapter for persistent, multi-node, broker-side-reclaimable task execution.
- `@furystack/task-runner-client` — browser-side SDK for submitting, querying, cancelling, and live-subscribing to tasks.
- `@furystack/blob-store` + `@furystack/filesystem-blob-store` + `@furystack/s3-blob-store` — transport-agnostic blob storage with filesystem and S3-compatible adapters.
- `@furystack/task-runner-examples` — a worked video-encoder example (private).

`@furystack/redis-store`, `@furystack/cross-node-bus`, `@furystack/redis-cross-node-bus`, and `@furystack/eslint-plugin` gained supporting changes — see their individual changelogs.

### 📚 Documentation

- Expanded `docs/internal/distributed-task-management.md` with the full design (architecture, capability matrices, milestone implementation notes).

### 📦 Build

- `docker-compose.yml` now exposes a MinIO (S3-compatible) endpoint and Redis for the new packages' integration suites.
- Added the new packages to the build (`packages/tsconfig.json`) and test (`vitest.config.mts`) project configuration.

## [9.0.2] - 2026-05-21

### 🔧 Chores

### Cursor rules + skills consolidation

Migrated the legacy `.md` rules in `.cursor/rules/` to FuryStack's targeted `.mdc` format and trimmed each one to its auto-applied surface. The previous monoliths were split into focused rules:

- `CODE_STYLE.mdc`, `TYPESCRIPT_GUIDELINES.mdc`, `COMPLEXITY.mdc` — auto-applied to all `.ts` / `.tsx`
- `LIBRARY_DEVELOPMENT.mdc` — auto-applied in `packages/`
- `SHADES_RENDER.mdc` — auto-applied to `packages/**/*.tsx`
- `TESTING_GUIDELINES.mdc` — auto-applied to `*.spec.ts` / `*.spec.tsx`
- `CACHE_HANDLING.mdc` — auto-applied to `.tsx`

Removed the now-redundant `.cursor/rules/README.md`, `LIBRARY_DEVELOPMENT.md`, `TESTING_GUIDELINES.md`, `VERSIONING_AND_CHANGELOG.md`, and `CACHE_HANDLING.md`. `rules-index.mdc` is the new entry point.

Added on-demand skills under `.cursor/skills/`:

- `create-shade-component` — scaffolds a Shade component from scratch
- `implement-store-adapter` — guides adding a new physical-store backend
- `write-tests` — authors Vitest unit / Vitest integration / Playwright E2E tests
- `fill-changelog`, `review-changes` — refreshed against the new rule layout

Added the `reviewer-complexity` agent and refreshed `reviewer-changelog` and `reviewer-versioning` so `/review-changes` flags overgrown components, services, and REST actions per `COMPLEXITY.mdc` heuristics.

### ESLint JSDoc enforcement

Enabled `jsdoc/check-alignment`, `jsdoc/check-tag-names`, and `jsdoc/empty-tags` in the workspace ESLint config, set the `jsdoc` plugin to `mode: 'typescript'`, and aliased `@template` to `@typeParam`. `jsdoc/no-undefined-types` and `jsdoc/require-jsdoc` were intentionally left disabled — TypeScript's own `{@link}` validation covers cross-module references, and `publicOnly` overshoots the actual JSDoc surface required by `CODE_STYLE.mdc`.

### ⬆️ Dependencies

Routine maintenance bump of repo-wide tooling. No source code changes — every package picks up newer dev dependencies and the upgraded Yarn release.

- Bumped Yarn from `4.14.1` to `4.15.0` (`packageManager` field and `.yarn/releases/yarn-4.15.0.cjs`).
- Bumped `vitest` and `@vitest/coverage-istanbul` from `^4.1.5` to `^4.1.7`.
- Bumped `vite` from `^8.0.10` to `^8.0.14`.
- Bumped `eslint` from `^10.2.1` to `^10.4.0`.
- Bumped `eslint-plugin-jsdoc` from `^62.9.0` to `^63.0.0` (major; dev-only).
- Bumped `eslint-plugin-playwright` from `^2.10.2` to `^2.10.4`.
- Bumped `typescript-eslint` from `^8.59.0` to `^8.59.4`.
- Bumped `lint-staged` from `^16.4.0` to `^17.0.5` (major; dev-only).
- Bumped `jsdom` from `^29.1.0` to `^29.1.1` and `@types/jsdom` from `^28.0.1` to `^28.0.3`.

- `@vitest/coverage-istanbul` `^4.1.5`
- `ajv` `^8.20.0`
- `eslint` `^10.2.1`
- `eslint-plugin-playwright` `^2.10.2`
- `jsdom` `^29.1.0`
- `typescript-eslint` `^8.59.0`
- `vite` `^8.0.10`
- `vitest` `^4.1.5`
- Released alongside the new major of `@furystack/cache`. See the `@furystack/cache` changelog for the breaking change (removal of `obsoleteRange` / `removeRange`) and the new tag-based invalidation API (`getTags`, `obsoleteByTag`, `removeByTag`).

### 📦 Build

- Wired the new `@furystack/cross-node-bus` and `@furystack/redis-cross-node-bus` packages into `packages/tsconfig.json` reference graph and the `vitest.config.mts` unit / integration project lists.

### 📚 Documentation

- Added `docs/internal/cross-node-bus-spike.md` (PRD v1) — the design document for the new cross-node pub/sub primitive, its in-process and Redis Streams adapters, and the `IdentityEventBus` / `EntityChangeBus` facades layered on top.
- Added `docs/internal/distributed-task-management.md` — companion design note covering the future task-management subsystem that will sit on the same bus.

### ✨ Features

### Short-TTL user-resolution cache

Added a singleton `UserResolutionCache` token in `@furystack/rest-service` and a corresponding `getCacheKey` hook on `AuthenticationProvider`. `HttpUserContext.getCurrentUser` now caches successful identity resolutions for `userCacheTtlMs` (default 30 s), bounding cross-instance staleness for out-of-band session/role changes and cutting auth-store load on chatty clients.

`@furystack/cache` gained a `getKey` option so callers can index entries by a derived key when their cache args include large or non-stringifiable values; `setExplicitValue` also now respects the configured TTL timers when priming a `loaded` value.

See the `@furystack/cache` and `@furystack/rest-service` changelogs for the full details and migration notes.

### 🐛 Bug Fixes

- Fixed `Cache.setExplicitValue` not arming `staleTimeMs` / `cacheTimeMs` timers when the supplied value's status was `'loaded'`. Explicitly-primed entries now expire on the same schedule as entries populated via `load()`.

## [9.0.1] - 2026-04-26

### 🐛 Bug Fixes

- Fixed entity-sync collection re-evaluations failing with `subscription-error` after the bump to `@furystack/websocket-api@14`: `SubscriptionManager` no longer retains the disposable per-message injector. See `@furystack/entity-sync-service` changelog for details.

### 🧪 Tests

- Added regression coverage in `@furystack/entity-sync-service` for the per-message scope disposal scenario, including a test with a DataSet `authorizeGet` hook that mirrors the production failure mode.

## [9.0.0] - 2026-04-25

### 💥 Breaking Changes

Monorepo-wide **functional DI migration**. Decorators (`@Injectable`, `@Injected`) are gone; services are now declared with `defineService` / `defineStore` / `defineDataSet` and resolved through token-based `Injector` methods. Every package below is affected.

**Start here:** the [v7 migration guide](../../docs/migrations/v7-functional-di.md) documents rationale, global API deltas, per-package deltas, migration recipes, and common pitfalls. Each per-package `CHANGELOG.md` entry links the same guide and adds its package-specific API deltas on top.

### Packages bumped to the next major

- `@furystack/auth-google`
- `@furystack/auth-jwt`
- `@furystack/cache`
- `@furystack/core`
- `@furystack/entity-sync`
- `@furystack/entity-sync-client`
- `@furystack/entity-sync-service`
- `@furystack/eslint-plugin`
- `@furystack/filesystem-store`
- `@furystack/i18n`
- `@furystack/inject`
- `@furystack/logging`
- `@furystack/mongodb-store`
- `@furystack/redis-store`
- `@furystack/repository`
- `@furystack/rest`
- `@furystack/rest-client-fetch`
- `@furystack/rest-service`
- `@furystack/security`
- `@furystack/sequelize-store`
- `@furystack/shades`
- `@furystack/shades-common-components`
- `@furystack/shades-i18n`
- `@furystack/shades-lottie`
- `@furystack/shades-mfe`
- `@furystack/shades-nipple`
- `@furystack/shades-showcase-app`
- `@furystack/utils`
- `@furystack/websocket-api`

### Minimum Node version

Node.js ≥ 22 is required. Older Node fails with `ERR_REQUIRE_ESM` when the new jsdom test environment (used by the `Shades` vitest project) boots.

## [8.1.11] - 2026-04-22

### 🔧 Chores

- Workspace repository patch release to ship the nested-router API extensions (`query` / `hash` schemas, `defineNestedRoutes`, `createNestedHooks`), the `href` → `path` rename across `@furystack/shades`, `@furystack/shades-common-components` and the showcase app, and a workspace-wide cleanup of long-deprecated APIs: the legacy flat `Router` / `RouteLink` / `LinkToRoute` in `@furystack/shades`; the legacy `Grid`, `Autocomplete` and `CollectionService` row-callback options in `@furystack/shades-common-components`; the `SwaggerDocument` type and `/swagger.json` endpoint in `@furystack/rest`; the static `LoginAction`, Swagger-named aliases (`generateSwaggerJsonFromApiSchema`, `CreateGetSwaggerJsonAction`, `CreateDeprecatedSwaggerRedirect`, `WithSchemaAndSwaggerAction`) and the auto-registered `/swagger.json` endpoint in `@furystack/rest-service`; and the static `JwtLoginAction` plus the legacy `onAccessTokenChanged` / `onRefreshTokenChanged` / `onRefreshFailed` callback options in `@furystack/auth-jwt`. See individual package changelogs for migration notes.

## [8.1.10] - 2026-04-17

### 📦 Build

- Pinned the repository to **Yarn 4.14.1** by checking in `.yarn/releases/yarn-4.14.1.cjs`, updating `.yarnrc.yml` `yarnPath`, and setting the root `packageManager` field so every install uses the same Yarn release.

### ⬆️ Dependencies

- Refreshed root `devDependencies` and `yarn.lock`: `@vitest/coverage-istanbul` ^4.1.4, `eslint` ^10.2.0, `eslint-plugin-jsdoc` ^62.9.0, `jsdom` ^29.0.2, `prettier` ^3.8.3, `typescript` ^6.0.3, `typescript-eslint` ^8.58.2, `vite` ^8.0.8, and `vitest` ^4.1.4.

### 🔧 Chores

- Workspace release accompanying the `@furystack/shades-common-components` `CollectionService` `idField` auto-reconciliation feature; no changes in the root package itself.

## [8.1.9] - 2026-03-30

### ⬆️ Dependencies

- Bumped `@furystack/shades-common-components` to pick up new component sizing, `RouteBreadcrumb`, and horizontal Timeline features

## [8.1.8] - 2026-03-27

### ⬆️ Dependencies

- Updated `@furystack/shades` dependency

## [8.1.7] - 2026-03-27

### ✨ Features

- Updated the Nipple integration surface across the workspace to use a normalized single-event callback payload with joystick data available under `event.data`.

### 📚 Documentation

- Refreshed joystick integration documentation examples to reflect the current callback signature and payload access pattern.

### 🧪 Tests

- Updated Nipple component callback mocks to use explicit event handler typing, keeping tests aligned with the exported API.

### ⬆️ Dependencies

- Upgraded `nipplejs` to `^1.0.1` in the Nipple integration package and refreshed lockfile entries.
- Updated `@furystack/cache` with cache timer fixes
- Updated `@furystack/shades` dependency

## [8.1.6] - 2026-03-25

### 📦 Build

- Adapted root tsconfig.json for TypeScript 6 compatibility: removed deprecated `alwaysStrict`, consolidated `DOM.Iterable` into `DOM`, and added explicit `types: ["node"]`

### ⬆️ Dependencies

- Upgraded `typescript` from ^5.9.3 to ^6.0.2
- Upgraded `vitest` from ^4.1.0 to ^4.1.1
- Upgraded `@vitest/coverage-istanbul` from ^4.1.0 to ^4.1.1
- Upgraded `vite` from ^8.0.0 to ^8.0.2
- Upgraded `eslint` from ^10.0.3 to ^10.1.0
- Upgraded `typescript-eslint` from ^8.57.1 to ^8.57.2
- Upgraded `jsdom` from ^29.0.0 to ^29.0.1
- Upgraded `@types/jsdom` from ^28.0.0 to ^28.0.1
- Upgraded `eslint-plugin-playwright` from ^2.10.0 to ^2.10.1

## [8.1.5] - 2026-03-19

### ✨ Features

- Integrated `@furystack/eslint-plugin` into the monorepo ESLint configuration with `recommendedStrict` for all packages and `shadesStrict` for Shades-related packages.

### 🐛 Bug Fixes

- Switched root ESLint config from `tseslint.config()` to `defineConfig()` from `eslint/config` for proper type inference with the updated `@furystack/eslint-plugin` types.

### ⬆️ Dependencies

- Upgraded `vite` from ^7.3.1 to ^8.0.0 for improved build performance and new features
- Upgraded `vitest` from ^4.0.18 to ^4.1.0
- Upgraded `@vitest/coverage-istanbul` from ^4.0.18 to ^4.1.0
- Bumped various workspace packages and upgraded the core dependency.

## [8.1.4] - 2026-03-11

### 🐛 Bug Fixes

- Switched root ESLint config from `tseslint.config()` to `defineConfig()` from `eslint/config` for proper type inference with the updated `@furystack/eslint-plugin` types

## [8.1.3] - 2026-03-10

### ⬆️ Dependencies

- Bumped `@furystack/shades` and `@furystack/shades-common-components` dependencies
- Updated `@furystack/core` dependency to the new major version

## [8.1.2] - 2026-03-07

### ⬆️ Dependencies

- Updated `eslint` from `^10.0.2` to `^10.0.3`
- Updated `eslint-plugin-playwright` from `^2.7.1` to `^2.9.0`
- Updated `lint-staged` from `^16.2.7` to `^16.3.2`
- Updated `ts-json-schema-generator` from `^2.5.0` to `^2.9.0`

### 📚 Documentation

- Updated Cursor rules and coding guidelines to use `customElementName` instead of `shadowDomName` in examples

## [8.1.1] - 2026-03-06

### 🔧 Chores

- Version bump for nested layout feature

## [8.1.0] - 2026-03-06

### ✨ Features

- Integrated `@furystack/eslint-plugin` into the monorepo ESLint configuration with `recommendedStrict` for all packages and `shadesStrict` for Shades-related packages

### 📚 Documentation

- Added guidance on avoiding module-level JSX constants to the Shades component development rules

### 📦 Build

- Added `eslint-plugin` to the TypeScript composite project references
- Added `eslint-plugin` test files to the Vitest configuration

## [8.0.15] - 2026-03-04

### ⬆️ Dependencies

- Updated `@furystack/shades` with nested router metadata support

## [8.0.14] - 2026-02-28

### 🔧 Chores

- Version bump for `@furystack/shades-common-components` dependency update

## [8.0.13] - 2026-02-28

### 📚 Documentation

- Updated the `CACHE_HANDLING` cursor rule with `contentProps` usage examples for `CacheView`

## [8.0.12] - 2026-02-27

### ⬆️ Dependencies

- Updated `@furystack/rest-service` dependency

## [8.0.11] - 2026-02-26

### ⬆️ Dependencies

- Updated lockfile for new `google-auth-library` dependency in `@furystack/auth-google`
- Updated internal `@furystack/*` dependencies
- Bumped `@types/jsdom` from ^27.0.0 to ^28.0.0
- Bumped `eslint` from ^10.0.0 to ^10.0.2
- Bumped `eslint-plugin-jsdoc` from ^62.6.0 to ^62.7.1
- Bumped `eslint-plugin-playwright` from ^2.7.0 to ^2.7.1
- Bumped `typescript-eslint` from ^8.56.0 to ^8.56.1

### ✨ Features

- Added `LoginResponseStrategy` abstraction to decouple authentication from session/token creation across `@furystack/rest-service`, `@furystack/auth-jwt`, and `@furystack/auth-google`

## [8.0.10] - 2026-02-26

### ✨ Features

- Monaco editor in the showcase app now uses theme-derived colors instead of generic built-in themes

### 🔧 Chores

- Version bumps for `@furystack/shades-common-components` and `@furystack/shades-showcase-app`

## [8.0.9] - 2026-02-23

### ⬆️ Dependencies

- Updated `@furystack/shades-common-components` to pick up MarkdownEditor form integration features

## [8.0.8] - 2026-02-22

### 🧪 Tests

- Updated grid e2e test and snapshot to reflect the new `GameItem` data model and filter UI

### ✨ Features

- Added total entity count support to the entity-sync system — collection subscriptions now report entries and count as a unified, always-consistent state for building paginated UIs

## [8.0.7] - 2026-02-22

### ⬆️ Dependencies

- Updated `@furystack/shades`, `@furystack/shades-common-components`, and `@furystack/entity-sync-client`

## [8.0.6] - 2026-02-20

### ⬆️ Dependencies

- Updated `@furystack/repository` and `@furystack/rest-service` dependencies

## [8.0.5] - 2026-02-19

### ✨ Features

- Added Markdown components to `@furystack/shades-common-components` — see the package changelog for details

## [8.0.4] - 2026-02-19

### ⬆️ Dependencies

- Updated workspace dependencies

### ✨ Features

- Extended the icon system with metadata (`name`, `description`, `keywords`, `category`) and 41 new icons, growing the set from 69 to 110
- Replaced emoji strings with proper `Icon` components in the showcase app's navigation, sidebar, breadcrumbs, theme switcher, and page headers
- Added search and category-based filtering to the icons showcase page

## [8.0.3] - 2026-02-12

### ✨ Features

- Added `@furystack/entity-sync`, `@furystack/entity-sync-client`, and `@furystack/entity-sync-service` packages for real-time entity synchronization over WebSocket

### 📦 Build

- Added entity-sync packages to TypeScript project references (`packages/tsconfig.json`)
- Added entity-sync test globs to vitest configuration (`vitest.config.mts`)

## [8.0.2] - 2026-02-11

### 📚 Documentation

- Added Cursor rules for cache state handling in UI (`CACHE_HANDLING.md`)

## [8.0.1] - 2026-02-11

### 🐛 Bug Fixes

- Fixed `obsoleteRange()` and `removeRange()` in `@furystack/cache` throwing when the cache contains entries in non-loaded states
- Fixed `Router` and `NestedRouter` in `@furystack/shades` not abandoning stale navigations during rapid route changes
- Fixed `@furystack/sequelize-store` returning the wrong model instance after initialization

### ♻️ Refactoring

- Replaced `semaphore-async-await` with native promise deduplication across `@furystack/cache`, `@furystack/filesystem-store`, `@furystack/mongodb-store`, `@furystack/rest-service`, `@furystack/sequelize-store`, and `@furystack/shades`

### ⬆️ Dependencies

- Bump `eslint` from `^9.39.2` to `^10.0.0`
- Bump `@eslint/js` from `^9.39.2` to `^10.0.1`
- Bump `jsdom` from `^27.4.0` to `^28.0.0`
- Bump `typescript-eslint` from `^8.53.1` to `^8.55.0`
- Bump `eslint-plugin-jsdoc` from `^62.3.0` to `^62.5.4`
- Bump `eslint-plugin-playwright` from `^2.5.0` to `^2.5.1`
- Bump `ts-json-schema-generator` from `^2.4.0` to `^2.5.0`
- Bump `vitest` from `^4.0.17` to `^4.0.18`
- Bump `@vitest/coverage-istanbul` from `^4.0.17` to `^4.0.18`
- Removed `semaphore-async-await` from all packages
- Updated internal dependencies

## [8.0.0] - 2026-02-09

### 🔧 Chores

- Updated workspace dependencies for layout system feature
- Workspace version bump for `@furystack/shades-common-components` minor release (List, Tree, and ContextMenu components)
- Version bump for showcase app refactoring

### ⬆️ Dependencies

- Updated shades-related workspace packages to new major versions
- Updated `@furystack/shades` dependency with microtask-based batched rendering
- Updated `@furystack/shades-common-components` with new Breadcrumb component
- Updated `@furystack/shades-showcase-app` with breadcrumb integration
- Updated `@furystack/shades` and `@furystack/shades-common-components` dependencies

### 📚 Documentation

### Updated Cursor IDE Rules

Enhanced the Cursor IDE coding guidelines for better AI assistance:

- **CODE_STYLE.mdc** - Expanded code style guidelines with detailed examples for naming conventions, import ordering, JSX formatting, and component structure patterns
- **TYPESCRIPT_GUIDELINES.mdc** - Improved TypeScript guidelines with clearer type inference recommendations, stricter `any` prohibition examples, and better utility type documentation

- Consolidated Cursor rules into focused Markdown files for library development and testing guidelines

### 💥 Breaking Changes

### Major Version Bump for Shades Rendering Engine Overhaul

The `@furystack/shades` package has been rewritten with a VNode-based reconciliation engine, removing the `element` render option, `onAttach`/`onDetach` hooks, and introducing `useHostProps` and `useRef`. All dependent shades packages have been updated accordingly.

### 📦 Build

- Updated workspace dependency versions for the shades major version bump

## [7.0.38] - 2026-02-01

### 📚 Documentation

### Cursor AI Configuration for Code Reviews

Added specialized reviewer agents that can be invoked during code reviews to validate different aspects of changes:

- `reviewer-changelog` - Validates changelog entries have high-quality, descriptive content
- `reviewer-dependencies` - Checks dependency updates for security and compatibility concerns
- `reviewer-eslint` - Runs ESLint checks to catch linting violations automatically
- `reviewer-prettier` - Validates code formatting matches project standards
- `reviewer-tests` - Assesses test coverage and validates tests pass
- `reviewer-typescript` - Runs TypeScript type checking for type safety
- `reviewer-versioning` - Validates version bumps follow semantic versioning rules

### Cursor AI Skills for Development Workflow

Added skills to automate common development tasks:

- `fill-changelog` - Automates filling changelog entries based on branch changes
- `review-changes` - Orchestrates code review using the specialized reviewer agents

### Versioning and Changelog Guidelines

Added detailed documentation for the project's versioning and changelog workflow, including:

- Semantic versioning rules and when to use patch/minor/major bumps
- Changelog entry format with section mapping and quality guidelines
- Step-by-step instructions for the version bump and changelog process

- Added getting started guide to `@furystack/yarn-plugin-changelog` with installation, configuration, and CI/CD setup instructions

### ⬆️ Dependencies

- Updated workspace dependencies for Shades CSS styling feature

## [7.0.37] - 2026-01-26

### 🔧 Chores

- Standardized author format, improved keywords, removed obsolete `gitHead`, added `engines` (Node 22+) and `sideEffects: false`

## [7.0.36] - 2026-01-26

### 🔧 Chores

- Fixed repository URLs in package metadata for `@furystack/mongodb-store` and `@furystack/sequelize-store`

## [7.0.35] - 2026-01-26

### ⬆️ Dependencies

- Updated `@furystack/inject` with fix for singleton injector reference being overwritten by child injectors
- Updated `@furystack/rest-service` dependency with injector owner fix

## [7.0.34] - 2026-01-22

### ⬆️ Dependencies

- Dependency updates

### 📚 Documentation

- Revamped main README with improved project overview and package documentation
- Added `RELEASE.md` with documentation for the release process, prerequisites, and troubleshooting

### 📦 Build

- Updated Node.js engine requirement from `>=20.0.0` to `>=22.18.0`

### 👷 CI

- Replaced automatic `npm-release.yml` workflow with manual `release.yml` workflow
- New release workflow uses NPM Trusted Publishing (OIDC) for secure authentication
- Release workflow now runs build, lint, and tests before publishing

### ✨ Features

- Added `@furystack/yarn-plugin-changelog` for automated changelog management

### 🔧 Chores

- Migrated to centralized changelog management system
