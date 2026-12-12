# Universal Code Quality Anti-Patterns

> A guide to code quality anti-patterns in TypeScript/JavaScript, covering core topics such as code reuse, leaky abstractions, parameter sprawl, nested conditionals, stringly-typed code, TOCTOU, and no-op updates. Suitable for PR reviews in TypeScript/JavaScript codebases.

## Table of Contents

- [Reuse Review](#reuse-review)
- [Parameter Sprawl](#parameter-sprawl)
- [Leaky Abstractions](#leaky-abstractions)
- [Stringly-Typed Code](#stringly-typed-code)
- [Nested Conditional Expressions](#nested-conditional-expressions)
- [Copy-Paste Variants](#copy-paste-variants)
- [No-Op Updates](#no-op-updates)
- [TOCTOU Race Conditions](#toctou-race-conditions)
- [Overly Broad Operations](#overly-broad-operations)
- [Redundant State](#redundant-state)
- [Universal Quality Review Checklist](#universal-quality-review-checklist)

---

## Reuse Review

Before accepting new code, search the existing codebase for reusable utilities.

### Search for Existing Utilities

```javascript
// ❌ Hand-rolled debounce - the project already has lodash or utils/debounce.ts
function debounce(fn, ms) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}

// ✅ Use the existing utility
import { debounce } from "@/utils/debounce";
```

**Review points:**
- Does the new function share a name or overlap in functionality with an existing utility?
- Could the inline logic be extracted into a call to an existing module?
- Check adjacent files and the shared/utils directory

---

## Parameter Sprawl

### Function Parameters Keep Growing

```typescript
// ❌ 6+ positional parameters
function renderWidget(
  title: string, width: number, height: number,
  theme: string, collapsible: boolean, icon: string
) { ... }

// ✅ Options object pattern
interface WidgetOptions {
  title: string;
  width?: number;
  height?: number;
  theme?: "light" | "dark";
  collapsible?: boolean;
  icon?: string;
}
function renderWidget(options: WidgetOptions) { ... }
```

**Review points:**
- Does the function take 4 or more parameters? Consider an options object
- Is the new parameter just a boolean flag? Consider an enum or strategy pattern
- Are there mutually exclusive parameters like `enable_x`, `disable_y`?

---

## Leaky Abstractions

### Exposing Internal Implementation Details

```typescript
// ❌ Returns the raw API response structure
async function getUser(id: string): Promise<ApiUserResponse> {
  const response = await fetch(`/api/users/${id}`);
  return response.json() as Promise<ApiUserResponse>;
}

// ✅ Returns a domain type; an adapter handles the mapping
interface UserSummary {
  displayName: string;
  avatarUrl: string;
}

async function getUserSummary(id: string): Promise<UserSummary> {
  const response = await fetch(`/api/users/${id}`);
  return adaptUser(await response.json());
}
```

**Review points:**
- Does the function's return type leak the underlying implementation (ORM, HTTP client, file format)?
- Does the function depend on the data structures of an external system?
- Does it break an existing abstraction boundary?

---

## Stringly-Typed Code

### Using Raw Strings Instead of Constants/Enums

```typescript
// ❌ Raw string event names - typos won't be caught
emitter.emit("userCreated", data);
emitter.on("usercreated", handler); // bug: typo

// ✅ Constants or branded types
const Events = {
  USER_CREATED: "userCreated",
  USER_SUSPENDED: "userSuspended",
} as const;
emitter.emit(Events.USER_CREATED, data);
```

**Review points:**
- Have strings been used where an existing enum/union type could be used?
- Are event names, action types, and status values scattered across multiple files?
- Are string comparisons case-sensitive but not validated?

---

## Nested Conditional Expressions

### Ternary Chains and Nested if/else

```typescript
// ❌ Nested ternaries
const bg = isHovered
  ? isSelected ? "blue" : "gray"
  : isSelected ? "navy" : "white";

// ✅ Lookup map
const bgMap: Record<string, string> = {
  "true-true": "blue",
  "true-false": "gray",
  "false-true": "navy",
  "false-false": "white",
};
const bg = bgMap[`${isHovered}-${isSelected}`];
```

**Review points:**
- Are ternaries nested 2 or more levels deep?
- Are if/else statements nested 3 or more levels deep?
- Can they be replaced with a lookup table, early return, or match?

---

## Copy-Paste Variants

### Nearly Duplicated Code Blocks

```typescript
// ❌ Copy-paste handler that only changes the URL
async function deletePost(id: string) {
  await fetch(`/api/posts/${id}`, { method: "DELETE" });
  router.push("/posts");
}
async function deleteComment(id: string) {
  await fetch(`/api/comments/${id}`, { method: "DELETE" });
  router.push("/comments");
}

// ✅ Parameterized
async function deleteResource(resource: string, id: string) {
  await fetch(`/api/${resource}/${id}`, { method: "DELETE" });
  router.push(`/${resource}`);
}
```

**Review points:**
- Are there 2 or more code blocks that differ only in variable names/URLs/strings?
- Can they be extracted into a parameterized shared function?
- Can a template method or strategy eliminate the variants?

---

## No-Op Updates

### Unconditional State Updates

```typescript
// ❌ Notifies on every poll, even when the data has not changed
function startStatusPolling(onStatus: (status: Status) => void): void {
  setInterval(async () => {
    const next = await fetchStatus();
    onStatus(next);
  }, 5000);
}

// ✅ Notify only when the value changes
function startStatusPolling(onStatus: (status: Status) => void): () => void {
  let previous: Status | undefined;

  const interval = setInterval(async () => {
    const next = await fetchStatus();
    if (isEqual(previous, next)) return;
    previous = next;
    onStatus(next);
  }, 5000);

  return () => clearInterval(interval);
}
```

**Review points:**
- Does the polling / interval / event handler update unconditionally?
- Does the wrapper function respect same-reference returns?
- Do database writes check whether anything actually changed?

---

## TOCTOU Race Conditions

### Time-of-Check-to-Time-of-Use

```typescript
// ❌ Check-then-act is unsafe in an async environment
if (!fileExists(path)) {
  await writeFile(path, content);
}

// ✅ Act directly + catch
try {
  await writeFile(path, content, { flag: "wx" });
} catch (error) {
  if ((error as NodeJS.ErrnoException).code === "EEXIST") {
    // handle the already-exists case
  } else {
    throw error;
  }
}
```

**Review points:**
- Can the `if exists → operate` pattern be replaced with `try operate → catch`?
- Are multi-step state changes wrapped in a transaction/lock?
- In async operations, is there an await between the check and the act?

---

## Overly Broad Operations

### Reading Too Much Data

```typescript
// ❌ Load all items, then filter
const allItems = await db.query("SELECT * FROM orders");
const pending = allItems.filter(o => o.status === "pending");

// ✅ Filter at the database layer
const pending = await db.query(
  "SELECT * FROM orders WHERE status = ?", ["pending"]
);
```

**Review points:**
- Does it read an entire collection/file only to use a small part of it?
- Can the filtering be pushed down to the database/storage layer?
- Does the API call support pagination/limit parameters?

---

## Redundant State

### State That Can Be Derived

```typescript
// ❌ Storing both fullName and firstName + lastName
interface User {
  firstName: string;
  lastName: string;
  fullName: string;  // redundant
}

// ✅ fullName is a derived value
interface User {
  firstName: string;
  lastName: string;
}
const fullName = `${user.firstName} ${user.lastName}`;
```

**Review points:**
- Are there fields that can be derived from other fields?
- Do cached values have an invalidation mechanism?
- Can the observer/effect be replaced with a direct call?

---

## Universal Quality Review Checklist

- [ ] **Reuse review**: Searched existing utilities/helpers and avoided reinventing the wheel?
- [ ] **Parameter count**: Functions take 3 or fewer parameters? If more, use an options object?
- [ ] **Abstraction boundary**: Return types don't leak internal implementation details (ORM, HTTP client, file format)?
- [ ] **Type safety**: No magic strings where an existing enum/constant/union type could be used?
- [ ] **Conditional depth**: Ternaries nested 1 level or less? if/else nested 2 levels or less?
- [ ] **DRY**: No copy-paste-with-variation (2 or more near-identical code blocks)?
- [ ] **No-op protection**: polling / interval / event handler has a change-detection guard?
- [ ] **TOCTOU**: `if exists → operate` replaced with `try operate → catch`?
- [ ] **Data precision**: Doesn't read an entire collection/file just to get a subset?
- [ ] **Redundant state**: No stored fields that can be derived from other fields?
