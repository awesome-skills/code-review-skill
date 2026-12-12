# Async and Concurrency Patterns

> Cross-cutting guide for TypeScript/JavaScript code reviews. Covers the event-loop model, common concurrency hazards, cancellation, backpressure, bounded concurrency, and a review checklist.

## Table of Contents

- [Concurrency Model](#concurrency-model)
- [Common Traps](#common-traps)
- [Best Practices](#best-practices)
- [Complete TypeScript Example](#complete-typescript-example)
- [Review Checklist](#review-checklist)

---

## Concurrency Model

### Single-threaded event loop

JavaScript runs user code on a single thread with an event loop. Concurrency comes from interleaving asynchronous work, not from running JS code in parallel on the same call stack.

```
Call stack (one thing at a time)
  -> runs synchronous code until it returns
  -> schedules async work (I/O, timers, tasks)
  -> event loop picks the next ready callback/microtask

Microtask queue (Promise jobs): drained before the next macrotask
Macrotask queue (timers, I/O callbacks, message events): runs one task at a time
```

Key implication: `await` pauses the current async function, but it does **not** make the operation atomic. Other tasks can run between the point before `await` and the continuation after it.

### When to use what

| Workload | Preferred approach | Notes |
|----------|--------------------|-------|
| I/O-bound (HTTP, DB, file, IPC) | `async`/`await`, Promises | Keep the event loop free; use non-blocking APIs |
| CPU-bound (parsing large payloads, image/crypto work) | Worker threads / child processes | Avoid blocking the event loop; move heavy work off-thread |
| Mixed | Async I/O + worker pool | Keep orchestration async; offload CPU-heavy chunks |

For most TypeScript/JavaScript application code, the review focus is I/O concurrency, cancellation, and avoiding event-loop blocking.

---

## Common Traps

### Race conditions from interleaving across `await`

A race condition happens when correctness depends on timing. In JS, shared state can be observed in an inconsistent state across an `await`.

```ts
// Bad: check-then-act across await (two calls can both pass the check)
let balanceCents = 100;

async function withdraw(amountCents: number): Promise<void> {
  if (balanceCents >= amountCents) {
    await recordAudit("withdraw", amountCents); // interleaving point
    balanceCents -= amountCents;
  }
}

// If two withdraw(100) calls run concurrently, both may see 100 and overdraw.
```

```ts
// Good: serialize access to the shared state
class Mutex {
  private queue: Promise<void> = Promise.resolve();

  async runExclusive<T>(fn: () => Promise<T>): Promise<T> {
    const previous = this.queue;
    let release!: () => void;
    this.queue = new Promise<void>((resolve) => {
      release = resolve;
    });
    await previous;
    try {
      return await fn();
    } finally {
      release();
    }
  }
}

const balanceLock = new Mutex();
let safeBalanceCents = 100;

async function safeWithdraw(amountCents: number): Promise<void> {
  await balanceLock.runExclusive(async () => {
    if (safeBalanceCents < amountCents) throw new Error("insufficient funds");
    await recordAudit("withdraw", amountCents);
    safeBalanceCents -= amountCents;
  });
}
```

The fix depends on the case: serialize with a mutex/queue, use atomic datastore operations, or eliminate shared mutable state.

### Deadlock with async mutexes

Async code can deadlock when a task waits for a lock/resource that can only be released by work that cannot progress.

```ts
// Bad: deadlock caused by lock re-entry (non-reentrant mutex)
const lock = new Mutex();

async function update(): Promise<void> {
  await lock.runExclusive(async () => {
    await update(); // waits for the same lock that is already held
  });
}
```

Other deadlock patterns:
- Two async tasks each hold a lock/permit and wait for the other.
- A task awaits completion of another task that is stuck behind the same bounded queue/semaphore.
- A consumer stops draining a queue, while producers are blocked waiting for queue space.

Avoid nested lock acquisition, define a strict lock order when multiple locks exist, keep critical sections small, and use timeouts/cancellation where waiting can hang forever.

### Starvation

Starvation occurs when some work never gets a fair chance to run.

```ts
// Bad: CPU-heavy loop starves timers and I/O callbacks
function processHugeList(items: Item[]): void {
  for (const item of items) {
    heavySyncWork(item); // never yields to the event loop
  }
}
```

```ts
// Good: yield periodically for long-running cooperative work
async function processHugeList(items: Item[]): Promise<void> {
  for (let i = 0; i < items.length; i++) {
    heavySyncWork(items[i]);
    if (i % 1000 === 0) {
      await new Promise<void>((resolve) => setTimeout(resolve, 0)); // yield
    }
  }
}
```

For real CPU-heavy workloads, prefer a worker thread instead of yielding inside the request path.

### Task, listener, and timer leaks

Leaked async work keeps memory alive, wastes resources, and can cause duplicate side effects.

```ts
// Bad: interval is never cleared
function startPolling(): void {
  setInterval(async () => {
    await refreshStats();
  }, 1000);
}

// Bad: event listener is never removed
emitter.on("data", onData);
await doWork();
// onData keeps running for future events

// Bad: detached task with no lifecycle owner
function handleRequest() {
  void syncCache(); // no cancellation, no error handling, no ownership
}
```

```ts
// Good: tie lifecycle to an owner and clean up
function startPolling(signal: AbortSignal): void {
  const id = setInterval(() => {
    void refreshStats().catch((err) => {
      console.error({ err }, "polling refresh failed");
    });
  }, 1000);

  signal.addEventListener("abort", () => clearInterval(id), { once: true });
}
```

Every long-lived timer, listener, subscription, worker, or background task needs an owner and a shutdown path.

### Blocking the event loop

Because JS runs on one thread, synchronous CPU work or synchronous I/O blocks every pending request, timer, and signal handler on that loop.

```ts
// Bad: blocks the event loop
import { readFileSync } from "node:fs";

export function handler(): string {
  const data = readFileSync("/tmp/large.json", "utf8"); // synchronous I/O
  const parsed = JSON.parse(data);
  return String(parsed.items.length);
}
```

```ts
// Good: non-blocking I/O
import { readFile } from "node:fs/promises";

export async function handler(): Promise<string> {
  const data = await readFile("/tmp/large.json", "utf8");
  const parsed = JSON.parse(data) as { items: unknown[] };
  return String(parsed.items.length);
}
```

Watch for blocking calls in request handlers: `*Sync` fs APIs, large synchronous JSON parsing/stringify, tight loops, expensive crypto/compression on the main thread, and `await`-less CPU work hidden inside an `async` function.

---

## Best Practices

### Structured concurrency

Structured concurrency means concurrent tasks have a clear owner, scope, and cleanup path. Starting a task should come with a decision about how it is awaited, canceled, and reported.

```ts
// Bad: unstructured fan-out (errors and lifecycle are detached)
function processAll(items: Item[]): void {
  for (const item of items) {
    void processItem(item);
  }
}
```

```ts
// Good: scoped fan-out, all tasks owned by the current operation
async function processAll(items: Item[]): Promise<void> {
  await Promise.all(items.map((item) => processItem(item)));
}
```

Use `Promise.all` when all work is required and fail-fast is acceptable. Use `Promise.allSettled` when partial results are acceptable and failures must be collected. Avoid detached `void` tasks unless they are intentionally fire-and-forget with error handling.

### Cancellation with `AbortController` / `AbortSignal`

Use `AbortSignal` to propagate cancellation through async boundaries (fetch, timers, custom APIs, queues).

```ts
async function fetchJson<T>(url: string, signal: AbortSignal): Promise<T> {
  const response = await fetch(url, { signal });
  if (!response.ok) {
    throw new Error(`request failed with status ${response.status}`);
  }
  return (await response.json()) as T;
}

async function loadWithTimeout(url: string): Promise<unknown> {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(new Error("timeout")), 5000);
  try {
    return await fetchJson(url, controller.signal);
  } finally {
    clearTimeout(timeout);
  }
}
```

Rules of thumb:
- Accept an `AbortSignal` in long-running or I/O-bound functions.
- Pass the same signal to downstream calls.
- Check `signal.aborted` before expensive steps and between batches.
- Clean up timers/listeners when aborting.

### Backpressure

Backpressure prevents fast producers from overwhelming slow consumers. Unbounded queues turn latency spikes into memory exhaustion.

```ts
// Bad: unbounded queue
const queue: Job[] = [];
function enqueue(job: Job): void {
  queue.push(job); // grows without limit
}
```

```ts
// Good: bounded queue that applies pressure
class BoundedQueue<T> {
  private readonly items: T[] = [];
  constructor(private readonly maxSize: number) {}

  push(item: T): void {
    if (this.items.length >= this.maxSize) {
      throw new Error(`queue is full (max ${this.maxSize})`);
    }
    this.items.push(item);
  }

  shift(): T | undefined {
    return this.items.shift();
  }

  get size(): number {
    return this.items.length;
  }
}
```

Depending on the system, backpressure can mean rejecting new work, blocking producers, dropping with metrics, or returning "try again later". The important part is that the limit is explicit.

### Bounded concurrency

Running every operation at once can exhaust sockets, file descriptors, memory, or downstream services. Limit concurrency.

```ts
async function mapWithConcurrency<T, R>(
  items: readonly T[],
  limit: number,
  worker: (item: T, index: number) => Promise<R>,
): Promise<R[]> {
  if (limit < 1) throw new Error("limit must be at least 1");

  const results: R[] = new Array(items.length);
  let nextIndex = 0;

  const runners = Array.from({ length: Math.min(limit, items.length) }, async () => {
    while (nextIndex < items.length) {
      const current = nextIndex;
      nextIndex += 1;
      results[current] = await worker(items[current], current);
    }
  });

  await Promise.all(runners);
  return results;
}
```

This worker-pool pattern keeps at most `limit` operations in flight and preserves input order in the result.

---

## Complete TypeScript Example

The example below combines bounded concurrency, AbortSignal cancellation, per-item timeouts, error collection, and explicit lifecycle handling.

```ts
type TaskResult<T> =
  | { index: number; status: "fulfilled"; value: T }
  | { index: number; status: "rejected"; error: Error }
  | { index: number; status: "cancelled"; error: Error };

function toError(value: unknown): Error {
  return value instanceof Error ? value : new Error(`non-error thrown: ${String(value)}`);
}

function createAbortError(reason?: unknown): Error {
  if (reason instanceof Error) return reason;
  const error = new Error(reason ? String(reason) : "operation aborted");
  error.name = "AbortError";
  return error;
}

async function withTimeout<T>(
  fn: (signal: AbortSignal) => Promise<T>,
  timeoutMs: number,
  parentSignal?: AbortSignal,
): Promise<T> {
  const controller = new AbortController();
  const onAbort = () => controller.abort(parentSignal?.reason ?? new Error("aborted"));
  parentSignal?.addEventListener("abort", onAbort, { once: true });

  const timeout = setTimeout(() => {
    controller.abort(new Error(`timed out after ${timeoutMs}ms`));
  }, timeoutMs);

  try {
    if (parentSignal?.aborted) {
      throw createAbortError(parentSignal.reason);
    }
    return await fn(controller.signal);
  } finally {
    clearTimeout(timeout);
    parentSignal?.removeEventListener("abort", onAbort);
  }
}

export async function runWithConcurrency<T, R>(
  items: readonly T[],
  options: {
    limit: number;
    timeoutMs: number;
    signal?: AbortSignal;
    worker: (item: T, signal: AbortSignal) => Promise<R>;
  },
): Promise<TaskResult<R>[]> {
  const { limit, timeoutMs, signal, worker } = options;
  if (limit < 1) throw new Error("limit must be at least 1");
  if (timeoutMs < 1) throw new Error("timeoutMs must be at least 1");

  const results: TaskResult<R>[] = new Array(items.length);
  let nextIndex = 0;

  const runners = Array.from({ length: Math.min(limit, items.length) }, async () => {
    while (true) {
      if (signal?.aborted) {
        return;
      }

      const current = nextIndex;
      nextIndex += 1;
      if (current >= items.length) {
        return;
      }

      try {
        const value = await withTimeout((itemSignal) => worker(items[current], itemSignal), timeoutMs, signal);
        results[current] = { index: current, status: "fulfilled", value };
      } catch (err) {
        const error = toError(err);
        if (signal?.aborted || error.name === "AbortError") {
          results[current] = { index: current, status: "cancelled", error };
        } else {
          results[current] = { index: current, status: "rejected", error };
        }
      }
    }
  });

  await Promise.all(runners);

  // Mark any unstarted slots as cancelled when the parent signal aborted early.
  for (let i = 0; i < results.length; i++) {
    if (!results[i]) {
      results[i] = {
        index: i,
        status: "cancelled",
        error: createAbortError(signal?.reason ?? new Error("aborted before start")),
      };
    }
  }

  return results;
}

// Example usage:
// const controller = new AbortController();
// const results = await runWithConcurrency(urls, {
//   limit: 5,
//   timeoutMs: 2000,
//   signal: controller.signal,
//   worker: async (url, signal) => {
//     const res = await fetch(url, { signal });
//     if (!res.ok) throw new Error(`HTTP ${res.status} for ${url}`);
//     return res.text();
//   },
// });
```

Notes for reviewers:
- Concurrency is bounded (`limit`) so a large input does not create unbounded in-flight work.
- Cancellation is cooperative and propagated via `AbortSignal`.
- Each item has a timeout; timers are cleaned up.
- Results preserve input order and make failure/cancellation visible.

---

## Review Checklist

### Correctness and lifecycle
- [ ] Every concurrent task has an owner and a clear completion path (no leaked tasks).
- [ ] Promises are awaited, returned, or intentionally fire-and-forget with error handling.
- [ ] Timers, listeners, subscriptions, and workers are cleaned up on success, failure, and cancellation.
- [ ] Shared mutable state is protected from interleaving across `await` (mutex/queue/atomic operation).
- [ ] Code does not rely on timing assumptions that break under interleaving.

### Event loop and performance
- [ ] No blocking synchronous I/O or CPU-heavy work on the main event loop.
- [ ] Long-running CPU work is offloaded (worker thread/process) or chunked with yielding when appropriate.
- [ ] Independent I/O is concurrent where safe, but not unbounded.
- [ ] Concurrency limits are defined for fan-out operations.
- [ ] Backpressure exists for queues/streams (bounded size, drop/reject/block strategy).

### Cancellation and failure handling
- [ ] Long-running operations accept and propagate `AbortSignal`.
- [ ] Timeouts are applied to external calls and slow operations where needed.
- [ ] Abort/timeout paths clean up resources (timers, listeners, in-flight handles).
- [ ] Failures are surfaced or collected intentionally (`Promise.all` vs `Promise.allSettled`).
- [ ] Retries (if any) are bounded and do not amplify load during outages.

### Deadlock and starvation risks
- [ ] No async mutex re-entry or circular lock/wait dependency.
- [ ] Lock/permit acquisition has a clear release path (`finally`).
- [ ] Queues cannot fill indefinitely; producers and consumers have a backpressure contract.
- [ ] High-volume work cannot starve other tasks indefinitely.
