# Changelog

## [8.0.5] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

## [8.0.4] - 2026-11-14

### Dependencies

- Patch release to include updated FuryStack dependency versions

### ⬆️ Dependencies

- Updated dependencies

## [8.0.3] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

## [8.0.2] - 2026-08-26

### ⬆️ Dependencies

- Raised dev `typescript` to `^7.0.2` and `vitest` to `^4.1.10`. No functional changes — dev-tooling and Prettier formatting updates only.
- Updated dependencies

## [8.0.1] - 2026-06-05

### 👷 CI

- Raised the minimum supported Node.js to `>=24.0.0` (Node 24 LTS) in `engines`, dropping Node 22.

### ⬆️ Dependencies

- Bumped dev `vitest` to `^4.1.8`. No source changes — dev-tooling bump only.

## [8.0.0] - 2026-05-21

### 📚 Documentation

- Rewrote JSDoc on `Cache`, `CacheSettings`, and `CacheResult` to follow the new value-test guidance: dropped restate-the-type narration, tightened wording on `getKey` / `setExplicitValue` / `getObservable` semantics, and added an `@example` for `Cache` showing the `using(...)` + `subscribe(...)` flow.
- Documented the tag-based invalidation API in `packages/cache/README.md` (replaces the prior `removeRange` example).

### ⬆️ Dependencies

- Bump dev `vitest` to `^4.1.5`.
- Bumped `vitest` to `^4.1.7`. No source changes — dev-tooling bump only.

### 💥 Breaking Changes

### Removed `Cache.obsoleteRange` and `Cache.removeRange`

The predicate-based range APIs `Cache.obsoleteRange((value, args) => boolean)` and `Cache.removeRange((value, args) => boolean)` have been removed. Their predicate signature was inherently non-serializable, which made it impossible to replicate the same invalidation across processes (e.g. over a cross-node event bus).

**Migration:** switch to the new tag-based invalidation API. Configure `getTags` on the cache and call `obsoleteByTag(tag)` / `removeByTag(tag)` with a plain string. See the new feature entry below.

```ts
// ❌ Before
cache.removeRange((value) => value.username === username)

// ✅ After
const cache = new Cache<User, [string], `user:${string}`>({
  load: (sessionId) => resolveSession(sessionId),
  getKey: (sessionId) => `cookie:${sessionId}`,
  getTags: (user) => [`user:${user.username}`],
})
cache.removeByTag(`user:${username}`)
```

**Impact:** any caller of `obsoleteRange` / `removeRange` will fail to compile. Tags must be designed up-front (in `getTags`) for every invalidation pattern previously expressed as a predicate.

### ✨ Features

### Tag-based invalidation (`getTags`, `obsoleteByTag`, `removeByTag`)

`Cache` now supports tag-based invalidation. The new `getTags?: (value, ...args) => readonly TTag[]` setting attaches a set of plain string tags to each entry whenever it transitions to a `'loaded'` state (via successful `load` / `reload` or `setExplicitValue` with a loaded value). The new `obsoleteByTag(tag)` and `removeByTag(tag)` methods then act on every entry currently bound to that tag, returning the affected entry count.

Tags are deliberately serializable so the same invalidation can be replicated by other processes — designed for replay over a cross-node event bus. `getTags` receives both the loaded value and the originating args, so tags can incorporate state that lives only on the value side (e.g. extracting a `username` from a session-keyed identity cache). The third generic parameter `TTag extends string = string` lets callers narrow tags to a string-literal union for compile-time safety.

**Example:**

```typescript
type UserCacheTag = `tenant:${string}` | `user:${string}`

const cache = new Cache<User, [string], UserCacheTag>({
  load: (sessionId) => resolveSession(sessionId),
  getKey: (sessionId) => `cookie:${sessionId}`,
  getTags: (user) => [`tenant:${user.tenant}`, `user:${user.username}`],
})

await cache.get('session-abc')

cache.obsoleteByTag('user:alice') // marks loaded entries stale
cache.removeByTag('tenant:acme') // drops every entry for a tenant
cache.obsoleteByTag('typo:foo') // ❌ TypeScript error
```

Tags are deduplicated, persist across `loading` / `failed` / `obsolete` transitions until the next successful load recomputes them, and are cleared automatically on LRU eviction, `remove`, and `flushAll`. `removeByTag` also clears the per-key stale / cache TTL timers owned by the `Cache` wrapper.

### `getKey` option for `Cache`

Added a `getKey?: (...args: TArgs) => string` option to `CacheSettings`. When supplied it overrides the default `JSON.stringify(args)` cache-index resolver, so callers can use cache args that include large or non-stringifiable values (e.g. `IncomingMessage`, DOM nodes) and still index entries by a small derived key.

**Example:**

```typescript
const cache = new Cache<User, [string, IncomingMessage]>({
  load: (_sessionId, request) => walkProviders(request),
  getKey: (sessionId) => sessionId, // request is excluded from the key
  cacheTimeMs: 30_000,
})

const user = await cache.get('session-abc', request)
```

**Note:** the predicates passed to `Cache.obsoleteRange` and `Cache.removeRange` receive the args reference from the most recent `get` / `reload` / `setExplicitValue` call for that entry. Do not mutate args after caching; clone before passing if a snapshot is needed.

### 🧪 Tests

- Added coverage for tag indexing, deduplication, eviction, and `setExplicitValue` interactions with the new tag pipeline in `cache.spec.ts`.

### 🐛 Bug Fixes

### `setExplicitValue` now arms TTL timers for loaded values

`setExplicitValue` previously stored the value but never set up the configured `staleTimeMs` / `cacheTimeMs` timers, so explicitly-primed entries lived forever regardless of the cache configuration. It now calls the same `setupTimers` path that a normal `load()` does whenever the supplied value's status is `'loaded'`. Non-loaded values (`loading`, `failed`, `obsolete`) still leave timers untouched, matching prior behavior.

### `obsoleteRange` / `removeRange` now work with custom `getKey`

The range APIs previously rebuilt the predicate's `args` argument by calling `JSON.parse(key)`, which threw or returned garbage whenever a custom `getKey` produced non-JSON keys. The state manager now stores the args alongside each entry (refreshed on every `get` / `reload` / `setExplicitValue`) so range predicates receive the live args reference regardless of how the cache key is computed.

## [7.0.0] - 2026-04-25

### 💥 Breaking Changes

- Version bumped to align with the monorepo-wide functional DI migration. No DI surface in this package; the `Cache` primitive and its exports are unchanged. See the [v7 migration guide](../../docs/migrations/v7-functional-di.md) for the full picture on other packages.

## [6.1.5] - 2026-04-17

### ⬆️ Dependencies

- Raised `typescript` to ^6.0.3 and `vitest` to ^4.1.4 so package builds and tests track the workspace compiler and test runner.

## [6.1.4] - 2026-03-27

### ✨ Features

- Exported `CacheSettings` interface, allowing consumers to reference cache configuration types directly

### 🐛 Bug Fixes

- Fixed `reload()` not resetting stale and cache time timers — reloaded entries would never become obsolete or get evicted on schedule

### ♻️ Refactoring

- Extracted timer setup into a dedicated `setupTimers()` method reused by both initial load and reload paths

### 🧪 Tests

- Added tests verifying that stale time and cache time timers are correctly restarted after calling `reload()`

### ⬆️ Dependencies

- Updated `vitest` to ^4.1.2

## [6.1.3] - 2026-03-25

### 📦 Build

- Removed deprecated `baseUrl` from tsconfig.json for TypeScript 6 compatibility

### ⬆️ Dependencies

- Upgraded `typescript` from ^5.9.3 to ^6.0.2
- Upgraded `vitest` from ^4.1.0 to ^4.1.1

## [6.1.2] - 2026-03-19

### ⬆️ Dependencies

- Upgraded `vite` from ^7.3.1 to ^8.0.0 for improved build performance and new features
- Upgraded `vitest` from ^4.0.18 to ^4.1.0
- Upgraded `@vitest/coverage-istanbul` from ^4.0.18 to ^4.1.0

## [6.1.1] - 2026-03-06

### 📦 Build

- Updated TypeScript project references

## [6.1.0] - 2026-03-03

### ✨ Features

### `onLoadError` event for background cache loads

`Cache` now extends `EventHub` and emits an `onLoadError` event when a background load fails. Previously, errors from background cache population were silently swallowed.

```typescript
const cache = new Cache<string, [string]>({
  load: async (key) => fetchData(key),
  capacity: 100,
})

cache.addListener('onLoadError', ({ args, error }) => {
  console.error(`Cache load failed for key ${args[0]}:`, error)
})
```

### 🧪 Tests

- Added test verifying `onLoadError` is emitted on background load failure

## [6.0.0] - 2026-02-11

### 🐛 Bug Fixes

- Fixed `obsoleteRange()` throwing `CannotObsoleteUnloadedError` when the cache contains entries in non-loaded states (loading or failed). Non-loaded entries are now skipped instead of attempting to mark them as obsolete.
- Fixed `removeRange()` throwing when evaluating entries in non-loaded states. Non-loaded entries are now skipped instead of accessing `.value` on them.

### ♻️ Refactoring

- Replaced `CacheLockManager` (backed by `semaphore-async-await`) with a `pendingLoads` Map that deduplicates concurrent `get()` and `reload()` calls by reusing in-flight promises

### 🧪 Tests

- Added tests verifying `obsoleteRange()` skips entries in `loading` and `failed` states without throwing
- Added tests verifying `removeRange()` skips entries in `loading` and `failed` states without throwing
- Wrapped all disposable resources in `using()` / `usingAsync()` to ensure cleanup runs even when assertions fail

### ⬆️ Dependencies

- Bump `vitest` from `^4.0.17` to `^4.0.18`
- Removed `semaphore-async-await` dependency

### 💥 Breaking Changes

- Removed the exported `CacheLockManager` class — if you imported it directly, remove the import (no replacement needed, locking is now handled internally)
- Removed the `UninitializedCacheResult` type from the `CacheResult` union — replace `status === 'uninitialized'` checks with `status === 'loading'`
- Cache entries now start in `loading` state instead of `uninitialized`

## [5.0.29] - 2026-02-09

### 🧪 Tests

- Replaced `sleepAsync` with Vitest fake timers (`vi.useFakeTimers` / `vi.advanceTimersByTimeAsync`) in async cache tests to make them deterministic and faster

### ⬆️ Dependencies

- Updated `@furystack/*` dependencies

## [5.0.28] - 2026-01-26

### 🔧 Chores

- Standardized author format, improved keywords, removed obsolete `gitHead`, added `engines` (Node 22+) and `sideEffects: false`

## [5.0.27] - 2026-01-26

### ⬆️ Dependencies

- Updated `@furystack/inject` with fix for singleton injector reference being overwritten by child injectors

## [5.0.26] - 2026-01-22

### ⬆️ Dependencies

- Dependency updates

### 📚 Documentation

- Improved README with clearer examples and better structure

### 🔧 Chores

- Migrated to centralized changelog management system
