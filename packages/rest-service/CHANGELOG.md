# Changelog

## [14.1.5] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

## [14.1.4] - 2026-11-14

### 🐛 Bug Fixes

- Prevent path traversal in static file serving by rejecting resolved paths outside the configured root directory
- Set `SameSite`, optional `Secure`, and `Max-Age` attributes on session cookies and apply the same attributes when clearing them
- `addCorsHeaders` now adds/merges `Vary: Origin` when returning origin-specific CORS headers to avoid incorrect cache reuse
- Set `SameSite`, optional `Secure`, and `Max-Age` attributes on session cookies and apply the same attributes when clearing them.
- Enforce `Secure` when `SameSite=None` to prevent browsers rejecting cross-site session cookies.
- Enforced a configurable maximum request body size (default 1 MiB) when reading POST bodies, returning `413 Payload Too Large` for oversized requests
- Added `maxBodyBytes` option to `useRestService` for per-API configuration
- Switched request body reading to buffered chunks with single decode to avoid unbounded string growth
- Added configurable HTTP server timeouts (`requestTimeout`, `headersTimeout`, `keepAliveTimeout`) to limit slow client connections on the shared listener
- Added `actionTimeoutMs` to request handling to return `504 Request Timeout` for stuck actions and prevent late writes/unhandled errors after timeout
- Exposed the new timeout options through `useRestService`
- Fixed sendFile in static file serving to resolve/reject from the response stream lifecycle and clean up the read stream on disconnect or error, preventing requests from hanging when clients abort downloads.

### ⬆️ Dependencies

- Patch release to include updated `@furystack/security` dependency.
- Updated dependencies

### Documentation

- Clarified `useRestService` usage and authentication setup prerequisites in the README and linked to the public REST and validation guides
- Improved JSDoc for `useHttpAuthentication` to document required store/dataset bindings and setup expectations
- Added guidance for end-to-end app bootstrap and cross-linked the in-repo [full-stack monorepo guide](../../docs/getting-started/fullstack-monorepo.md) (auth prerequisites/order, validation, and integration notes)

### ?? Bug Fixes

- Prevent path traversal in static file serving by rejecting resolved paths outside the configured root directory

### ?? Dependencies

- Updated dependencies

## [14.1.3] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

## [14.1.2] - 2026-08-26

### ⬆️ Dependencies

- Updated `ws` to `^8.21.1`
- Updated dependencies
- Raised dev `typescript` to `^7.0.2`, `@types/node` to `^26.1.1`, and `vitest` to `^4.1.10`. No source changes — dev-tooling bump only.

## [14.1.1] - 2026-06-05

### 👷 CI

- Raised the minimum supported Node.js to `>=24.0.0` (Node 24 LTS) in `engines`, dropping Node 22.

### ⬆️ Dependencies

- Bumped dev `ws` to `^8.21.0` and dev `vitest` to `^4.1.8`. No source changes — dev-tooling bump only.
- Released alongside the distributed task management work to keep `@furystack/*` workspace dependency ranges current. No functional or API changes to this package.

## [14.1.0] - 2026-05-21

### ⬆️ Dependencies

- Bump `ajv` to `^8.20.0`.
- Bump dev `vitest` to `^4.1.5`.
- Adds `@furystack/cross-node-bus` as a runtime dependency. Resolves to the in-process default bus unless an adapter is bound.
- Bumped `@furystack/cache` to its new major version. The removed `obsoleteRange` / `removeRange` APIs are not used by `@furystack/rest-service`, so no source changes were required. See the `@furystack/cache` changelog for the migration if you import the cache directly alongside this package.
- Added `@furystack/cache` as a runtime dependency (`workspace:^`). Used internally by `UserResolutionCache`; not part of `@furystack/rest-service`'s public API surface.
- Bumped `ws` from `^8.20.0` to `^8.20.1` (dev dependency used in tests).
- Bumped `@types/node` to `^25.9.1` and `vitest` to `^4.1.7`. Dev-tooling only.

### 📚 Documentation

- Rewrote JSDoc across the public API — built-in actions (`getCurrentUser`, `isAuthenticated`, `logout`, `passwordLoginAction`, `errorAction`, `notFoundAction`), `authenticate`, `authorize`, `validate`, `HttpAuthenticationSettings`, `HttpUserContext`, the login response strategy, and the request-action implementation — to follow the new value-test guidance: dropped restate-the-type narration, kept intent / trade-offs / constraints around session handling, validation, and error mapping.
- Expanded `UserResolutionCache` JSDoc to cross-link `invalidateByUser` and document the multi-node trade-off.

### ✨ Features

### `IdentityEventBus` — cross-node identity invalidation

A typed wrapper over `@furystack/cross-node-bus` that bridges the per-process `UserResolutionCache` to a shared bus, so logouts, role flips, password resets and account deletions invalidate cached identities on every node — not just the one that originated the change. Collapses the staleness window from `userCacheTtlMs` (default 30 s) to bus latency (single-digit ms with Redis pub/sub).

```typescript
import { IdentityEventBus } from '@furystack/rest-service'

const bus = injector.get(IdentityEventBus)
await bus.publish({ type: 'userRolesChanged', username: 'alice' })
// → invalidates every cached entry that resolved to alice on this node
//   AND every sibling node, synchronously locally and at bus speed remotely.
```

Supported event variants (`IdentityEvent`):

- `userLoggedOut` / `sessionInvalidated` — drop the cache entry for a single session id.
- `userRolesChanged` / `userDeleted` / `passwordChanged` — drop every cached entry that resolved to the named user, regardless of which session originally populated it.

**Self-delivery contract:** `publish()` applies the matching local invalidation and fires local subscribers synchronously **before** awaiting the bus broadcast. Sibling nodes receive the message via a `subscribeRemoteOnly` bridge — own publishes never round-trip through the transport, so duplicate work is impossible.

`HttpUserContext.cookieLogout` now broadcasts `userLoggedOut` on the bus instead of dropping the local cache directly. Apps that have not bound a transport adapter run against the in-process default `CrossNodeBus` and behave exactly as before.

### `UserResolutionCache.invalidateByUser(username)`

Drops every cached entry that resolved to `username`, backed by the cache's reverse tag index — no per-call O(n) scan. Use after role / password / account-state changes that must take effect immediately on the next request, instead of waiting for the TTL window to elapse.

```typescript
const userCache = injector.get(UserResolutionCache)
userCache.invalidateByUser('alice')
```

For multi-node deployments, prefer publishing the corresponding `IdentityEvent` on `IdentityEventBus` — it calls `invalidateByUser` locally and on every sibling.

### `identity-cache-keys` exports

New module exporting the cache-key / cache-tag shapes shared by the cookie-auth provider, `UserResolutionCache`, and `IdentityEventBus`:

- `SessionCacheKey` (type) — `` `cookie:${string}` ``.
- `UserCacheTag` (type) — `` `user:${string}` ``.
- `sessionCacheKey(sessionId)` — builds the cookie-auth cache key.
- `userCacheTag(username)` — builds the user-resolution cache tag.

Centralising these strings means the local-vs-replicated invalidation paths cannot drift.

### Short-TTL user-resolution cache for `HttpUserContext`

`HttpUserContext.getCurrentUser` now consults a singleton `UserResolutionCache` before walking the configured authentication providers. Successful resolutions are cached per-process under a key produced by the matching provider (e.g. session id for cookie auth) and expire after `HttpAuthenticationSettings.userCacheTtlMs` (default **30 000 ms**, capacity **10 000** entries).

This bounds cross-instance staleness for out-of-band identity changes — session invalidation on a sibling node, role mutation in storage, etc. — while sharply cutting the auth-store load on chatty clients (every authenticated request used to walk the provider chain on every call).

**New configuration on `HttpAuthenticationSettings`:**

| Field               | Default | Effect                                                        |
| ------------------- | ------- | ------------------------------------------------------------- |
| `userCacheTtlMs`    | `30000` | TTL for cached `User` entries. `0` disables caching entirely. |
| `userCacheCapacity` | `10000` | LRU capacity ceiling.                                         |

### Cache-key contract on `AuthenticationProvider`

Added an optional `getCacheKey?(request): string | null` method to `AuthenticationProvider`. Providers that opt in produce stable per-identity keys consumed by the user-resolution cache; providers that omit it (or return `null`) cause the request to bypass the cache.

Built-in providers:

- **`createCookieAuthProvider`** — keys requests by `cookie:${sessionId}`. Cache hits skip both the session-store and user-store lookups.
- **`createBasicAuthProvider`** — intentionally does **not** opt in. Caching by username would skip password verification on every cache hit.
- **`createJwtAuthProvider`** (in `@furystack/auth-jwt`) — also intentionally does **not** opt in. See the `@furystack/auth-jwt` changelog for the rationale (token expiry / revocation must be re-checked per request).

### `UserResolutionCache` token

Exported a new singleton DI token. Consumers can call `injector.get(UserResolutionCache).invalidate(cacheKey)` to drop a specific entry (e.g. after an out-of-band role mutation), or `invalidateAll()` to flush every entry.

`HttpUserContext.cookieLogout` automatically invalidates the local cache entry for the logged-out session, so the very next request on the same node re-authenticates immediately. Sibling nodes still rely on TTL expiry.

**Example — invalidate after an admin mutates roles in storage:**

```typescript
import { UserResolutionCache, UserDataSet } from '@furystack/rest-service'

await injector.get(UserDataSet).update(injector, 'alice', { roles: ['admin'] })
injector.get(UserResolutionCache).invalidate(`cookie:${sessionId}`)
```

### ♻️ Refactoring

### `HttpUserContext` no longer maintains a per-request `WeakMap`

The previous `WeakMap<headers, Promise<User>>` cache (per-`HttpUserContext`-instance) has been removed in favor of the shared `UserResolutionCache`. With the request-scoped HUC, the WeakMap was effectively single-shot per request anyway. Anonymous-style requests (no provider yields a key) now bypass the cache entirely instead of being dedup-cached for the lifetime of the HUC instance.

## [14.0.0] - 2026-04-25

### 💥 Breaking Changes

Server managers are gone — every subsystem is now a DI token. See the [v7 migration guide](../../docs/migrations/v7-functional-di.md) for rationale, recipes, and pitfalls.

- Removed the `ServerManager`, `ApiManager`, `StaticServerManager`, and `ProxyManager` classes. They are replaced by:
  - `HttpServerPoolToken` — shared HTTP server pool (singleton).
  - `ServerTelemetryToken` — event hub for `onApiRequestError`, `onProxyFailed`, `onWebSocketActionFailed`, `onWebSocketProxyFailed`. Subscribe via `injector.get(ServerTelemetryToken).subscribe(...)`.
  - `HttpAuthenticationSettings` interface + token.
  - `HttpUserContext` interface + token.
- `useRestService` / `useHttpAuthentication` / `useStaticFiles` / `useProxy` keep their public shapes; internals are fully token-based.
- Endpoint generators (`createGetCollectionEndpoint`, `createGetEntityEndpoint`, `createPostEndpoint`, `createPatchEndpoint`, `createDeleteEndpoint`) now take a `DataSetToken` from `@furystack/repository` instead of `{ model, primaryKey }`.
- `UserStore` and `SessionStore` are throw-by-default. Apps must bind concrete persistent stores at bootstrap.
- `HttpUserContext.user` is no longer a shared field. Per-request identity is stored in a `WeakMap<request.headers, Promise<User>>` so ancestor-cached instances don't leak identity across scopes.
- `useHttpAuthentication` takes a `userDataSet: DataSetToken` — the old `getUserDataSet(injector)` / `getSessionDataSet(injector)` callbacks are gone.

## [13.0.0] - 2026-04-22

### 💥 Breaking Changes

### Removed the legacy `LoginAction`

The static `LoginAction` has been removed. It was deprecated in favor of the factory-based `createPasswordLoginAction(createCookieLoginStrategy(injector))`, which captures the auth services once at setup time instead of resolving them from the request-scoped injector on every call.

**Impact:** `import { LoginAction } from '@furystack/rest-service'` will fail.

**Migration:**

```ts
import { createPasswordLoginAction, createCookieLoginStrategy } from '@furystack/rest-service'

// old:
// '/login': LoginAction,
// new:
'/login': createPasswordLoginAction(createCookieLoginStrategy(injector)),
```

### Removed Swagger-named aliases and the `/swagger.json` auto-registration

The following deprecated Swagger-era aliases and the automatic `/swagger.json` backward-compat endpoint have been removed from `ApiManager`:

- `generateSwaggerJsonFromApiSchema` (alias of `generateOpenApiDocument`)
- `CreateGetSwaggerJsonAction` (alias of `CreateGetOpenApiDocumentAction`)
- `CreateDeprecatedSwaggerRedirect`
- `WithSchemaAndSwaggerAction<T>` (alias of `WithSchemaAndOpenApiAction<T>`)
- The auto-registered `GET /swagger.json` endpoint that `useRestService({ enableGetSchema: true })` previously exposed alongside `/openapi.json`

**Impact:** Imports of the aliases will fail. Any client still calling `/swagger.json` against a FuryStack server will get a 404; the `Deprecation` / `Link` headers that previously pointed to `/openapi.json` are gone.

**Migration:**

- Rename type / function imports to their OpenAPI-prefixed counterparts (`generateOpenApiDocument`, `CreateGetOpenApiDocumentAction`, `WithSchemaAndOpenApiAction`).
- Point clients at `/openapi.json` directly.

## [12.3.5] - 2026-04-17

### ⬆️ Dependencies

- Raised `path-to-regexp` to ^8.4.2 plus dev `@types/node` to ^25.6.0, `typescript` to ^6.0.3, and `vitest` to ^4.1.4.

## [12.3.4] - 2026-03-27

### ⬆️ Dependencies

- Updated `path-to-regexp` to ^8.4.0
- Updated `vitest` to ^4.1.2

## [12.3.3] - 2026-03-25

### 📦 Build

- Removed deprecated `baseUrl` from tsconfig.json for TypeScript 6 compatibility
- Removed `DOM.Iterable` from `lib` in tsconfig.json (merged into `DOM` in TypeScript 6)

### 🧪 Tests

- Added missing `.js` extensions to bare module imports in test files for TypeScript 6 strict module resolution

### ⬆️ Dependencies

- Upgraded `typescript` from ^5.9.3 to ^6.0.2
- Upgraded `vitest` from ^4.1.0 to ^4.1.1
- Upgraded `ws` from ^8.19.0 to ^8.20.0

## [12.3.2] - 2026-03-19

### ✨ Features

- OpenAPI document generation with metadata (`generateOpenApiDocument`, `CreateGetOpenApiDocumentAction`, `WithSchemaAndOpenApiAction`).
- Added server lifecycle events (`onServerListening`, `onServerClosed`) and HTTP auth events (`onLogin`, `onLogout`, `onSessionInvalidated`).
- `ApiManager` now responds with 400 for malformed percent‑encoded path parameters instead of crashing.

### ⬆️ Dependencies

- Upgraded `vite` from ^7.3.1 to ^8.0.0 for improved build performance and new features
- Upgraded `vitest` from ^4.0.18 to ^4.1.0
- Upgraded `@vitest/coverage-istanbul` from ^4.0.18 to ^4.1.0

## [12.3.1] - 2026-03-10

### ⬆️ Dependencies

- Updated `@furystack/core` dependency to the new major version

## [12.3.0] - 2026-03-07

### ⬆️ Dependencies

- Updated `@types/node` from `^25.3.1` to `^25.3.5`

### 🗑️ Deprecated

- `generateSwaggerJsonFromApiSchema` - Use `generateOpenApiDocument` instead
- `CreateGetSwaggerJsonAction` - Use `CreateGetOpenApiDocumentAction` instead
- `WithSchemaAndSwaggerAction` - Use `WithSchemaAndOpenApiAction` instead

### ✨ Features

### OpenAPI Document Generation with Metadata

- Added `generateOpenApiDocument()` - Replaces `generateSwaggerJsonFromApiSchema` with enhanced output. Now extracts request body, query parameter, and header parameter schemas from `Validate()` wrappers. Accepts a `metadata` parameter to emit document-level metadata (servers, tags, contact, license, externalDocs, securitySchemes) and operation-level metadata (tags, deprecated, summary, description).

- Added `CreateGetOpenApiDocumentAction` - Replaces `CreateGetSwaggerJsonAction`, serves the generated OpenAPI document at `/openapi.json`

- Added `WithSchemaAndOpenApiAction<T>` - Replaces `WithSchemaAndSwaggerAction<T>`, extending a `RestApi` with `/schema` and `/openapi.json` endpoints

### Metadata Round-Trip

Operation-level `tags`, `deprecated`, `summary`, and `description` from the `ApiEndpointDefinition` are now emitted into the generated OpenAPI document. When combined with `openApiToSchema()` from `@furystack/rest`, these fields survive the full round-trip.

### ♻️ Refactoring

- Renamed `swagger/generate-swagger-json.ts` to `openapi/generate-openapi-document.ts` with backward-compatible re-exports
- Changed the auto-registered schema endpoint from `/swagger.json` to `/openapi.json` in `ApiManager`

### 🧪 Tests

- Unit tests for `generateOpenApiDocument()` covering all HTTP methods (including HEAD, OPTIONS, TRACE, CONNECT), path/query/header parameter extraction, request body extraction, security, and operation metadata emission
- Round-trip integration tests importing OpenAPI JSON fixtures (basic example API, CRUD API, and advanced Pet Store API) and verifying structural fidelity through the `openApiToSchema() -> generateOpenApiDocument()` pipeline
- Type-level tests for `OpenApiToRestApi` with the advanced fixture covering `$ref` resolution, `allOf` composition, path parameters, request body extraction, and metadata
- Updated `validate.integration.spec.ts` to use the new `/openapi.json` endpoint

## [12.2.1] - 2026-03-06

### ⬆️ Dependencies

- Updated internal FuryStack dependencies

## [12.2.0] - 2026-03-03

### ✨ Features

### Server lifecycle events in `ServerManager`

`ServerManager` now emits `onServerListening` and `onServerClosed` events, allowing consumers to observe when HTTP servers start and stop:

```typescript
serverManager.addListener('onServerListening', ({ url, port, hostName }) => {
  console.log(`Server listening at ${url}`)
})

serverManager.addListener('onServerClosed', ({ url }) => {
  console.log(`Server at ${url} closed`)
})
```

### Authentication events in `HttpUserContext`

`HttpUserContext` now extends `EventHub` and emits `onLogin`, `onLogout`, and `onSessionInvalidated` events for authentication lifecycle observability.

### `onListenerError` support

`ServerManager`, `ProxyManager`, and `HttpUserContext` event maps now include `onListenerError` for consistent listener error handling.

### 🐛 Bug Fixes

- `ApiManager` now catches `URIError` from malformed percent-encoded URL path parameters and responds with a 400 error instead of crashing

### 🧪 Tests

- Added integration tests for 400 responses on malformed query parameter values and malformed percent-encoded path parameters

## [12.1.1] - 2026-02-27

### 🐛 Bug Fixes

- Fixed `HttpAuthenticationSettings` not respecting its `TUser` and `TSession` generic type parameters when resolving data sets. `getUserDataSet` now uses the configurable `model` property instead of the hardcoded `User` class, and `getSessionDataSet` now uses the new `sessionModel` property instead of the hardcoded `DefaultSession` class. This allows custom user and session types to work correctly with `useHttpAuthentication`.

## [12.1.0] - 2026-02-26

### 🔧 Chores

- Normalized line endings in `http-user-context.ts`, `http-authentication-settings.ts`, and related spec files

### ✨ Features

### `LoginResponseStrategy<TResult>` type

New pluggable type that decouples login actions from session/token creation. A strategy turns an authenticated `User` into an `ActionResult<TResult>` — the generic parameter flows through to the action's return type for full type inference.

```typescript
import type { LoginResponseStrategy } from '@furystack/rest-service'

type LoginResponseStrategy<TResult> = {
  createLoginResponse: (user: User, injector: Injector) => Promise<ActionResult<TResult>>
}
```

### `createCookieLoginStrategy(injector)`

Factory that creates a cookie-based `LoginResponseStrategy<User>`. On login it generates a random session ID, persists it in the session DataSet, and returns the user with a `Set-Cookie` header.

```typescript
import { createCookieLoginStrategy } from '@furystack/rest-service'

const cookieStrategy = createCookieLoginStrategy(injector)
// cookieStrategy.createLoginResponse(user, injector) → ActionResult<User> with Set-Cookie header
```

### `createPasswordLoginAction(strategy)`

Factory that creates a password-based login `RequestAction`. Authenticates via `HttpUserContext.authenticateUser()` then delegates session/token creation to the provided strategy. Includes timing-attack mitigation on failure.

```typescript
import { createPasswordLoginAction, createCookieLoginStrategy } from '@furystack/rest-service'

const cookieStrategy = createCookieLoginStrategy(injector)
const loginAction = createPasswordLoginAction(cookieStrategy)
// loginAction: RequestAction<{ result: User; body: { username: string; password: string } }>
```

### 🧪 Tests

- Added `login-response-strategy.spec.ts` — tests cookie strategy session creation, Set-Cookie headers, session persistence, and session ID uniqueness
- Added `password-login-action.spec.ts` — tests strategy delegation, user forwarding, auth failure handling, and custom strategy result types

### ⬆️ Dependencies

- Bumped `@types/node` from ^25.3.0 to ^25.3.1

## [12.0.0] - 2026-02-26

### ✨ Features

### Pluggable Authentication Provider System

Introduced the `AuthenticationProvider` type and refactored `HttpUserContext.authenticateRequest()` to iterate an ordered provider chain instead of hardcoded Basic Auth and Cookie Auth logic.

- `AuthenticationProvider` - Type for pluggable authentication providers. Each provider returns `User` on success, `null` if it doesn't apply, or throws on auth failure.
- `createBasicAuthProvider()` - Factory that extracts the existing Basic Auth logic into a standalone provider
- `createCookieAuthProvider()` - Factory that extracts the existing Cookie Auth logic into a standalone provider
- `HttpAuthenticationSettings.authenticationProviders` - Ordered list of providers, populated by `useHttpAuthentication()` and extensible by auth plugins like `useJwtAuthentication()`

**Usage:**

```typescript
useHttpAuthentication(injector, {
  enableBasicAuth: true,
  authenticationProviders: [myCustomProvider],
})
```

Custom providers are appended after the built-in Basic Auth and Cookie Auth providers.

### ♻️ Refactoring

- `useHttpAuthentication()` now eagerly resolves `PasswordAuthenticator` and store dependencies at setup time, constructing providers with resolved instances rather than passing the `Injector`
- `Authenticate()` middleware checks for a registered `'basic-auth'` provider by name instead of reading the `enableBasicAuth` flag when deciding whether to include the `WWW-Authenticate: Basic` response header
- Extracted shared store lookup helpers (`authenticateUserWithDataSet`, `findSessionById`, `findUserByName`, `extractSessionIdFromCookies`) into `authentication-providers/helpers.ts`

### 💥 Breaking Changes

- `HttpAuthenticationSettings.getUserStore(StoreManager)` → `getUserDataSet(Injector)` — now returns a `DataSet` instead of a `PhysicalStore`
- `HttpAuthenticationSettings.getSessionStore(StoreManager)` → `getSessionDataSet(Injector)`
- `HttpUserContext.getUserStore()` → `getUserDataSet()`
- `HttpUserContext.getSessionStore()` → `getSessionDataSet()`
- `authenticateUserWithStore()` → `authenticateUserWithDataSet()` — renamed helper with updated signature
- `useHttpAuthentication()` now requires DataSets for `User` and `DefaultSession` to be registered via `getRepository(injector).createDataSet()` before calling

### 🔄 Migration

**Setup:**

```typescript
// Before
useHttpAuthentication(injector, {
  getUserStore: (sm) => sm.getStoreFor(User, 'username'),
  getSessionStore: (sm) => sm.getStoreFor(DefaultSession, 'sessionId'),
})

// After — register DataSets first, defaults resolve them automatically
getRepository(injector).createDataSet(User, 'username')
getRepository(injector).createDataSet(DefaultSession, 'sessionId')
useHttpAuthentication(injector)
```

**Custom store accessors:**

```typescript
// Before
settings.getUserStore(storeManager)
settings.getSessionStore(storeManager)

// After
settings.getUserDataSet(injector)
settings.getSessionDataSet(injector)
```

## [11.0.7] - 2026-02-22

### ⬆️ Dependencies

- Updated `@furystack/core` dependency

## [11.0.6] - 2026-02-20

### ♻️ Refactoring

- Removed `any` type assertion in `createGetCollectionEndpoint`, relying on proper type inference from `DataSet.find()` instead

## [11.0.5] - 2026-02-19

### ⬆️ Dependencies

- Updated `@furystack/core` and `@furystack/repository`

## [11.0.4] - 2026-02-11

### 🐛 Bug Fixes

- Preserve original error cause in `PathProcessor.validateUrl()` using `{ cause: error }` for better error traceability

### ♻️ Refactoring

- Replaced semaphore-based server creation lock with a `pendingCreates` Map for deduplicating concurrent `getOrCreate()` calls. In-flight server creation promises are now reused instead of serialized behind a semaphore.
- Simplified `[Symbol.asyncDispose]()` — disposal now awaits pending server creations directly instead of waiting on a semaphore lock with a timeout.

### ⬆️ Dependencies

- Bump `vitest` from `^4.0.17` to `^4.0.18`
- Bump `@types/node` from `^25.0.10` to `^25.2.3`
- Removed `semaphore-async-await` dependency
- Updated internal dependencies

## [11.0.3] - 2026-02-09

### ⬆️ Dependencies

- Updated `@furystack/core` dependency
- Updated `@furystack/*` dependencies

## [11.0.2] - 2026-01-26

### 🔧 Chores

- Standardized author format, improved keywords, removed obsolete `gitHead`, added `engines` (Node 22+) and `sideEffects: false`

## [11.0.1] - 2026-01-26

### 🐛 Bug Fixes

- Added `owner` parameter when creating child injectors for API request handling, improving debuggability and traceability of injector hierarchies

### ⬆️ Dependencies

- Updated `@furystack/inject` with fix for singleton injector reference being overwritten by child injectors

## [11.0.0] - 2026-01-22

### 💥 Breaking Changes

### ApiEndpointSchema structure changed

The `ApiEndpointSchema` generic type now requires endpoints to be grouped by HTTP method.

**Before:**

```json
{
    "name": "My Endpoint",
    "description": "My Endpoint Description",
    "version": "5.2.1",
    "endpoints": {
        "/entity": {...}
    }
}
```

**After:**

```json
{
    "name": "My Endpoint",
    "description": "My Endpoint Description",
    "version": "5.2.1",
    "endpoints": {
        "GET": {
            "/entity": {...}
        },
        "POST": {
            "/entity": {...}
        }
    }
}
```

### ⬆️ Dependencies

- Dependency updates

### 🔧 Chores

- Migrated to centralized changelog management system
