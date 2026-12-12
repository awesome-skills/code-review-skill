# Error Handling Principles

> Cross-cutting guide for TypeScript/JavaScript code reviews. Covers core principles, common anti-patterns, error hierarchy design, logging, and a review checklist.

## Table of Contents

- [Core Principles](#core-principles)
- [Anti-Patterns](#anti-patterns)
- [Error Hierarchy](#error-hierarchy)
- [Logging Best Practices](#logging-best-practices)
- [Complete TypeScript Example](#complete-typescript-example)
- [Review Checklist](#review-checklist)

---

## Core Principles

### 1. Do not swallow errors

Every error must be handled: propagate it, log it, or convert it into a more meaningful error. Never ignore it silently.

```ts
async function loadUser(id: string): Promise<User> {
  try {
    return await userRepo.findById(id);
  } catch (err) {
    // Do one of the following:
    // 1. Propagate (with context)
    // 2. Log and return a safe fallback (only when degradation is intentional)
    // 3. Crash/fail fast (when continuing is unsafe)
    throw new UserLookupError(`failed to load user ${id}`, { cause: err });
  }
}
```

If you intentionally degrade, make it visible in logs/metrics and return a clearly safe default.

### 2. Add context

Error messages should include the operation and key identifiers so the failure can be diagnosed without reading the full call chain.

```ts
// Bad: no context
throw new Error("failed");

// Good: operation + identifiers + boundary detail
throw new Error(`failed to charge order ${orderId} via ${gateway}: request timed out after ${timeoutMs}ms`);
```

Include context that is useful for debugging (IDs, operation name, limits/timeouts). Do not include secrets or sensitive personal data.

### 3. Use specific error types

Use error classes (or discriminated error objects) to distinguish failure causes so callers can handle them precisely.

```ts
class OrderNotFoundError extends Error {
  constructor(public readonly orderId: string) {
    super(`order ${orderId} was not found`);
    this.name = "OrderNotFoundError";
  }
}

class PaymentTimeoutError extends Error {
  constructor(
    public readonly gateway: string,
    public readonly timeoutMs: number,
    options?: { cause?: unknown },
  ) {
    super(`${gateway} payment timed out after ${timeoutMs}ms`, options);
    this.name = "PaymentTimeoutError";
  }
}
```

Specific types enable precise handling (retry on timeout, return 404 on not found, etc.) instead of string matching.

### 4. Fail fast

Validate preconditions before doing expensive or irreversible work. Failing early avoids partial side effects and confusing downstream errors.

```ts
function createInvoice(input: { customerId: string; amountCents: number }): Invoice {
  if (!input.customerId) {
    throw new ValidationError("customerId is required");
  }
  if (!Number.isInteger(input.amountCents) || input.amountCents <= 0) {
    throw new ValidationError(`amountCents must be a positive integer, got ${input.amountCents}`);
  }

  // Only start work after inputs are known to be valid.
  return invoiceService.create(input);
}
```

### 5. Handle an error once

Avoid handling the same error at multiple layers (log, then rethrow, then wrap again, then log again). Pick a boundary: low-level code adds context and propagates; a top-level boundary logs and maps the error to a response/exit code.

```ts
// Bad: duplicate handling (logs and rethrows at every layer)
async function getOrder(id: string) {
  try {
    return await repo.get(id);
  } catch (err) {
    console.error("getOrder failed", err);
    throw err;
  }
}

// Good: add context at the boundary where it is known, log once at the top level
async function getOrder(id: string) {
  try {
    return await repo.get(id);
  } catch (err) {
    throw new OrderLookupError(`failed to fetch order ${id}`, { cause: err });
  }
}
```

---

## Anti-Patterns

### Empty or over-broad catch

An empty `catch` hides failures. An over-broad `catch` that treats every error the same can mask bugs, swallow programmer errors, and make recovery logic wrong.

```ts
// Bad: swallowed error
try {
  await saveDraft(input);
} catch {
  // ignored
}

// Bad: over-broad catch with generic fallback
try {
  return await fetchUser(id);
} catch (err) {
  return null; // hides network errors, bugs, and "not found" alike
}

// Good: handle specific cases, propagate the rest
try {
  return await fetchUser(id);
} catch (err) {
  if (err instanceof UserNotFoundError) {
    return null; // intentional, explicit fallback
  }
  throw new UserLookupError(`failed to fetch user ${id}`, { cause: err });
}
```

### Losing the original error

When translating errors, preserve the original error as `cause` so stack traces and root causes are not lost.

```ts
// Bad: original error is lost
try {
  await paymentGateway.charge(request);
} catch (err) {
  throw new Error("payment failed");
}

// Good: preserve the cause
try {
  await paymentGateway.charge(request);
} catch (err) {
  throw new PaymentError(`payment failed for order ${request.orderId}`, {
    cause: err,
  });
}
```

Also preserve useful properties when normalizing unknown values:

```ts
function toError(value: unknown): Error {
  if (value instanceof Error) return value;
  return new Error(`non-error thrown: ${String(value)}`);
}
```

### Using exceptions for control flow

Exceptions are for exceptional conditions. Using them for normal branching makes code slower, harder to read, and easy to misuse.

```ts
// Bad: exception used for expected branch
async function getConfig(path: string): Promise<Config> {
  try {
    return await readConfig(path);
  } catch {
    return defaultConfig();
  }
}

// Good: explicit check for an expected condition
async function getConfig(path: string): Promise<Config> {
  if (!(await fileExists(path))) {
    return defaultConfig();
  }
  return readConfig(path);
}
```

If a missing file is truly unexpected in a given context, then throwing is appropriate; the point is to match the mechanism to the semantics.

### Floating promises

In JavaScript/TypeScript, forgetting to `await` (or otherwise handle) a Promise causes work to run in the background unintentionally. Errors may become unhandled rejections and the caller cannot observe completion.

```ts
// Bad: floating promise (caller thinks save completed, errors are detached)
function handleRequest(req: Request) {
  saveAuditLog(req); // missing await / void handling
  return { ok: true };
}

// Good: await the work
async function handleRequest(req: Request) {
  await saveAuditLog(req);
  return { ok: true };
}

// Good: intentionally fire-and-forget with explicit handling
function handleRequest(req: Request) {
  void saveAuditLog(req).catch((err) => {
    logger.error({ err, requestId: req.id }, "audit log write failed");
  });
  return { ok: true };
}
```

Make fire-and-forget rare and explicit. It should include error handling and a reason (for example, non-critical telemetry).

---

## Error Hierarchy

A small, explicit hierarchy helps boundaries decide what to do with failures.

### Three-layer model

```
+-----------------------------------------------------+
| Application errors                                  |
|   - AppError / DomainError                          |
|   - Mapped at the top-level boundary (HTTP/CLI/job) |
+-----------------------------------------------------+
| Module/domain errors                                |
|   - PaymentError, AuthError, ValidationError        |
|   - Raised by business modules with domain context   |
+-----------------------------------------------------+
| Infrastructure errors                               |
|   - DatabaseError, NetworkError, TimeoutError       |
|   - Raised by adapters; translated at module edges   |
+-----------------------------------------------------+
```

### Design rules

1. Define a base application error class for domain-level failures.
2. Convert infrastructure failures into domain/module errors at boundaries, adding context.
3. Keep debugging context on the error (operation, IDs, safe metadata), not just in the message.
4. Preserve the original error with `cause`.
5. Map known errors to stable responses/codes at the outermost boundary; let unknown errors surface as internal failures.

### Example hierarchy (TypeScript)

```ts
export class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    options?: { cause?: unknown },
  ) {
    super(message, options);
    this.name = new.target.name;
  }
}

export class ValidationError extends AppError {
  constructor(message: string, options?: { cause?: unknown }) {
    super(message, "VALIDATION_ERROR", options);
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string, id: string, options?: { cause?: unknown }) {
    super(`${resource} ${id} was not found`, "NOT_FOUND", options);
  }
}

export class InfrastructureError extends AppError {
  constructor(message: string, options?: { cause?: unknown }) {
    super(message, "INFRASTRUCTURE_ERROR", options);
  }
}

export class PaymentError extends AppError {
  constructor(
    message: string,
    public readonly orderId: string,
    options?: { cause?: unknown },
  ) {
    super(message, "PAYMENT_ERROR", options);
  }
}
```

---

## Logging Best Practices

### Choose levels deliberately

| Level | When to use | Example |
|------|-------------|---------|
| **error** | An operation failed and needs attention or changes the outcome | payment charge failed, data could not be persisted |
| **warn** | Unexpected condition that was handled or can recover | retry succeeded, fallback cache used |
| **info** | Normal significant business/system events | service started, order created |
| **debug** | Diagnostic detail useful during development/troubleshooting | query parameters, branch decisions |

Log the same failure once, at the boundary that has enough context to be actionable.

### Use structured logs

Prefer structured fields over string interpolation so logs can be searched and aggregated.

```ts
// Bad: unstructured, hard to query
logger.error(`payment failed for ${orderId} on ${gateway}: ${String(err)}`);

// Good: structured context + error object
logger.error(
  {
    err,
    operation: "chargePayment",
    orderId,
    gateway,
    durationMs,
  },
  "payment charge failed",
);
```

Include identifiers (request/job/order ID), operation name, and safe metadata. Keep messages stable; put variable data in fields.

### Log safely

- Do not log secrets: passwords, tokens, API keys, session cookies, private keys.
- Do not log sensitive personal data unnecessarily; redact or hash when needed.
- Be careful with request/response bodies; log selected fields, not raw payloads by default.
- Guard against log injection by treating user input as data (structured logging helps).
- Do not log-and-throw the same error repeatedly up the stack.

---

## Complete TypeScript Example

The example below shows validation, specific error types, `cause` preservation, a single logging boundary, and safe handling of fire-and-forget work.

```ts
export class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    options?: { cause?: unknown },
  ) {
    super(message, options);
    this.name = new.target.name;
  }
}

export class ValidationError extends AppError {
  constructor(message: string) {
    super(message, "VALIDATION_ERROR");
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string, id: string) {
    super(`${resource} ${id} was not found`, "NOT_FOUND");
  }
}

export class PaymentError extends AppError {
  constructor(message: string, options?: { cause?: unknown }) {
    super(message, "PAYMENT_ERROR", options);
  }
}

type Order = { id: string; userId: string; amountCents: number; status: "pending" | "paid" };
type Receipt = { chargeId: string; orderId: string };

interface OrderRepo {
  findById(id: string): Promise<Order | null>;
  markPaid(id: string, chargeId: string): Promise<void>;
}

interface PaymentGateway {
  charge(input: { orderId: string; amountCents: number; signal: AbortSignal }): Promise<{ id: string }>;
}

interface Logger {
  info(obj: Record<string, unknown>, msg: string): void;
  error(obj: Record<string, unknown>, msg: string): void;
}

function toError(value: unknown): Error {
  return value instanceof Error ? value : new Error(`non-error thrown: ${String(value)}`);
}

export async function chargeOrder(
  orderId: string,
  deps: { orders: OrderRepo; gateway: PaymentGateway; logger: Logger; signal?: AbortSignal },
): Promise<Receipt> {
  if (!orderId) {
    throw new ValidationError("orderId is required");
  }

  const order = await deps.orders.findById(orderId);
  if (!order) {
    throw new NotFoundError("order", orderId);
  }
  if (order.status !== "pending") {
    throw new ValidationError(`order ${orderId} is not payable in status ${order.status}`);
  }

  const signal = deps.signal ?? AbortSignal.timeout(5000);

  try {
    const charge = await deps.gateway.charge({
      orderId: order.id,
      amountCents: order.amountCents,
      signal,
    });

    await deps.orders.markPaid(order.id, charge.id);
    return { chargeId: charge.id, orderId: order.id };
  } catch (err) {
    const cause = toError(err);
    // Add domain context and preserve the original error.
    throw new PaymentError(`failed to charge order ${orderId}`, { cause });
  }
}

// Top-level boundary: logs once and maps errors to a caller-facing result.
export async function handleChargeRequest(
  orderId: string,
  deps: { orders: OrderRepo; gateway: PaymentGateway; logger: Logger },
): Promise<{ status: number; body: Record<string, unknown> }> {
  try {
    const receipt = await chargeOrder(orderId, deps);
    deps.logger.info({ orderId, chargeId: receipt.chargeId }, "order charged");
    return { status: 200, body: receipt };
  } catch (err) {
    const error = toError(err);

    if (error instanceof ValidationError) {
      return { status: 400, body: { error: error.code, message: error.message } };
    }
    if (error instanceof NotFoundError) {
      return { status: 404, body: { error: error.code, message: error.message } };
    }

    // Unknown or infrastructure/domain failure: log once with context, return safe message.
    deps.logger.error({ err: error, orderId, operation: "handleChargeRequest" }, "charge request failed");
    return { status: 500, body: { error: "INTERNAL_ERROR", message: "request failed" } };
  }
}
```

---

## Review Checklist

### Core
- [ ] No empty `catch` blocks and no silently ignored errors.
- [ ] Error messages include operation and key identifiers (without secrets).
- [ ] Specific error types/classes are used instead of generic `Error` for domain cases.
- [ ] Original errors are preserved with `cause` when wrapping or translating.
- [ ] Preconditions are validated before expensive or irreversible work (fail fast).

### Handling and flow
- [ ] Each error is handled once (no repeated log-and-throw up the stack).
- [ ] `catch` blocks are narrow and handle only cases with a defined recovery/mapping.
- [ ] Exceptions are not used for normal control flow.
- [ ] Promises are awaited, returned, or explicitly handled (no floating promises).
- [ ] Fire-and-forget tasks have explicit error handling and are used only when safe.

### Boundaries and logging
- [ ] A clear error hierarchy exists (application/module/infrastructure or equivalent).
- [ ] Infrastructure errors are translated at module boundaries with added context.
- [ ] Top-level boundaries map known errors to stable responses/exit codes.
- [ ] Logs are structured and include actionable context (operation, IDs, duration).
- [ ] Logs do not contain secrets or unnecessary sensitive data.
- [ ] Log levels are appropriate (`error` for failures, `warn` for recoverable anomalies).
