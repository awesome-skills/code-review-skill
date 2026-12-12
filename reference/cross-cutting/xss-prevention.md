# XSS Prevention Guide

Cross-Site Scripting prevention strategies for TypeScript/JavaScript applications (DOM and SSR).

> **Related**: [Security Review Guide](../security-review-guide.md) for comprehensive security checklist and decision framework.

## Contents

- [XSS Types](#xss-types)
- [Universal Prevention Strategy](#universal-prevention-strategy)
- [DOM and SSR](#dom-and-ssr)
  - [Safe DOM APIs](#safe-dom-apis)
  - [Unsafe DOM APIs and Sinks](#unsafe-dom-apis-and-sinks)
  - [URL Handling](#url-handling)
  - [HTML Sanitization](#html-sanitization)
  - [Server-Side Rendering and JSON in HTML](#server-side-rendering-and-json-in-html)
- [Content Security Policy (CSP)](#content-security-policy-csp)
- [Input Validation vs Output Encoding](#input-validation-vs-output-encoding)
- [Detection & Testing](#detection--testing)
- [Review Checklist](#review-checklist)

## XSS Types

XSS is ranked #3 in the OWASP Top 10 (2021, merged with Injection). Three variants:

| Type | Description | Attack Vector |
|------|-------------|---------------|
| **Reflected** | Malicious script reflected off the server in the response | URL parameters, form submissions |
| **Stored (Persistent)** | Malicious script stored in the database and served to users | Comments, profiles, messages |
| **DOM-based** | Client-side JavaScript modifies the DOM unsafely | `innerHTML`, `document.write()`, `eval()` |

## Universal Prevention Strategy

1. **Output encoding** — encode data for the context it's rendered in (HTML, JS, URL, CSS)
2. **Content Security Policy (CSP)** — restrict which scripts can execute
3. **Input sanitization** — only when rich text is required (DOMPurify)
4. **Safe DOM/SSR APIs** — prefer APIs that treat data as text, audit escape hatches

> **Key distinction**: Input validation prevents bad data from entering the system. Output encoding prevents bad data from being rendered as code. Both are necessary; neither alone is sufficient.

---

## DOM and SSR

### Safe DOM APIs

Prefer APIs that assign text, not HTML. These treat user input as data.

```typescript
// ✅ textContent renders input as text (safe)
function renderUsername(el: HTMLElement, username: string) {
  el.textContent = username;
}

// ✅ createTextNode is also safe
function appendMessage(container: HTMLElement, message: string) {
  const p = document.createElement("p");
  p.appendChild(document.createTextNode(message));
  container.appendChild(p);
}

// ✅ setAttribute for non-executable attributes (still validate URL/src contexts)
function renderAvatar(img: HTMLImageElement, altText: string) {
  img.setAttribute("alt", altText);
}

// ✅ Form values use .value, not HTML
function fillInput(input: HTMLInputElement, value: string) {
  input.value = value;
}
```

### Unsafe DOM APIs and Sinks

Avoid APIs that parse strings as HTML/JS. If you must use them, sanitize or strictly validate first.

```typescript
// ❌ innerHTML parses HTML (XSS if input is untrusted)
element.innerHTML = userInput;

// ❌ outerHTML / insertAdjacentHTML have the same risk
element.outerHTML = userInput;
element.insertAdjacentHTML("beforeend", userInput);

// ❌ document.write can inject scripts
document.write(userInput);

// ❌ eval / new Function execute strings as code
eval(userInput);
const fn = new Function("value", userInput);

// ❌ setTimeout/setInterval with string arguments evaluate code
setTimeout(userInput, 0);
setInterval("doWork(" + userInput + ")", 1000);

// ✅ Use function callbacks instead of strings
setTimeout(() => doWork(userInput), 0);

// ❌ Directly assigning event handler attributes from strings
element.setAttribute("onclick", userInput);
```

**Rule**: Treat any sink that interprets a string as HTML, script, or URL as high risk. Search for these during review and require a justification for each use.

### URL Handling

`javascript:` and other dangerous protocols can turn links/navigation into script execution.

```typescript
const ALLOWED_PROTOCOLS = new Set(["http:", "https:", "mailto:"]);

function toSafeHref(input: string): string {
  try {
    const url = new URL(input, window.location.origin);
    if (!ALLOWED_PROTOCOLS.has(url.protocol)) {
      return "#";
    }
    return url.toString();
  } catch {
    return "#";
  }
}

// ❌ Unsafe: user-controlled href can be "javascript:alert(1)"
anchor.href = userInput;

// ✅ Safe: validate protocol before assignment
anchor.href = toSafeHref(userInput);

// ✅ Safe: navigate only to validated URLs
function navigateTo(input: string) {
  const safe = toSafeHref(input);
  if (safe !== "#") {
    window.location.assign(safe);
  }
}
```

Do not rely on simple prefix checks like `startsWith("https://")` alone for all cases; parse with `URL` and enforce an allowlist of protocols.

### HTML Sanitization

Only render raw HTML when there is a real rich-text requirement. Sanitize before rendering.

```typescript
import DOMPurify from "dompurify";

// ❌ Unsafe: rendering untrusted HTML
container.innerHTML = untrustedHtml;

// ✅ Safe: sanitize, then render
const cleanHtml = DOMPurify.sanitize(untrustedHtml, {
  USE_PROFILES: { html: true },
});
container.innerHTML = cleanHtml;

// ✅ Safer: restrict allowed tags/attributes for the specific feature
const commentHtml = DOMPurify.sanitize(untrustedHtml, {
  ALLOWED_TAGS: ["b", "i", "em", "strong", "a", "p", "ul", "ol", "li", "code"],
  ALLOWED_ATTR: ["href"],
  ALLOW_DATA_ATTR: false,
});
container.innerHTML = commentHtml;
```

Also sanitize on the server when HTML is stored or rendered server-side (use an appropriate server-side sanitizer for your runtime).

### Server-Side Rendering and JSON in HTML

SSR and HTML templates must escape untrusted data. JSON embedded in `<script>` tags needs extra escaping to prevent breaking out of the script context.

```typescript
import escapeHtml from "escape-html";

type UserProfile = { name: string; bio: string };

// ❌ SSR: injecting raw user data into HTML
function renderProfileUnsafe(user: UserProfile): string {
  return `<div class="profile"><h1>${user.name}</h1><p>${user.bio}</p></div>`;
}

// ✅ SSR: escape before injecting into HTML
function renderProfileSafe(user: UserProfile): string {
  return `<div class="profile"><h1>${escapeHtml(user.name)}</h1><p>${escapeHtml(user.bio)}</p></div>`;
}

// ❌ JSON in HTML: </script> can break out of the script tag
function renderBootstrapUnsafe(data: unknown): string {
  return `<script>window.__APP_DATA__ = ${JSON.stringify(data)};</script>`;
}

// ✅ JSON in HTML: escape characters that can break script/HTML context
function serializeForHtmlScript(data: unknown): string {
  return JSON.stringify(data)
    .replace(/</g, "\\u003c")
    .replace(/>/g, "\\u003e")
    .replace(/&/g, "\\u0026")
    .replace(/\u2028/g, "\\u2028")
    .replace(/\u2029/g, "\\u2029");
}

function renderBootstrapSafe(data: unknown): string {
  return `<script>window.__APP_DATA__ = ${serializeForHtmlScript(data)};</script>`;
}
```

**Rule**: Escape for the exact output context (HTML body, attribute, URL, JS string, CSS). Do not reuse one escaper for every context.

---

## Content Security Policy (CSP)

CSP is defense-in-depth. Even if XSS escapes output encoding, CSP limits what an attacker can do.

```nginx
# ✅ Recommended CSP (strict baseline)
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{random}' 'strict-dynamic';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  object-src 'none';
  base-uri 'self';
  form-action 'self';
  frame-ancestors 'none';
```

```typescript
// ✅ Express middleware
import helmet from "helmet";
import crypto from "node:crypto";
import type { Request, Response, NextFunction } from "express";

app.use((_req: Request, res: Response, next: NextFunction) => {
  res.locals.cspNonce = crypto.randomBytes(16).toString("base64");
  next();
});

app.use((req: Request, res: Response, next: NextFunction) => {
  helmet.contentSecurityPolicy({
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", `'nonce-${res.locals.cspNonce}'`, "'strict-dynamic'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      objectSrc: ["'none'"],
      baseUri: ["'self'"],
      formAction: ["'self'"],
      frameAncestors: ["'none'"],
    },
  })(req, res, next);
});
```

```html
<!-- ✅ CSP nonce in script tags -->
<script nonce="{random}">
  // Allowed by CSP
</script>

<!-- ❌ Inline event handlers (blocked by CSP without 'unsafe-inline') -->
<button onclick="doSomething()">Click</button>

<!-- ✅ Event listeners in JS with nonce -->
<script nonce="{random}">
  document.getElementById("btn")?.addEventListener("click", doSomething);
</script>
```

**CSP anti-patterns to avoid**:
- `script-src 'unsafe-inline'` without nonce/hash
- `script-src 'unsafe-eval'` (enables `eval()`)
- `default-src *` (allows loading from any origin)
- `script-src https:` (allows any HTTPS origin, including attacker-controlled)

---

## Input Validation vs Output Encoding

| Layer | What | When | Example |
|-------|------|------|---------|
| **Input validation** | Reject/clean data on entry | At API boundary | Reject `<script>` in a name field |
| **Output encoding** | Encode data for render context | At render time | `&lt;script&gt;` in HTML |

**Rule**: Input validation is a convenience (reject obviously bad data). Output encoding is the security boundary. Never rely on input validation alone.

---

## Detection & Testing

```bash
# Automated scanning (against a running test/staging app)
# OWASP ZAP baseline scan
zap-baseline.py -t https://example.com

# Semgrep rules for DOM XSS / unsafe sinks in JS/TS
semgrep --config p/javascript --config p/typescript .

# Grep for common DOM/SSR sinks and escape hatches
grep -rn --include='*.ts' --include='*.tsx' --include='*.js' --include='*.mjs' \
  -E "innerHTML|outerHTML|insertAdjacentHTML|document\\.write|eval\\(|new Function" src/

# Grep for code-execution sinks
grep -rn --include='*.ts' --include='*.tsx' --include='*.js' --include='*.mjs' \
  -E "\\beval\\(|new Function\\(|setTimeout\\(\\s*['\"]|setInterval\\(\\s*['\"]" src/
```

**Manual payload probes** (use in authorized test environments):

```text
<script>alert(1)</script>
<img src=x onerror=alert(1)>
" onmouseover="alert(1)
javascript:alert(1)
</script><script>alert(1)</script>
```

---

## Review Checklist

- [ ] DOM updates use safe text APIs (`textContent`, `createTextNode`, `.value`) by default
- [ ] `innerHTML` / `outerHTML` / `insertAdjacentHTML` / `document.write` are avoided or tightly justified
- [ ] Any raw HTML rendering is sanitized with DOMPurify (or an equivalent server-side sanitizer)
- [ ] No `eval()`, `new Function()`, or string-based `setTimeout`/`setInterval` with untrusted input
- [ ] User-controlled URLs are parsed and restricted to an allowlist of protocols
- [ ] Server-side rendered content is escaped for the correct output context
- [ ] JSON embedded in HTML `<script>` tags is safely serialized (`<`, `>`, `&`, line separators escaped)
- [ ] CSP is configured with nonce-based or hash-based `script-src` (no `unsafe-inline` / `unsafe-eval`)
- [ ] Input validation exists at boundaries, but output encoding is used as the security boundary
- [ ] Static analysis (Semgrep/ESLint security rules) runs in CI and XSS probes run against staging
