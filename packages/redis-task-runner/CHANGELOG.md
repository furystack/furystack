# Changelog

## [1.0.4] - 2026-12-23

### ⬆️ Dependencies

- Updated dependencies

## [1.0.3] - 2026-11-14

### 🧹 Chores

- Aligned the Node.js engine requirement with the repository baseline (`>=24.0.0`).

### Dependencies

- Patch release to include updated FuryStack dependency versions
- Patch release to include updated FuryStack dependencies

### ⬆️ Dependencies

- Patch release to include updated `@furystack/redis-cross-node-bus`, `@furystack/task-runner`, and `@furystack/rest-service` dependencies.
- Updated dependencies

### 🐛 Bug Fixes

- Patch release to include updated dependencies.
- Patch release to include updated `@furystack/rest-service` dependency
- Patch release to include updated `@furystack/rest-service` dependency.

## [1.0.2] - 2026-09-18

### ⬆️ Dependencies

- Updated dependencies

## [1.0.1] - 2026-08-26

### ⬆️ Dependencies

- Updated `@aws-sdk/client-s3` to `^3.1090.0`
- Updated dependencies
- Bumped `redis` to `^6.1.0`, dev `@aws-sdk/client-s3` to `^3.1085.0`, and raised dev `typescript` to `^7.0.2`, `@types/node` to `^26.1.1`, and `vitest` to `^4.1.10`. No source changes — dependency bump only.

## [1.0.0] - 2026-06-05

### 💥 Breaking Changes

### First public release — initial stable API surface

First public release of `@furystack/redis-task-runner`, published as a major to establish the package's stable, SemVer-governed public API. There is no prior published version to migrate from; everything documented below under **Features** is part of this initial surface.

**Impact:** New consumers only — there is no migration path because no earlier version was published.

### ✨ Features

### Initial release — Redis Streams adapter for `@furystack/task-runner`

First publishable revision of the Redis-Streams-backed queue transport. Implements the `QueueAdapter` contract introduced by `@furystack/task-runner` so apps swap transports via a single `injector.bind`:

```typescript
import { createInjector } from '@furystack/inject'
import { TaskRunner } from '@furystack/task-runner'
import { defineRedisTaskRunner } from '@furystack/redis-task-runner'
import { createClient } from 'redis'

const client = createClient({ url: process.env.REDIS_URL })
await client.connect()

await using injector = createInjector()
injector.bind(TaskRunner, defineRedisTaskRunner({ client, serviceName: 'svc-a', topicPrefix: 'svc-a/' }))
```

Caller owns the `redis` client lifecycle; the adapter never closes it (same ownership rule as `@furystack/redis-cross-node-bus`).

### Per-`(type, handlerVersion)` stream sharding

Tasks are published to `${topicPrefix}tasks:queue:${type}:v${handlerVersion}`. Workers subscribe only to the shards whose `(type, version)` they support, eliminating claim-time version mismatches at the broker. Tag dimensions are dynamic per-worker registration and remain a claim-time concern.

### Broker-side visibility reclaim via `XAUTOCLAIM`

Each slot iteration runs `XAUTOCLAIM` first (idle threshold = the per-type `visibilityTimeoutMs`); reclaimed PEL entries flow through the same `onClaim` path as fresh messages, and the runner core finalizes the prior attempt as `'timed-out'` before starting a fresh one. `XCLAIM JUSTID` resets idle on `ctx.heartbeat` and on every coalesced `reportProgress` write.

### Cross-node idempotency lease via `SET NX EX`

`acquireIdempotencyLease({ type, key, taskId })` writes `${prefix}tasks:idem:${type}:${key} → taskId` with `NX EX 86400`. Concurrent submitters across nodes lose the race deterministically — the runner core returns the prior winner's task instead of duplicating the row.

### Delayed dispatch via single-ZSET scheduler

Tasks submitted with a future `notBefore` are parked in a single global `${prefix}tasks:scheduler` ZSET (member = JSON `{taskId, type, handlerVersion}`, score = epoch ms). Every adapter instance runs a 250 ms scheduler timer that evaluates a small Lua script atomically popping due entries (`ZRANGEBYSCORE` + `ZREM`) and `XADD`ing them onto the matching `(type, version)` stream. Lua atomicity prevents two adapter instances from double-dispatching the same delayed task.

```typescript
await runner.submit({
  type: 'send-reminder',
  payload: { userId: 'u1' },
  handlerVersion: 1,
  notBefore: new Date(Date.now() + 60_000),
})
```

Tune via the new `schedulerIntervalMs` constructor option — default 250 ms balances delay precision against broker chatter.

### Capability declaration

| Capability            | Value   |
| --------------------- | ------- |
| `persistent`          | `true`  |
| `distributed`         | `true`  |
| `delayedDispatch`     | `true`  |
| `fleetCapEnforcement` | `false` |
| `brokerSideReclaim`   | `true`  |

`fleetCapEnforcement` is intentionally `false` in this release and lands in a follow-up PR as described in `docs/internal/distributed-task-management.md` Milestone 3 implementation notes.

### 🧪 Tests

- Unit suite stubbing the `redis` client to verify XADD / XREADGROUP / XAUTOCLAIM / XACK / XCLAIM JUSTID / SET NX EX / ZADD / EVAL call shapes, BUSYGROUP idempotency, idempotency-lease race outcomes, scheduler-tick payload shape, and malformed-entry handling.
- Integration suite gated on `docker-compose up redis` covering submit/claim/complete, two-worker no-double-execute, broker-side reclaim, draft/start two-phase, cancel-broadcast, and `notBefore` honoring with scheduler ZSET parking.
