# TypeScript/JavaScript Code Review Guide

> A TypeScript code review guide covering the type system, generics, conditional types, strict mode, async/await patterns, and other core topics.

## Table of Contents

- [Type Safety Basics](#type-safety-basics)
- [Generic Patterns](#generic-patterns)
- [Advanced Types](#advanced-types)
- [Strict Mode Configuration](#strict-mode-configuration)
- [Async Handling](#async-handling)
- [Immutability](#immutability)
- [ESLint Rules](#eslint-rules)
- [Testing](#testing)
- [Module Resolution](#module-resolution)
- [TS 4.9+ / 5.x Features](#ts-49--5x-features)
- [Review Checklist](#review-checklist)

---

## Type Safety Basics

### Avoid `any`

```typescript
// Bad: using any defeats type safety
function processData(data: any) {
  return data.value; // No type checking; may crash at runtime
}

// Good: use proper types
interface DataPayload {
  value: string;
}
function processData(data: DataPayload) {
  return data.value;
}

// Good: use unknown for unknown input and narrow with type guards
function processUnknown(data: unknown) {
  if (typeof data === 'object' && data !== null && 'value' in data) {
    return (data as { value: string }).value;
  }
  throw new Error('Invalid data');
}
```

### Type Narrowing

```typescript
// Bad: unsafe type assertion
function getLength(value: string | string[]) {
  return (value as string[]).length; // Breaks when value is a string
}

// Good: use a type guard
function getLength(value: string | string[]): number {
  if (Array.isArray(value)) {
    return value.length;
  }
  return value.length;
}

// Good: use the in operator
interface Dog { bark(): void }
interface Cat { meow(): void }

function speak(animal: Dog | Cat) {
  if ('bark' in animal) {
    animal.bark();
  } else {
    animal.meow();
  }
}
```

### Literal Types and `as const`

```typescript
// Bad: type is too wide
const config = {
  endpoint: '/api',
  method: 'GET' // Type is string
};

// Good: use as const to preserve literal types
const config = {
  endpoint: '/api',
  method: 'GET'
} as const; // method type is 'GET'

// Good: use with function parameters
function request(method: 'GET' | 'POST', url: string) { /* ... */ }
request(config.method, config.endpoint); // Correct
```

---

## Generic Patterns

### Basic Generics

```typescript
// Bad: duplicated code
function getFirstString(arr: string[]): string | undefined {
  return arr[0];
}
function getFirstNumber(arr: number[]): number | undefined {
  return arr[0];
}

// Good: use a generic
function getFirst<T>(arr: T[]): T | undefined {
  return arr[0];
}
```

### Generic Constraints

```typescript
// Bad: unconstrained generic cannot access properties
function getProperty<T>(obj: T, key: string) {
  return obj[key]; // Error: cannot index type T
}

// Good: constrain with keyof
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: 'Alice', age: 30 };
getProperty(user, 'name');  // Return type is string
getProperty(user, 'age');   // Return type is number
getProperty(user, 'foo');   // Error: 'foo' is not in keyof user
```

### Generic Defaults

```typescript
// Good: provide a sensible default type
interface ApiResponse<T = unknown> {
  data: T;
  status: number;
  message: string;
}

// Can omit the generic argument
const response: ApiResponse = { data: null, status: 200, message: 'OK' };
// Or specify it explicitly
const userResponse: ApiResponse<User> = { data: { id: 1, name: 'Alice', email: 'a@example.com' }, status: 200, message: 'OK' };
```

### Common Built-in Utility Types

```typescript
// Good: use built-in utility types
interface User {
  id: number;
  name: string;
  email: string;
}

type PartialUser = Partial<User>;         // All properties optional
type RequiredUser = Required<User>;       // All properties required
type ReadonlyUser = Readonly<User>;       // All properties readonly
type UserKeys = keyof User;               // 'id' | 'name' | 'email'
type NameOnly = Pick<User, 'name'>;       // { name: string }
type WithoutId = Omit<User, 'id'>;        // { name: string; email: string }
type UserRecord = Record<string, User>;   // { [key: string]: User }
```

---

## Advanced Types

### Conditional Types

```typescript
// Good: return different types based on the input type
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;  // false

// Good: extract an array element type
type ElementType<T> = T extends (infer U)[] ? U : never;

type Elem = ElementType<string[]>;  // string

// Good: extract a function return type (built-in ReturnType)
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
```

### Mapped Types

```typescript
// Good: transform all properties of an object type
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

interface User {
  name: string;
  age: number;
}

type NullableUser = Nullable<User>;
// { name: string | null; age: number | null }

// Good: add a getter prefix
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number }
```

### Template Literal Types

```typescript
// Good: type-safe event names
type EventName = 'click' | 'focus' | 'blur';
type HandlerName = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'

// Good: API route type
type ApiRoute = `/api/${string}`;
const route: ApiRoute = '/api/users';  // OK
const badRoute: ApiRoute = '/users';   // Error
```

### Discriminated Unions

```typescript
// Good: use a discriminant property for type-safe narrowing
type Result<T, E> =
  | { success: true; data: T }
  | { success: false; error: E };

function handleResult(result: Result<User, Error>) {
  if (result.success) {
    console.log(result.data.name); // TypeScript knows data exists
  } else {
    console.log(result.error.message); // TypeScript knows error exists
  }
}

// Good: Redux-style action pattern
type Action =
  | { type: 'INCREMENT'; payload: number }
  | { type: 'DECREMENT'; payload: number }
  | { type: 'RESET' };

function reducer(state: number, action: Action): number {
  switch (action.type) {
    case 'INCREMENT':
      return state + action.payload; // payload type is known
    case 'DECREMENT':
      return state - action.payload;
    case 'RESET':
      return 0; // No payload in this branch
  }
}
```

---

## Strict Mode Configuration

### Recommended `tsconfig.json`

```json
{
  "compilerOptions": {
    // Required strict options
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true,

    // Additional recommended options
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

### Impact of `noUncheckedIndexedAccess`

```typescript
// tsconfig: "noUncheckedIndexedAccess": true

const arr = [1, 2, 3];
const first = arr[0]; // Type is number | undefined

// Bad: using it directly may fail
console.log(first.toFixed(2)); // Error: possibly undefined

// Good: check first
if (first !== undefined) {
  console.log(first.toFixed(2));
}

// Good: or use a non-null assertion when you are certain
console.log(arr[0]!.toFixed(2));
```

---

## Async Handling

### Promise Error Handling

```typescript
// Bad: async errors are not handled
async function fetchUser(id: string) {
  const response = await fetch(`/api/users/${id}`);
  return response.json(); // Network/HTTP errors are not handled
}

// Good: handle errors properly
async function fetchUser(id: string): Promise<User> {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    return await response.json();
  } catch (error) {
    if (error instanceof Error) {
      throw new Error(`Failed to fetch user: ${error.message}`);
    }
    throw error;
  }
}
```

### `Promise.all` vs `Promise.allSettled`

```typescript
// Bad: Promise.all fails the whole batch when one item fails
async function fetchAllUsers(ids: string[]) {
  const users = await Promise.all(ids.map(fetchUser));
  return users; // One failure rejects the entire operation
}

// Good: Promise.allSettled collects all outcomes
async function fetchAllUsers(ids: string[]) {
  const results = await Promise.allSettled(ids.map(fetchUser));

  const users: User[] = [];
  const errors: Error[] = [];

  for (const result of results) {
    if (result.status === 'fulfilled') {
      users.push(result.value);
    } else {
      errors.push(result.reason);
    }
  }

  return { users, errors };
}
```

### Race Condition Handling

```typescript
// Bad: an older request may resolve after a newer one
let latestResults: SearchResult[] = [];

async function search(query: string): Promise<void> {
  const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
  latestResults = await response.json(); // stale response may overwrite newer results
}

// Good: cancel the previous request when a new one starts
let currentController: AbortController | undefined;

async function search(query: string): Promise<void> {
  currentController?.abort();
  const controller = new AbortController();
  currentController = controller;

  try {
    const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    latestResults = await response.json();
  } catch (error) {
    if ((error as Error).name !== 'AbortError') throw error;
  }
}
```

---

## Immutability

### `Readonly` and `ReadonlyArray`

```typescript
// Bad: a mutable parameter may be modified by accident
function processUsers(users: User[]) {
  users.sort((a, b) => a.name.localeCompare(b.name)); // Mutates the original array
  return users;
}

// Good: use readonly to prevent mutation
function processUsers(users: readonly User[]): User[] {
  return [...users].sort((a, b) => a.name.localeCompare(b.name));
}

// Good: deep readonly
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};
```

### Immutable Function Parameters

```typescript
// Good: use as const and readonly to protect data
function createConfig<T extends readonly string[]>(routes: T) {
  return routes;
}

const routes = createConfig(['home', 'about', 'contact'] as const);
// Type is readonly ['home', 'about', 'contact']
```

---

## ESLint Rules

### Recommended `@typescript-eslint` Rules

```javascript
// eslint.config.js (flat config, typescript-eslint v8)
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  eslint.configs.recommended,
  // Type-aware rule set (replaces the old recommended-requiring-type-checking)
  tseslint.configs.recommendedTypeChecked,
  tseslint.configs.strictTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        // Let type-aware rules locate the relevant tsconfig automatically
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      // Type safety
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unsafe-assignment': 'error',
      '@typescript-eslint/no-unsafe-member-access': 'error',
      '@typescript-eslint/no-unsafe-call': 'error',
      '@typescript-eslint/no-unsafe-return': 'error',

      // Best practices
      '@typescript-eslint/explicit-function-return-type': 'warn',
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/await-thenable': 'error',
      '@typescript-eslint/no-misused-promises': 'error',

      // Code style
      '@typescript-eslint/consistent-type-imports': 'error',
      '@typescript-eslint/prefer-nullish-coalescing': 'error',
      '@typescript-eslint/prefer-optional-chain': 'error',
    },
  },
);
```

### Common ESLint Fixes

```typescript
// Bad: no-floating-promises - promises must be handled
async function save() { /* ... */ }
save(); // Error: unhandled promise

// Good: handle explicitly
await save();
// Or
save().catch(console.error);
// Or explicitly ignore
void save();

// Bad: no-misused-promises - do not pass an async callback where a sync one is expected
const items = [1, 2, 3];
items.forEach(async (item) => { // Error
  await processItem(item);
});

// Good: use for...of
for (const item of items) {
  await processItem(item);
}
// Or Promise.all
await Promise.all(items.map(processItem));
```

---

## Testing

### Choosing Between Vitest and Jest

```typescript
// Good: prefer Vitest for new projects (Vite ecosystem integration, native ESM support)
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['src/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
    },
  },
});

// Good: keep Jest for existing projects, but be aware of configuration differences
// jest.config.ts
import type { Config } from 'jest';

const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
};
export default config;
```

### Type Testing (`tsd` / `expect-type`)

```typescript
// Good: use expect-type to verify type inference
import { expectTypeOf } from 'vitest';

function getFirst<T>(arr: T[]): T | undefined {
  return arr[0];
}

it('should infer correct return type', () => {
  const result = getFirst([1, 2, 3]);
  expectTypeOf(result).toEqualTypeOf<number | undefined>();
});

// Good: verify function signatures
const fn = (a: string, b: number) => a.repeat(b);
expectTypeOf(fn).parameters.toEqualTypeOf<[string, number]>();
expectTypeOf(fn).returns.toBeString();

// Bad example (compile-time): type mismatch should be caught
const result = getFirst(['a', 'b']);
// @ts-expect-error: type mismatch
expectTypeOf(result).toEqualTypeOf<number>();
```

### Snapshot Testing Best Practices

```typescript
// Good: snapshots fit stable output structures, config objects, and error messages
it('should match serialized config', () => {
  const config = createAppConfig();
  expect(config).toMatchSnapshot();
});

// Bad: avoid large objects, dynamic data, and random values
it('should not snapshot large payloads', () => {
  const hugePayload = { users: generateRandomUsers(1000) };
  // Large snapshots are hard to review and hide intent during changes
});

// Good: use inline snapshots for small fragments
it('should generate correct error message', () => {
  expect(formatError('INVALID_INPUT')).toMatchInlineSnapshot(
    `"Error: Invalid input provided"`
  );
});

// Good: use property matchers for dynamic values
it('should match user with generated id', () => {
  expect(createUser('Alice')).toMatchSnapshot({
    id: expect.any(String),
    createdAt: expect.any(Date),
  });
});
```

### Mocking Strategies

```typescript
// Good: Vitest hoists vi.mock automatically
import { vi, describe, it, expect } from 'vitest';

vi.mock('./api', () => ({
  fetchUser: vi.fn().mockResolvedValue({ id: 1, name: 'Alice' }),
}));

it('should display user', async () => {
  const { fetchUser } = await import('./api');
  const user = await fetchUser('1');
  expect(user.name).toBe('Alice');
});

// Good: Jest hoists jest.mock automatically as well
jest.mock('./database', () => ({
  query: jest.fn().mockResolvedValue([{ id: 1 }]),
}));

// Bad: avoid partial mocks - they often test the mock, not real behavior
jest.mock('./utils', () => ({
  ...jest.requireActual('./utils'),
  calculateTotal: jest.fn(), // Other functions are real, this one is fake
}));
```

### Testing Utilities

```typescript
// Good: test observable behavior through the public API
import { expect, it, vi } from 'vitest';
import { submitLogin } from './login';

it('submits the login form with the entered email', async () => {
  const onSuccess = vi.fn();

  await submitLogin(
    { email: 'alice@example.com', password: 'secret' },
    { onSuccess },
  );

  expect(onSuccess).toHaveBeenCalledWith({ email: 'alice@example.com' });
});

// Good: use MSW (Mock Service Worker) for API mocking
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'Alice' });
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## Module Resolution

### ESM vs CJS Differences and Pitfalls

```typescript
// Bad: CJS style is not available in ESM
// package.json: "type": "module"
const fs = require('fs');           // Error: require is not defined
module.exports = { foo: 'bar' };    // Error: module is not defined

// Good: correct ESM syntax
import fs from 'node:fs';
export const foo = 'bar';

// Good: get __dirname in ESM
import { fileURLToPath } from 'node:url';
import { dirname } from 'node:path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

// Bad: dynamic require in ESM
const moduleName = 'lodash';
const _ = require(moduleName); // Error

// Good: dynamic import in ESM
const _ = await import(moduleName);
```

### `tsconfig` Paths and Path Aliases

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@utils/*": ["./src/utils/*"]
    }
  }
}
```

```typescript
// Before aliases
import { Button } from '../../components/ui/Button';
import { formatDate } from '../../../utils/date';

// Good: aliases are clearer and less fragile when files move
import { Button } from '@components/ui/Button';
import { formatDate } from '@utils/date';
```

```typescript
// Note: tsconfig paths only affect TypeScript resolution, not runtime resolution.
// You also need alias support in your bundler (Vite, webpack) or runtime tool (tsx).

// vite.config.ts
import { resolve } from 'node:path';

export default defineConfig({
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
    },
  },
});

// Note: when publishing an npm package, tsconfig paths are not resolved automatically.
// Use tsc-alias or tsconfig-paths during build/publish.
```

### `package.json` `exports` Field

```json
// package.json
{
  "name": "my-library",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    },
    "./utils": {
      "import": "./dist/utils.mjs",
      "require": "./dist/utils.cjs",
      "types": "./dist/utils.d.ts"
    },
    "./*": "./dist/*"
  }
}
```

```typescript
// Good: consumer usage
import { foo } from 'my-library';        // Resolves to the "." export
import { bar } from 'my-library/utils';   // Resolves to the "./utils" export

// Bad: paths without an exports mapping are not accessible
import { secret } from 'my-library/internal'; // Error
```

### Dynamic `import()` and Code Splitting

```typescript
// Good: conditionally load a module
async function loadChartLibrary() {
  if (typeof window === 'undefined') return null; // Skip during SSR
  const { Chart } = await import('chart.js');
  return Chart;
}

// Good: lazy-load a feature module by route key (framework-agnostic)
type Route = 'home' | 'admin' | 'reports';

const routeLoaders: Record<Route, () => Promise<unknown>> = {
  home: () => import('./pages/home'),
  admin: () => import('./pages/admin'),
  reports: () => import('./pages/reports'),
};

async function loadRouteModule(route: Route): Promise<unknown> {
  return routeLoaders[route]();
}

// Good: preload before navigation or user interaction
function preloadRoute(route: Route): void {
  void routeLoaders[route]();
}

// Good: dynamic import with a safe fallback
async function loadFormatter(): Promise<(value: number) => string> {
  try {
    const mod = await import('./formatters/number');
    return mod.formatNumber;
  } catch {
    return (value: number) => String(value);
  }
}
```

---

## TS 4.9+ / 5.x Features

### `satisfies` Keyword (TS 4.9+)

```typescript
// Bad: without satisfies, the type becomes too wide
const palette = {
  red: '#ff0000',
  green: '#00ff00',
  blue: '#0000ff',
};
// palette.red is typed as string, losing the precise '#ff0000' literal

// Good: satisfies preserves literal types while validating the structure
const palette = {
  red: '#ff0000',
  green: '#00ff00',
  blue: '#0000ff',
} satisfies Record<string, `#${string}`>;

// palette.red is typed as '#ff0000' (not string)
// New properties are still validated against the required format
```

```typescript
// Good: use satisfies to validate an object against an interface
interface UserConfig {
  theme: 'light' | 'dark';
  locale: string;
}

const config = {
  theme: 'dark',
  locale: 'en-US',
} satisfies UserConfig;
// config.theme is typed as 'dark' (not 'light' | 'dark')
// All properties are still checked against UserConfig
```

### `const` Type Parameters (TS 5.0+)

```typescript
// Before: required an as const assertion
function getRoutes<T extends readonly string[]>(routes: T) {
  return routes;
}
const routes = getRoutes(['home', 'about'] as const);

// Good: TS 5.0+ const type parameters
function getRoutes<const T extends readonly string[]>(routes: T) {
  return routes;
}
const routes = getRoutes(['home', 'about']);
// routes is typed as readonly ['home', 'about']
```

```typescript
// Good: real-world type-safe config object
declare function createConfig<const T extends Record<string, unknown>>(
  config: T
): T;

const config = createConfig({
  api: { url: 'https://api.example.com', version: 2 },
  features: { newDashboard: true },
});
// config.api.url is typed as 'https://api.example.com' (literal)
```

### Decorators (Stage 3 Decorators, TS 5.0+)

```typescript
// Good: Stage 3 decorators (TS 5.0+, no experimentalDecorators required)
function logged<This, Args extends unknown[], Return>(
  target: (this: This, ...args: Args) => Return,
  context: ClassMethodDecoratorContext
) {
  return function (this: This, ...args: Args): Return {
    console.log(`Calling ${String(context.name)} with`, args);
    return target.apply(this, args);
  };
}

class Calculator {
  @logged
  add(a: number, b: number): number {
    return a + b;
  }
}

// Output: Calling add with [1, 2]
new Calculator().add(1, 2);
```

```typescript
// Note: Stage 3 decorators are different from legacy experimentalDecorators.
// Legacy: required "experimentalDecorators": true in tsconfig
// New (TS 5.0+): supported by default, no extra config required

// Bad/legacy: old decorator signature (still supported, but legacy)
function deprecated<T extends { new (...args: any[]): {} }>(constructor: T) {
  return class extends constructor { /* ... */ };
}

// Good: new decorators receive a typed context
function sealed<T extends { new (...args: any[]): {} }>(
  target: T,
  context: ClassDecoratorContext
) {
  // context.kind === 'class'
}
```

### `using` Declarations (Explicit Resource Management, TS 5.2+)

```typescript
// Good: implement automatic cleanup with Symbol.dispose
class TempFile implements Disposable {
  private path: string;

  constructor() {
    this.path = `/tmp/file-${Date.now()}`;
  }

  write(data: string) { /* ... */ }

  [Symbol.dispose]() {
    // Automatic cleanup regardless of how the scope exits (normal/exception)
    fs.unlinkSync(this.path);
    console.log(`Cleaned up: ${this.path}`);
  }
}

function processFile() {
  using file = new TempFile(); // using declaration
  file.write('data');
  // file[Symbol.dispose]() is called automatically at scope exit
}
```

```typescript
// Good: AsyncDisposable for async resources (TS 5.2+)
class DatabaseConnection implements AsyncDisposable {
  private db: unknown;

  async connect() {
    this.db = { /* connect to database */ };
  }

  async [Symbol.asyncDispose]() {
    // Close the connection asynchronously
    await Promise.resolve();
  }
}

async function query() {
  await using conn = new DatabaseConnection(); // await using
  await conn.connect();
  // conn[Symbol.asyncDispose]() is awaited automatically at scope exit
}
```

### Enum Improvements (TS 5.0+)

```typescript
// Good: all enums are union enums in TS 5.0+
enum Color {
  Red = 'RED',
  Green = 'GREEN',
}

// Before: enum behavior was inconsistent when used as a type
// Now: Color behaves as a union of its literal members
const color: Color = Color.Red; // Better type inference for enum-typed values
```

---

## Review Checklist

### Type System
- [ ] No `any` usage (use `unknown` plus type guards instead)
- [ ] Interfaces and type definitions are complete and meaningfully named
- [ ] Generics are used to improve reuse
- [ ] Union types are narrowed correctly
- [ ] Built-in utility types are used where appropriate (`Partial`, `Pick`, `Omit`, etc.)

### Generics
- [ ] Generic parameters have appropriate constraints (`extends`)
- [ ] Generic parameters have sensible defaults where useful
- [ ] Avoid over-generic abstractions (KISS principle)

### Strict Mode
- [ ] `tsconfig.json` enables `strict: true`
- [ ] `noUncheckedIndexedAccess` is enabled
- [ ] No `@ts-ignore` (use `@ts-expect-error` instead)

### Async Code
- [ ] `async` functions have error handling
- [ ] Promise rejections are handled correctly
- [ ] No floating promises (unhandled promises)
- [ ] Concurrent requests use `Promise.all` or `Promise.allSettled`
- [ ] Race conditions are handled with `AbortController`

### Immutability
- [ ] Function parameters are not mutated directly
- [ ] New objects/arrays are created with spread or non-mutating methods
- [ ] `readonly` is considered where it adds safety

### ESLint
- [ ] `@typescript-eslint` recommended/type-checked rules are enabled
- [ ] No ESLint warnings or errors
- [ ] `consistent-type-imports` is used
