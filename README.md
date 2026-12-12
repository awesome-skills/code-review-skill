# Code Review Skill

A focused code review skill for **TypeScript/JavaScript** and **CSS/Less/Sass**.
It turns AI-assisted reviews into a consistent, evidence-based process covering
architecture, security, performance, error handling, and code quality.

## What's included

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | Entry point: review workflow, severity labels, and guide index |
| [`reference/typescript.md`](reference/typescript.md) | TypeScript/JavaScript language guide |
| [`reference/css-less-sass.md`](reference/css-less-sass.md) | CSS/Less/Sass language guide |
| [`reference/architecture-review-guide.md`](reference/architecture-review-guide.md) | SOLID, coupling/cohesion, architecture anti-patterns |
| [`reference/security-review-guide.md`](reference/security-review-guide.md) | OWASP-oriented security checklist |
| [`reference/code-quality-universal.md`](reference/code-quality-universal.md) | Reuse, abstraction, and maintainability anti-patterns |
| [`reference/common-bugs-checklist.md`](reference/common-bugs-checklist.md) | Quick bug checklist for TS/JS, CSS, SQL, APIs, and tests |
| [`reference/code-review-best-practices.md`](reference/code-review-best-practices.md) | Reviewer communication and process guidance |
| [`reference/cross-cutting/`](reference/cross-cutting/) | SQL injection, XSS, N+1, error handling, and async/concurrency guides |

## Scope

This skill is deliberately dedicated to TypeScript/JavaScript and CSS/Less/Sass.
It does not bundle guides for other languages or frameworks. When reviewing another
stack, pair this workflow with the matching language-specific guide.

## Usage

Place this repository (or its contents) in the skills directory used by your agent.
The skill is discovered through `SKILL.md`, and all reference links are relative to
that file. The guidance is loaded on demand, so only the relevant reference file
needs to be read during a review.

## Contributing

Issues and pull requests are welcome. Keep new material within the TypeScript/JavaScript
and CSS/Less/Sass scope, use English, and verify that all relative links resolve.

## License

MIT. See [`LICENSE`](LICENSE).
