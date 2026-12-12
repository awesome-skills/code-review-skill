# SQL Injection Prevention Guide

SQL injection prevention strategies for TypeScript/JavaScript applications.

> **Related**: [Security Review Guide](../security-review-guide.md) for comprehensive security checklist and decision framework.

## Contents

- [Attack Types](#attack-types)
- [Universal Prevention Strategy](#universal-prevention-strategy)
- [TypeScript/Node.js Examples](#typescriptnodejs-examples)
  - [Parameterized Queries](#parameterized-queries)
  - [Prisma](#prisma)
  - [TypeORM](#typeorm)
  - [Drizzle](#drizzle)
- [ORM Unsafe Usage Patterns](#orm-unsafe-usage-patterns)
- [Dynamic Identifiers (Table/Column Names)](#dynamic-identifiers-tablecolumn-names)
- [Detection & Testing](#detection--testing)
- [Review Checklist](#review-checklist)

## Attack Types

SQL injection (SQLi) is ranked #3 in the OWASP Top 10 (2021). Three common variants:

| Type | Description | Risk |
|------|-------------|------|
| **Classic (In-band)** | Attacker receives results directly in the HTTP response | Data exfiltration, authentication bypass |
| **Blind (Boolean/Time-based)** | Attacker infers data from response differences or timing | Slower but still viable for data extraction |
| **Out-of-band** | Attacker uses DNS/HTTP callbacks to exfiltrate data | Less common but harder to detect |

## Universal Prevention Strategy

1. **Parameterized queries** — always (the #1 defense)
2. **ORM safe usage** — understand what your ORM escapes and where raw SQL is allowed
3. **Input validation** — whitelist over blacklist
4. **Least privilege** — database user with minimal permissions
5. **WAF** — web application firewall as defense-in-depth

---

## TypeScript/Node.js Examples

### Parameterized Queries

```typescript
import { Pool } from "pg";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });

// ❌ Vulnerable: template literal interpolation
async function getUserUnsafe(userId: string) {
  const query = `SELECT id, email FROM users WHERE id = '${userId}'`;
  const result = await pool.query(query);
  return result.rows[0];
}

// ✅ Parameterized query (pg uses $1, $2, ...)
async function getUserSafe(userId: string) {
  const result = await pool.query(
    "SELECT id, email FROM users WHERE id = $1",
    [userId],
  );
  return result.rows[0];
}

// ✅ mysql2 uses positional placeholders (?)
import mysql from "mysql2/promise";

async function getUserMySql(conn: mysql.Connection, userId: string) {
  const [rows] = await conn.execute(
    "SELECT id, email FROM users WHERE id = ?",
    [userId],
  );
  return rows;
}
```

### Prisma

Prisma Client methods are parameterized by default. The main risk is raw query APIs.

```typescript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

// ✅ Safe: Prisma Client query API (parameterized)
async function findUserByEmail(email: string) {
  return prisma.user.findUnique({
    where: { email },
    select: { id: true, email: true },
  });
}

// ❌ Unsafe: $queryRawUnsafe with string interpolation
async function findUsersByRoleUnsafe(role: string) {
  return prisma.$queryRawUnsafe(
    `SELECT id, email FROM "User" WHERE role = '${role}'`,
  );
}

// ✅ Safe: $queryRaw tagged template literal parameterizes interpolated values
async function findUsersByRoleSafe(role: string) {
  return prisma.$queryRaw`
    SELECT id, email FROM "User" WHERE role = ${role}
  `;
}

// ✅ Safe: $executeRaw for writes with parameters
async function deactivateUser(userId: string) {
  return prisma.$executeRaw`
    UPDATE "User" SET "active" = false WHERE id = ${userId}
  `;
}

// ❌ Unsafe: building raw SQL strings before passing to $queryRawUnsafe
async function searchUnsafe(term: string) {
  const sql = "SELECT id, email FROM \"User\" WHERE email ILIKE '%" + term + "%'";
  return prisma.$queryRawUnsafe(sql);
}

// ✅ Safe: parameterize the value (including wildcards) instead of concatenating SQL
async function searchSafe(term: string) {
  const pattern = `%${term}%`;
  return prisma.$queryRaw`
    SELECT id, email FROM "User" WHERE email ILIKE ${pattern}
  `;
}
```

**Prisma rule**: Prefer Prisma Client methods. When raw SQL is required, use `$queryRaw` / `$executeRaw` tagged templates. Treat `$queryRawUnsafe` / `$executeRawUnsafe` as a last resort and never pass user input into the SQL string.

### TypeORM

```typescript
import { DataSource } from "typeorm";
import { User } from "./entities/User";

const dataSource = new DataSource({
  type: "postgres",
  url: process.env.DATABASE_URL,
  entities: [User],
});

// ✅ Safe: repository/query builder with bound parameters
async function findUserByIdSafe(id: string) {
  return dataSource.getRepository(User).findOneBy({ id });
}

// ✅ Safe: QueryBuilder parameters
async function findUsersByStatus(status: string) {
  return dataSource
    .getRepository(User)
    .createQueryBuilder("user")
    .where("user.status = :status", { status })
    .getMany();
}

// ❌ Unsafe: string interpolation in raw SQL
async function findUsersUnsafe(status: string) {
  return dataSource.query(
    `SELECT * FROM "user" WHERE status = '${status}'`,
  );
}

// ✅ Safe: parameterized raw query
async function findUsersSafe(status: string) {
  return dataSource.query(
    'SELECT * FROM "user" WHERE status = $1',
    [status],
  );
}
```

### Drizzle

```typescript
import { drizzle } from "drizzle-orm/node-postgres";
import { sql, eq } from "drizzle-orm";
import { users } from "./schema";

const db = drizzle(process.env.DATABASE_URL!);

// ✅ Safe: query builder with typed operators
async function findUserById(id: string) {
  return db.select().from(users).where(eq(users.id, id));
}

// ❌ Unsafe: raw SQL built from untrusted input
async function findByEmailUnsafe(email: string) {
  return db.execute(sql.raw(`SELECT * FROM users WHERE email = '${email}'`));
}

// ✅ Safe: sql tagged template parameterizes values
async function findByEmailSafe(email: string) {
  return db.execute(sql`SELECT * FROM users WHERE email = ${email}`);
}
```

**Drizzle rule**: Use the query builder or `sql` tagged templates for values. Avoid `sql.raw(...)` with untrusted input; if you must use it, only pass validated identifiers (see next section), never user-controlled values.

---

## ORM Unsafe Usage Patterns

ORMs do NOT automatically prevent SQL injection in all cases. The common failure mode is dropping into raw SQL and interpolating values.

```typescript
// ❌ Prisma: unsafe raw API with interpolation
await prisma.$queryRawUnsafe(`SELECT * FROM "User" WHERE id = '${userId}'`);

// ❌ TypeORM: raw query with interpolation
await dataSource.query(`SELECT * FROM "user" WHERE id = '${userId}'`);

// ❌ Drizzle: sql.raw with interpolation
await db.execute(sql.raw(`SELECT * FROM users WHERE id = '${userId}'`));

// ❌ Any driver: string concatenation
await pool.query("SELECT * FROM users WHERE id = '" + userId + "'");
```

**Rule**: Every ORM/driver has a raw SQL escape hatch. String interpolation in that escape hatch = SQL injection. Always use the library's parameter binding mechanism.

---

## Dynamic Identifiers (Table/Column Names)

Placeholders can only bind **values**, not table names, column names, SQL keywords, or sort direction. For dynamic identifiers, validate against a whitelist.

```typescript
const ALLOWED_SORT_COLUMNS = new Set(["id", "email", "created_at"] as const);
type SortColumn = "id" | "email" | "created_at";

const ALLOWED_DIRECTIONS = new Set(["ASC", "DESC"] as const);
type SortDirection = "ASC" | "DESC";

function assertSortColumn(value: string): SortColumn {
  if (!ALLOWED_SORT_COLUMNS.has(value as SortColumn)) {
    throw new Error(`Invalid sort column: ${value}`);
  }
  return value as SortColumn;
}

function assertSortDirection(value: string): SortDirection {
  const normalized = value.toUpperCase();
  if (!ALLOWED_DIRECTIONS.has(normalized as SortDirection)) {
    throw new Error(`Invalid sort direction: ${value}`);
  }
  return normalized as SortDirection;
}

// ✅ Whitelist identifiers, parameterize values
async function listUsers(options: {
  sortBy: string;
  direction: string;
  limit: number;
}) {
  const sortBy = assertSortColumn(options.sortBy);
  const direction = assertSortDirection(options.direction);
  const limit = Math.min(Math.max(options.limit, 1), 100);

  // Identifier is whitelisted; value is parameterized.
  const query = `SELECT id, email FROM users ORDER BY ${sortBy} ${direction} LIMIT $1`;
  const result = await pool.query(query, [limit]);
  return result.rows;
}

// ❌ Never accept identifiers directly from user input
async function listUsersUnsafe(sortBy: string) {
  return pool.query(`SELECT id, email FROM users ORDER BY ${sortBy}`);
}
```

For Prisma, prefer the query API's typed `orderBy` objects over raw SQL. For TypeORM/Drizzle, apply the same whitelist rule before composing identifiers.

---

## Detection & Testing

```bash
# Automated scanning (against a running test/staging app)
sqlmap -u "https://example.com/api/users?id=1" --batch

# Semgrep rules for Node.js/TypeScript SQL injection patterns
semgrep --config p/nodejs --config p/typescript .

# Grep for unsafe raw-query APIs and interpolation patterns
grep -rn --include='*.ts' --include='*.tsx' --include='*.js' --include='*.mjs' \
  -E '\$queryRawUnsafe|\$executeRawUnsafe|\.query\(`|sql\.raw\(' src/

# Look for SQL string interpolation (review each match)
grep -rn --include='*.ts' --include='*.tsx' --include='*.js' --include='*.mjs' \
  -E "(SELECT|INSERT|UPDATE|DELETE).*(\\\$\{|\"\\s*\\+|'\s*\\+)" src/
```

**Testing notes**:
- Run dynamic scans only against environments you own and are authorized to test.
- Treat grep/semgrep findings as review leads; confirm whether the value is user-controlled and whether a parameter binding is used.
- Add regression tests that send SQL metacharacters (`'`, `"`, `;`, `--`) and verify the query is treated as data, not SQL.

---

## Review Checklist

- [ ] All SQL queries use parameterized queries (no string interpolation or concatenation)
- [ ] ORM raw SQL methods use bound parameters, not string formatting
- [ ] Prisma uses `$queryRaw`/`$executeRaw` (tagged templates), not `$queryRawUnsafe`/`$executeRawUnsafe` with user input
- [ ] TypeORM `dataSource.query()` / `manager.query()` calls pass parameters separately
- [ ] Drizzle avoids `sql.raw()` with untrusted input; values go through `sql` templates
- [ ] Dynamic identifiers (table/column names, sort direction) are validated against a whitelist
- [ ] Database user has least privilege (no DROP/ALTER for app user)
- [ ] No SQL queries are constructed from user input without parameterization
- [ ] Static analysis (Semgrep/ESLint security rules) runs in CI
- [ ] Automated scans (e.g., sqlmap) run against staging for high-risk endpoints
