# Skill README Template

> Copy this file into your skill folder as `README.md` and fill in each section.

---

# 🔧 [Skill Name]

> One-line summary of what this skill does.

---

## What Is It?

Explain the skill in 2–4 sentences. What problem does it solve? What does Claude do differently when this skill is active?

---

## When to Use It

List the situations, phrases, or task types that should trigger this skill:

- User says "..."
- User asks to "..."
- User is working on "..."

---

## When NOT to Use It

List explicit exclusions to prevent false triggers:

- Do NOT use for ...
- Do NOT use for ...

---

## Trigger Phrases

Exact phrases that reliably activate this skill:

```
"research X"
"deep dive into X"
"synthesize findings on X"
```

---

## Inputs

| Input | Required | Description |
|---|---|---|
| Topic / subject | Yes | The thing to research or act on |
| Reference links | No | Starting URLs or docs |
| Depth / scope | No | How thorough the output should be |

---

## Output Format

Describe what the skill produces — format, sections, length, structure.

Example:
```
# [Topic] — Report
## Executive Summary
## 1. Overview
## 2. Analysis
## Sources
```

---

## File Structure

```
skill-name/
├── README.md                  ← This file
├── SKILL.md                   ← Core instructions (loaded by Claude)
└── references/
    ├── examples.md            ← Usage examples
    └── methodology.md         ← Deep methodology details
```

---

## How to Install

```bash
# Claude Code — global
cp -r skill-name ~/.claude/skills/

# Claude Code — project only
cp -r skill-name .claude/skills/
```

For Claude.ai: upload via Project → Skills.

---

## Example Usage

```
User: Research the architecture of transformer models
→ Skill triggers, runs 3-phase pipeline, outputs structured report with reliability score
```

---

## Notes & Limitations

- List any known edge cases, constraints, or caveats
- List dependencies (e.g., requires web search tool to be enabled)
