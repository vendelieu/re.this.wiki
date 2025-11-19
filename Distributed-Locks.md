# ReDistributedLock

### Coroutine-friendly, Redis-backed, Reentrant Distributed Locks

`ReDistributedLock` is a distributed lock primitive provided by **ReThis**. It coordinates access to shared resources across multiple workers or services, while playing nicely with *Kotlin coroutines, structured concurrency, reentrancy, cancellation,* and *Redis TTL semantics*.

> **Status:** `@ReThisExperimental` – the API is stable for everyday use but may evolve. Pin versions in production.

---

## Why this lock exists

When multiple processes share a resource (database rows, API quotas, cache regions, files, queue partitions…), they must coordinate safely. Traditional JVM locks don’t work across machines; naïve Redis locks are fragile; and many coroutine-based systems break under cancellation.

`ReDistributedLock` solves these issues:

* ✔ **Distributed** — works across processes, hosts, languages
* ✔ **Coroutine-aware** — safe under `suspend`, structured scopes, and cancellation
* ✔ **Reentrant** — the same owner may acquire the same key multiple times
* ✔ **Watchdog-protected** — TTL is refreshed automatically while you work
* ✔ **Atomic** — implemented with Lua scripts to guarantee correctness
* ✔ **Safe cleanup** — unlock runs under `NonCancellable`

---

## Quick start

### Acquire a lock from the client

```kotlin
@OptIn(ReThisExperimental::class)
suspend fun process(client: ReThis) {
    val lock = client.reDistributedLock(
        key = "locks:tenant:123",
        waitTime = 50.milliseconds,   // backoff base between retries
        leaseTime = 30.seconds,       // TTL (auto-refreshed by watchdog)
    )

    lock.withLock {
        // safely locked
        // ... critical section ...
    }
}
```

### Manual lock/unlock

```kotlin
val lock = client.reDistributedLock("locks:my-key")

try {
    lock.lock()     // suspends and retries with jitter
    // critical work
} finally {
    lock.unlock()   // always attempted, even on cancellation
}
```

---

## API surface

### Interface: `ReDistributedLock`

```kotlin
suspend fun tryLock(waitTime: Duration = ZERO, leaseTime: Duration = ZERO): Boolean
suspend fun lock(leaseTime: Duration = ZERO)
suspend fun unlock(): Boolean
```

### Factory: `reDistributedLock`

```kotlin
suspend fun ReThis.reDistributedLock(
    key: String,
    waitTime: Duration = 50.milliseconds,
    leaseTime: Duration = 30.seconds
): ReDistributedLock
```

### Structured helper: `withLock`

```kotlin
suspend inline fun <T> ReDistributedLock.withLock(
    leaseTime: Duration = ZERO,
    block: suspend () -> T
): T
```

* Guarantees unlock in `NonCancellable`
* Use this for almost every real workload

---

## Design overview

### What happens when you acquire a lock?

```
+------------------------------+
| coroutine calls lock()       |
|   -> try to acquire Redis key|
|   -> Lua script checks owner |
|   -> creates or increments   |
|      reentrant depth         |
|   -> sets TTL (leaseTime)    |
|   -> watchdog starts         |
+------------------------------+
```

### Reentrancy rules

* The lock is **owned by a coroutine Job lineage**.
* Calls from the same job or its children are considered the same owner.
* Depth is tracked locally + in Redis (`count`).
* Unlock decrements depth; when depth reaches zero, Redis key is deleted.

### Cancellation safety

* If your coroutine is cancelled inside the critical section, `withLock` guarantees:

  * the critical section stops
  * `unlock()` is executed under `NonCancellable`
  * Redis state remains consistent

### Watchdog

A background coroutine refreshes TTL every ~⅓ of `leaseTime` (with jitter).
It stops and flags errors if refresh fails (e.g., Redis connection loss).

---

## Redis data model

Each lock key is a **HASH**:

```
owner = "inst:<uuid>:<ownerId>:<uuid>"
count = <reentrant-depth>
ver   = 1  // version marker
TTL   = controlled by leaseTime/watchdog
```

### Lua scripts (atomic)

| Script           | Purpose              | Return values                                 |
| ---------------- | -------------------- | --------------------------------------------- |
| `ACQUIRE_SCRIPT` | Acquire or reenter   | `1` OK, `0` someone else owns, `-1/-2` errors |
| `RELEASE_SCRIPT` | Decrement or release | `1` OK, `0` absent, `-1/-2` errors            |
| `REFRESH_SCRIPT` | TTL refresh          | `1` OK, `0` absent, `-1` owner mismatch       |

TTL is validated after acquisition; very low TTL results in `LockLostException`.

---

## Usage patterns

### 1. Timed best-effort acquisition

```kotlin
val acquired = lock.tryLock(
    waitTime = 250.milliseconds,
    leaseTime = 10.seconds
)

if (acquired) {
    try {
        // work
    } finally {
        lock.unlock()
    }
} else {
    // fallback
}
```

### 2. Idiomatic structured locking

```kotlin
lock.withLock(leaseTime = 20.seconds) {
    // all cleanup is automatic
}
```

### 3. Safe reentrancy inside the same job tree

```kotlin
lock.withLock {
    // outer
    lock.withLock {
        // inner (same owner)
    }
}
```

---

## Choosing parameters

### `key`

* Use a stable namespace:
  `locks:{tenantId}:{resourceId}`
* Never manually modify the key contents.

### `waitTime`

* Base sleep between retry attempts
* Larger wait times reduce pressure on Redis when heavily contended

### `leaseTime`

* TTL for the lock (watchdog extends it)
* Should exceed worst-case critical-section duration
* Rule of thumb: `leaseTime >= 3 × P99 duration`

---

## Concurrency semantics

* A coroutine **must** have a `Job` in context; otherwise creation fails.
* `Job.isRelativeTo(...)` defines ownership for reentrancy.
* Cancellation never leaks the lock when using `withLock`.

---

## Troubleshooting

| Symptom                        | Meaning                                   | Fix                                                             |
| ------------------------------ | ----------------------------------------- | --------------------------------------------------------------- |
| `LockLostException` on acquire | Token mismatch or corrupted state         | Ensure no external writes to the key; verify correct key naming |
| `LockLostException` on unlock  | Attempted non-owner unlock or key expired | Check critical section time vs. `leaseTime`                     |
| Watchdog stops                 | TTL refresh failed                        | Redis performance/timeout issue; check logs                     |
| TTL too low after acquire      | High Redis latency                        | Increase `leaseTime`; inspect cluster health                    |
| `No Job in context`            | Non-coroutine thread called the API       | Call from `suspend` or a coroutine builder                      |

---

## Common do’s and don’ts

**Do**

* ✔ Use `withLock` for 99% of cases
* ✔ Monitor Redis latency
* ✔ Use well-scoped keys
* ✔ Tune `leaseTime` appropriately

**Don’t**

* ❌ Edit the lock key manually
* ❌ Share lock instances across unrelated scopes
* ❌ Expect strict fairness (jitter reduces contention)

---

## Minimal example

```kotlin
@OptIn(ReThisExperimental::class)
suspend fun updateTenant(client: ReThis, tenantId: String) {
    val lock = client.reDistributedLock("locks:tenant:$tenantId")
    lock.withLock {
        // 1) read model
        // 2) compute changes
        // 3) write updates
    }
}
```
