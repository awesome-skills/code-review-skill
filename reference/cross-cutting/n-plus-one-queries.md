# N+1 Query Problem — TypeScript and Prisma Guide

> The N+1 query problem is the most common performance anti-pattern in ORMs and data-access layers. This guide covers the problem definition, impact, detection techniques, general solutions, and concrete TypeScript/Prisma implementations.

## Table of Contents

- [Problem Definition](#problem-definition)
- [Impact](#impact)
- [Detection](#detection)
  - [Prisma Query Event Logging](#prisma-query-event-logging)
  - [Query-Count Assertions in Tests](#query-count-assertions-in-tests)
  - [APM and Observability](#apm-and-observability)
- [General Solutions](#general-solutions)
- [TypeScript / Prisma Implementation](#typescript--prisma-implementation)
  - [The Anti-Pattern](#the-anti-pattern)
  - [Solution 1: include](#solution-1-include)
  - [Solution 2: select Projection](#solution-2-select-projection)
  - [Solution 3: Batched in Queries](#solution-3-batched-in-queries)
  - [Solution 4: DataLoader](#solution-4-dataloader)
- [Review Checklist](#review-checklist)

---

## Problem Definition

The N+1 query problem means: **one query fetches N parent records, and then N additional queries are issued in a loop to fetch related data**.

```
Request flow:
  1 query   -> fetch N parent records
  N queries -> fetch related data for each parent
  ---------
  Total: 1 + N queries
```

### Why It Hurts

| Problem | Impact |
|---------|--------|
| **Query count grows linearly** | 100 records = 101 SQL statements, 1,000 records = 1,001 statements |
| **Network latency adds up** | Every query has a round-trip time (RTT); N round trips are far slower than one batched query |
| **Connection pool exhaustion** | Many concurrent queries consume database connections and slow down the whole application |
| **Hard to notice in development** | Small development datasets hide the pattern; performance collapses when production data grows |

---

## Impact

### Scenario: Fetching 100 Users and Their Orders

| Approach | SQL Statements | Latency (assuming RTT = 1 ms) | Best For |
|----------|----------------|-------------------------------|----------|
| N+1 lazy loading | 101 | ~101 ms | Very small datasets |
| Eager loading (JOIN) | 1 | ~1 ms | One-to-one, one-to-many, moderate data |
| Eager loading (IN) | 2 | ~2 ms | Many-to-many, large datasets |
| DataLoader / batching | 2 | ~2 ms | GraphQL and complex graph queries |

### SQL Comparison

```sql
-- N+1: 1 + 100 = 101 queries
SELECT * FROM users;                          -- query 1
SELECT * FROM orders WHERE user_id = 1;       -- query 2
SELECT * FROM orders WHERE user_id = 2;       -- query 3
...
SELECT * FROM orders WHERE user_id = 100;     -- query 101

-- Batched: 2 queries
SELECT * FROM users;
SELECT * FROM orders WHERE user_id IN (1, 2, ..., 100);
```

---

## Detection

### Prisma Query Event Logging

Enable Prisma query events in development or in a test environment and inspect the statements that are actually executed:

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  log: [{ emit: 'event', level: 'query' }],
});

prisma.$on('query', (event) => {
  console.log(`[prisma] ${event.duration}ms ${event.query}`);
});
```

To attribute query counts to a single request, propagate a request-scoped context with `AsyncLocalStorage`:

```typescript
import { AsyncLocalStorage } from 'node:async_hooks';
import { PrismaClient } from '@prisma/client';

type QueryContext = {
  requestId: string;
  queryCount: number;
};

export const queryContext = new AsyncLocalStorage<QueryContext>();

const prisma = new PrismaClient({
  log: [{ emit: 'event', level: 'query' }],
});

prisma.$on('query', (event) => {
  const ctx = queryContext.getStore();
  if (!ctx) return;

  ctx.queryCount += 1;
  console.log(
    JSON.stringify({
      requestId: ctx.requestId,
      durationMs: event.duration,
      query: event.query,
    }),
  );
});

export async function runWithQueryTracking<T>(
  requestId: string,
  fn: () => Promise<T>,
): Promise<{ result: T; queryCount: number }> {
  const ctx: QueryContext = { requestId, queryCount: 0 };
  const result = await queryContext.run(ctx, fn);
  return { result, queryCount: ctx.queryCount };
}
```

Log query shapes, not just raw SQL. Repeated copies of the same `SELECT ... WHERE user_id = $1` shape with different parameter values are a strong N+1 signal.

### Query-Count Assertions in Tests

Assert an upper bound on query count in integration tests. This catches N+1 regressions before they reach production:

```typescript
import { PrismaClient } from '@prisma/client';
import { expect, it } from 'vitest';

function createCountingClient() {
  const prisma = new PrismaClient({
    log: [{ emit: 'event', level: 'query' }],
  });

  let queryCount = 0;
  prisma.$on('query', () => {
    queryCount += 1;
  });

  return {
    prisma,
    getQueryCount: () => queryCount,
  };
}

it('loads users and their posts with a bounded number of queries', async () => {
  const { prisma, getQueryCount } = createCountingClient();

  const users = await prisma.user.findMany({
    include: { posts: true },
    take: 50,
  });

  expect(users.length).toBeGreaterThan(0);
  expect(getQueryCount()).toBeLessThanOrEqual(2);

  await prisma.$disconnect();
});
```

Keep the dataset boundary in mind: the assertion should fail if the number of parent records increases but the query count grows with it. Prefer testing a list endpoint with enough seeded rows that a per-row query would be obvious. If a test suite shares a client, reset the counter between tests or create a fresh counting client per test.

### APM and Observability

Instrument Prisma with OpenTelemetry so every query becomes a trace span and can be aggregated per request:

```typescript
import { PrismaInstrumentation } from '@prisma/instrumentation';
import { registerInstrumentations } from '@opentelemetry/instrumentation';

registerInstrumentations({
  instrumentations: [new PrismaInstrumentation()],
});
```

Use the resulting telemetry in the following ways:

- **Per-request query count** — alert when an HTTP request or GraphQL operation exceeds a threshold such as 20 database queries.
- **Repeated query shapes** — group spans by normalized statement and flag one shape executed many times within a single trace.
- **Latency percentiles** — watch p95 and p99 database time, not only averages.
- **Slow-query alerts** — route Prisma query spans and database logs to Datadog, New Relic, Grafana, or another APM backend.
- **Sampling** — keep enough traces to observe list endpoints; N+1 problems often appear only under realistic page sizes.

---

## General Solutions

### Solution 1: Eager Loading

Fetch parent and related records together with a JOIN or with an ORM-generated batched query. This is a good fit for one-to-one and one-to-many relations.

### Solution 2: Batched IN Queries

Fetch parents first, collect their IDs, then fetch all related records with `WHERE foreign_key IN (...)`. This is a good fit for many-to-many relations and large result sets.

### Solution 3: DataLoader Pattern

In GraphQL or other graph-shaped access patterns, collect all requested keys during a tick, merge them into one batch query, and return results in the same order as the keys.

```
// DataLoader pseudocode
class DataLoader<K, V> {
    load(key: K): Promise<V>             // register demand, do not query immediately
    loadMany(keys: K[]): Promise<V[]>    // merge into one batch query
}
```

### Solution 4: Projection

Select only the fields the caller needs. Projection does not remove the N+1 pattern by itself, but it reduces payload size and makes batched queries cheaper:

```sql
-- Too much data
SELECT * FROM users JOIN profiles ON profiles.user_id = users.id;

-- Only the required columns
SELECT users.name, profiles.avatar_url
FROM users
JOIN profiles ON profiles.user_id = users.id;
```

---

## TypeScript / Prisma Implementation

### The Anti-Pattern

```typescript
// One query for all orders, then one additional query per order.
const orders = await prisma.order.findMany();
const ordersWithCustomers = [];

for (const order of orders) {
  const customer = await prisma.customer.findUnique({
    where: { id: order.customerId },
  });

  ordersWithCustomers.push({ ...order, customer });
}
```

Wrapping the loop in `Promise.all` does not fix the query count. It only overlaps latency:

```typescript
// Still N+1: Promise.all runs the queries concurrently, but does not batch them.
const ordersWithCustomers = await Promise.all(
  orders.map(async (order) => ({
    ...order,
    customer: await prisma.customer.findUnique({
      where: { id: order.customerId },
    }),
  })),
);
```

### Solution 1: include

Use `include` to load a relation as part of the parent query. Prisma either joins the relation or issues one additional batched query, depending on the relation load strategy and database support:

```typescript
// One query for orders plus one batched query for customers.
const orders = await prisma.order.findMany({
  include: { customer: true },
});
```

Nested relations can be included in the same call:

```typescript
const users = await prisma.user.findMany({
  include: {
    posts: {
      include: { comments: true },
    },
  },
});
```

On supported databases and Prisma versions, `relationLoadStrategy: 'join'` forces a single JOIN query. Otherwise Prisma still uses a bounded number of batched queries rather than one query per parent:

```typescript
const users = await prisma.user.findMany({
  relationLoadStrategy: 'join',
  include: { posts: true },
});
```

On list endpoints, avoid unbounded collection includes. Paginate the parent query with `take` and `cursor`, and select only the relation fields the response needs.

### Solution 2: select Projection

Use `select` to return only the necessary fields. A nested `select` can also project relation fields:

```typescript
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
    posts: {
      select: {
        id: true,
        title: true,
      },
    },
  },
});
```

`select` and `include` cannot be used together at the same level. Prefer `select` for API responses and read models; use `include` when the full related record is genuinely required.

### Solution 3: Batched in Queries

When Prisma's relation loading does not fit the access pattern, batch manually with `in` and group the results in memory:

```typescript
const users = await prisma.user.findMany({
  select: { id: true },
});

const userIds = users.map((user) => user.id);

const posts = await prisma.post.findMany({
  where: { userId: { in: userIds } },
  select: {
    id: true,
    title: true,
    userId: true,
  },
});

const postsByUserId = new Map<number, typeof posts>();

for (const post of posts) {
  const existing = postsByUserId.get(post.userId) ?? [];
  existing.push(post);
  postsByUserId.set(post.userId, existing);
}
```

This is two queries regardless of the number of users. For very large ID lists, chunk the IDs to stay below database parameter limits:

```typescript
const CHUNK_SIZE = 1_000;

async function findPostsByUserIds(userIds: number[]) {
  const chunks: number[][] = [];

  for (let i = 0; i < userIds.length; i += CHUNK_SIZE) {
    chunks.push(userIds.slice(i, i + CHUNK_SIZE));
  }

  const results = await Promise.all(
    chunks.map((ids) =>
      prisma.post.findMany({
        where: { userId: { in: ids } },
      }),
    ),
  );

  return results.flat();
}
```

Chunking turns an unbounded query into `ceil(N / CHUNK_SIZE) + 1` queries. Choose a chunk size that balances parameter limits against the number of round trips.

### Solution 4: DataLoader

Use DataLoader in GraphQL resolvers or other graph traversals to coalesce per-parent lookups into a single batch query:

```typescript
import DataLoader from 'dataloader';
import type { Post, PrismaClient } from '@prisma/client';

export function createPostLoader(prisma: PrismaClient) {
  return new DataLoader<number, Post[]>(async (userIds) => {
    const ids = [...new Set(userIds)];

    const posts = await prisma.post.findMany({
      where: { userId: { in: ids } },
    });

    const grouped = new Map<number, Post[]>(ids.map((id) => [id, []]));

    for (const post of posts) {
      grouped.get(post.userId)?.push(post);
    }

    // Return one value per input key, in the same order as the input.
    return userIds.map((id) => grouped.get(id) ?? []);
  });
}
```

Wire one loader instance into each request context. DataLoader caches results per instance, so sharing a loader across requests can leak data between users:

```typescript
import type DataLoader from 'dataloader';
import type { Post, PrismaClient } from '@prisma/client';

type Context = {
  prisma: PrismaClient;
  postLoader: DataLoader<number, Post[]>;
};

const resolvers = {
  User: {
    posts: (parent: { id: number }, _args: unknown, ctx: Context) =>
      ctx.postLoader.load(parent.id),
  },
};
```

For very large key sets, set `maxBatchSize` on the loader so each batch stays within database parameter limits. Always return an array with exactly one entry per input key; DataLoader rejects mismatched result lengths.

---

## Review Checklist

### Detection

- [ ] Prisma query event logging is enabled in development or tests
- [ ] Integration tests assert an upper bound on query count for list endpoints
- [ ] APM traces expose per-request query counts and repeated query shapes
- [ ] Alerts exist for high query counts and slow database spans

### Fixes

- [ ] Relations needed by the response use `include` or nested relation loading
- [ ] Read endpoints use `select` projection to avoid over-fetching
- [ ] Large relation sets use batched `in` queries with chunking
- [ ] No database queries are issued inside a loop over records
- [ ] `Promise.all` over per-record queries is not mistaken for batching
- [ ] GraphQL resolvers use request-scoped DataLoader instances

### Architecture

- [ ] List APIs are paginated with `take` and `cursor` to bound result size
- [ ] Collection includes are limited or paginated instead of loading entire relations
- [ ] Caching (for example Redis) is considered for frequently read relation data
- [ ] Query count is part of performance regression tests, not only latency
