# Language-Specific Review Checklists

## Python
- [ ] No mutable default arguments (`def f(x=[])` is a bug)
- [ ] Context managers used for file/DB/network resources (`with open(...)`)
- [ ] Exception types are specific, not bare `except:`
- [ ] f-strings or `.format()` used, not `%` formatting
- [ ] Type hints present on public functions
- [ ] No `import *`
- [ ] Secrets not in source — use `os.environ` or `python-dotenv`

## JavaScript / TypeScript
- [ ] `===` used instead of `==` (strict equality)
- [ ] Async functions have `try/catch` or `.catch()` handlers
- [ ] No `var` — use `const` or `let`
- [ ] `innerHTML` assignment avoided (XSS risk) — use `textContent` or DOM methods
- [ ] Dependencies not vulnerable (`npm audit`)
- [ ] TypeScript: no unchecked `any` types on public interfaces
- [ ] Environment variables via `process.env`, never hardcoded

## SQL
- [ ] Parameterised queries everywhere — no string concatenation
- [ ] Indexes exist on all JOIN and WHERE columns for large tables
- [ ] `SELECT *` avoided — only fetch needed columns
- [ ] Transactions used for multi-step writes
- [ ] No unbounded queries — always `LIMIT` on user-facing queries
- [ ] Connection pooling in use, not new connection per request

## General (all languages)
- [ ] No credentials, tokens, or API keys in source
- [ ] User input validated and sanitised before use
- [ ] All error paths return meaningful messages (not raw stack traces to users)
- [ ] No TODO or FIXME comments in production code
- [ ] Function does one thing (Single Responsibility)
- [ ] Tests exist for critical paths
