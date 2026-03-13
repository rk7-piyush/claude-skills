# 🔍 Code Reviewer

> Structured code review across four dimensions — correctness, quality, security, and performance — with severity-tagged issues and concrete fixes, not just observations.

---

## What Is It?

The Code Reviewer skill turns Claude into a senior engineer doing a disciplined PR review. It goes beyond "this looks good" or "this has a bug" — every issue is labelled by severity, located precisely, explained clearly, and accompanied by a corrected code block.

It covers four review dimensions in sequence:
1. **Correctness** — logic errors, edge cases, unhandled errors
2. **Code Quality** — readability, naming, duplication, complexity
3. **Security** — injection risks, hardcoded secrets, input validation
4. **Performance** — algorithmic complexity, DB calls in loops, caching

---

## When to Use It

- You want a **pre-merge code review** before opening a PR
- You want to know **what's wrong with a function** you wrote
- You want a **security audit** of a specific piece of code
- You want honest feedback on **code quality** with actionable fixes
- You want a **learning review** — understand why something is suboptimal

---

## When NOT to Use It

- Writing new code from scratch (no review request)
- Explaining programming concepts without a code sample
- Debugging a runtime error (use a debugging workflow instead)

---

## Trigger Phrases

```
"review my code"
"check this function"
"audit this file"
"what's wrong with this code"
"is this secure?"
"can you improve this?"
"review this before I merge"
```

---

## Inputs

| Input | Required | Description |
|---|---|---|
| Code snippet or file | Yes | The code to review |
| Language / framework | No | Auto-detected if not provided |
| Focus area | No | e.g. "focus on security" or "only performance" |
| Context | No | What the code is supposed to do |

---

## Output Format

```markdown
## Code Review — [filename or function]
Language: X  |  Lines reviewed: N  |  Issues found: N

### Summary
Overall quality assessment in 2–3 sentences.

### Issues
🔴 CRITICAL — SQL injection in user login
   Location: Line 42
   Problem: ...
   Fix: [corrected code block]

🟡 MINOR — Variable name `x` is not descriptive
   ...

### What Works Well
- Specific genuine strengths

### Suggested Next Steps
1. Fix critical issues first
2. ...
```

---

## Severity Scale

| Tag | Meaning | Must fix? |
|---|---|---|
| 🔴 CRITICAL | Bug, security hole, data loss | Yes, before merge |
| 🟠 MAJOR | Wrong logic, performance problem | Yes, before merge |
| 🟡 MINOR | Style, naming, small inefficiency | Recommended |
| 🔵 SUGGESTION | Improvement idea | Optional |

---

## File Structure

```
code-reviewer/
├── README.md             ← This file
├── SKILL.md              ← Core review framework + output format
└── references/
    ├── checklists.md     ← Language-specific review checklists
    └── examples.md       ← Worked review examples (Python, JS, SQL)
```

---

## How to Install

```bash
# Claude Code — global
cp -r skills/code-reviewer ~/.claude/skills/

# Claude Code — project only
cp -r skills/code-reviewer .claude/skills/
```

For Claude.ai: Project → Skills → Upload this folder.

---

## Example Usage

```
User: Review this Python function:

def get_user(id):
    query = "SELECT * FROM users WHERE id = " + id
    return db.execute(query)

→ Skill triggers
→ Detects: SQL injection (CRITICAL), no error handling (MAJOR),
           `id` type not validated (MAJOR)
→ Delivers corrected version with parameterised query
```

---

## Notes & Limitations

- Works across all major languages; language-specific checklists in `references/checklists.md`
- Does not run or execute code — static analysis only
- Security review covers common patterns but is not a substitute for a dedicated security audit tool (e.g. Bandit, Semgrep)
