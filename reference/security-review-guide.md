# Security Review Guide

Security-focused code review checklist based on OWASP Top 10 and best practices.

## Authentication & Authorization

### Authentication
- [ ] Passwords hashed with strong algorithm (bcrypt, argon2)
- [ ] Password complexity requirements enforced
- [ ] Account lockout after failed attempts
- [ ] Secure password reset flow
- [ ] Multi-factor authentication for sensitive operations
- [ ] Session tokens are cryptographically random
- [ ] Session timeout implemented

### Authorization
- [ ] Authorization checks on every request
- [ ] Principle of least privilege applied
- [ ] Role-based access control (RBAC) properly implemented
- [ ] No privilege escalation paths
- [ ] Direct object reference checks (IDOR prevention)
- [ ] API endpoints protected appropriately

### JWT Security
```typescript
// ❌ Insecure JWT configuration
jwt.sign(payload, 'weak-secret');

// ✅ Secure JWT configuration
jwt.sign(payload, process.env.JWT_SECRET, {
  algorithm: 'RS256',
  expiresIn: '15m',
  issuer: 'your-app',
  audience: 'your-api'
});

// ❌ Not verifying JWT properly
const decoded = jwt.decode(token);  // No signature verification!

// ✅ Verify signature and claims
const decoded = jwt.verify(token, publicKey, {
  algorithms: ['RS256'],
  issuer: 'your-app',
  audience: 'your-api'
});
```

## Input Validation

### SQL Injection Prevention

**The #1 rule**: Always use parameterized queries. Never concatenate user input into SQL strings.

Node.js parameterized query mechanisms:
- Raw drivers: `client.query("SELECT ... WHERE id = $1", [id])` (PostgreSQL) / `?` placeholders (MySQL)
- Prisma ORM: `prisma.user.findMany({ where: { email } })` (auto-parameterized)
- TypeORM: `repository.find({ where: { email } })` / query builder with bound parameters
- Knex: `knex('users').where({ email })` (bindings by default)

> **See [SQL Injection Prevention Guide](cross-cutting/sql-injection-prevention.md) for Node.js driver and ORM unsafe patterns, dynamic identifier handling, and detection tools.**

### XSS Prevention

**The #1 rule**: Rely on auto-escaping in the rendering layer. Audit every raw-HTML escape hatch.

In plain DOM code:
- Prefer `textContent` over `innerHTML`.
- Sanitize raw HTML with DOMPurify before assigning it.
- Audit `insertAdjacentHTML`, `document.write`, `eval`, and `new Function`.

For defense-in-depth, configure Content Security Policy (CSP) with nonce-based `script-src`.

> **See [XSS Prevention Guide](cross-cutting/xss-prevention.md) for complete DOM/SSR examples, CSP configuration, input validation vs output encoding, and detection tools.**

### CSRF Prevention

**CSRF Token Implementation**
```typescript
// ✅ Server: generate and validate CSRF token
import crypto from 'node:crypto';

function generateCsrfToken(): string {
  return crypto.randomBytes(32).toString('hex');
}

// Middleware: validate token on state-changing requests
app.post('/api/data', (req, res) => {
  const token = req.headers['x-csrf-token'];
  const sessionToken = req.session.csrfToken;
  if (!token || token !== sessionToken) {
    return res.status(403).json({ error: 'Invalid CSRF token' });
  }
  // ...handle request
});
```

**SameSite Cookie**
```typescript
// ✅ Set SameSite cookie as additional defense
res.cookie('session', sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict',  // or 'lax' to allow navigational GET requests
  maxAge: 3600000,
});
```

### SSRF Prevention

```typescript
// ❌ Vulnerable: fetching arbitrary URLs
const url = req.query.url;
const response = await fetch(url);

// ✅ Validate URL before fetching
const ALLOWED_DOMAINS = ['api.internal.com'];

function isSafeUrl(url: string): boolean {
  try {
    const parsed = new URL(url);
    // Only allow known HTTPS endpoints
    if (parsed.protocol !== 'https:') return false;
    if (!ALLOWED_DOMAINS.includes(parsed.hostname)) return false;

    // Block loopback, private, link-local, and IPv6-local addresses
    if (
      parsed.hostname === 'localhost' ||
      parsed.hostname === '::1' ||
      /^(127\.|10\.|172\.(1[6-9]|2\d|3[01])\.|192\.168\.|169\.254\.|fc00:|fe80:)/i.test(parsed.hostname)
    ) {
      return false;
    }

    return true;
  } catch {
    return false;
  }
}
```

Allowlisting hostnames is not sufficient on its own. Resolve DNS and re-check the resolved IP, disable automatic redirects for server-side fetches, and reject cloud metadata endpoints such as `169.254.169.254`.

### IDOR (Insecure Direct Object Reference)

```typescript
// ❌ Vulnerable: no authorization check
app.get('/api/orders/:id', async (req, res) => {
  const order = await db.order.findUnique({
    where: { id: Number(req.params.id) }
  });
  res.json(order);
});

// ✅ Include user context in query
app.get('/api/orders/:id', async (req, res) => {
  const order = await db.order.findFirst({
    where: {
      id: Number(req.params.id),
      userId: req.user.id,  // Scope to current user
    }
  });
  if (!order) return res.status(404).json({ error: 'Not found' });
  res.json(order);
});
```

**UUID vs Auto-Increment IDs**
```typescript
// ❌ Auto-increment IDs are enumerable
// GET /api/users/1, /api/users/2, /api/users/3 ...

// ✅ UUIDs are unpredictable
// GET /api/users/550e8400-e29b-41d4-a716-446655440000

// ⚠️ UUIDs only prevent enumeration, they are not an access control
// You still must verify the current user is authorized to access the resource
```

### Command Injection Prevention

**Node.js**
```typescript
// ❌ Vulnerable: exec with string interpolation
import { exec } from 'node:child_process';
exec(`convert ${filename} output.png`);

// ✅ Use execFile with array arguments
import { execFile } from 'node:child_process';
execFile('convert', [filename, 'output.png'], (error, stdout) => {
  if (error) throw error;
});

// ❌ Never pass user input to shell
exec(`echo ${userInput}`);  // userInput = "; rm -rf /"

// ✅ Sanitize or use non-shell alternatives
import { writeFile } from 'node:fs/promises';
await writeFile('output.txt', userInput);  // No shell involved
```

## Data Protection

### Sensitive Data Handling
- [ ] No secrets in source code
- [ ] Secrets stored in environment variables or secret manager
- [ ] Sensitive data encrypted at rest
- [ ] Sensitive data encrypted in transit (HTTPS)
- [ ] PII handled according to regulations (GDPR, etc.)
- [ ] Sensitive data not logged
- [ ] Secure data deletion when required

### Configuration Security
```yaml
# ❌ Secrets in config files
database:
  password: "super-secret-password"

# ✅ Reference environment variables
database:
  password: ${DATABASE_PASSWORD}
```

### Error Messages
```typescript
// ❌ Leaking sensitive information
catch (error) {
  return res.status(500).json({
    error: error.stack,  // Exposes internal details
    query: sqlQuery      // Exposes database structure
  });
}

// ✅ Generic error messages
catch (error) {
  logger.error('Database error', { error, userId });  // Log internally
  return res.status(500).json({
    error: 'An unexpected error occurred'
  });
}
```

## API Security

### Rate Limiting
- [ ] Rate limiting on all public endpoints
- [ ] Stricter limits on authentication endpoints
- [ ] Per-user and per-IP limits
- [ ] Graceful handling when limits exceeded

### CORS Configuration
```typescript
// ❌ Overly permissive CORS
app.use(cors({ origin: '*' }));

// ✅ Restrictive CORS
app.use(cors({
  origin: ['https://your-app.com'],
  methods: ['GET', 'POST'],
  credentials: true
}));
```

### HTTP Headers
```typescript
// Security headers to set
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
    }
  },
  hsts: { maxAge: 31536000, includeSubDomains: true },
  noSniff: true,
  xssFilter: true,
  frameguard: { action: 'deny' }
}));
```

## Cryptography

### Secure Practices
- [ ] Using well-established algorithms (AES-256, RSA-2048+)
- [ ] Not implementing custom cryptography
- [ ] Using cryptographically secure random number generation
- [ ] Proper key management and rotation
- [ ] Secure key storage (HSM, KMS)

### Common Mistakes
```typescript
// ❌ Weak random generation
const token = Math.random().toString(36);

// ✅ Cryptographically secure random
const crypto = require('crypto');
const token = crypto.randomBytes(32).toString('hex');

// ❌ MD5/SHA1 for passwords
const hash = crypto.createHash('md5').update(password).digest('hex');

// ✅ Use bcrypt or argon2
const bcrypt = require('bcrypt');
const hash = await bcrypt.hash(password, 12);
```

## Dependency Security

### Checklist
- [ ] Dependencies from trusted sources only
- [ ] No known vulnerabilities (npm audit, pnpm audit, yarn npm audit, Snyk)
- [ ] Dependencies kept up to date
- [ ] Lock files committed (package-lock.json, pnpm-lock.yaml, yarn.lock)
- [ ] Minimal dependency usage
- [ ] License compliance verified

### Audit Commands
```bash
# Node.js (npm / pnpm / yarn)
npm audit
npm audit fix
pnpm audit
yarn npm audit

# General
snyk test
```

## Logging & Monitoring

### Secure Logging
- [ ] No sensitive data in logs (passwords, tokens, PII)
- [ ] Logs protected from tampering
- [ ] Appropriate log retention
- [ ] Security events logged (login attempts, permission changes)
- [ ] Log injection prevented

```typescript
// ❌ Logging sensitive data
logger.info(`User login: ${email}, password: ${password}`);

// ✅ Safe logging
logger.info('User login attempt', { email, success: true });
```

## Security Review Severity Levels

| Severity | Description | Action |
|----------|-------------|--------|
| **Critical** | Immediate exploitation possible, data breach risk | Block merge, fix immediately |
| **High** | Significant vulnerability, requires specific conditions | Block merge, fix before release |
| **Medium** | Moderate risk, defense in depth concern | Should fix, can merge with tracking |
| **Low** | Minor issue, best practice violation | Nice to fix, non-blocking |
| **Info** | Suggestion for improvement | Optional enhancement |
