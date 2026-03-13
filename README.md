# 🧠 Claude Skills

A curated collection of **Claude Agent Skills** — modular, reusable capabilities that extend Claude's behaviour for specialised tasks.

Each skill is a self-contained folder containing a `SKILL.md` file (the core instructions Claude reads) plus optional `references/` and `scripts/` directories for deeper context and executable tools.

---

## 📦 What is a Claude Skill?

A **Skill** is a directory that Claude can dynamically load when a task matches its description. Think of it as an onboarding guide for a new hire — instead of re-explaining a workflow every session, you package it once and Claude picks it up on demand.

```
skill-name/
├── SKILL.md          ← Required. YAML frontmatter + instructions
├── references/       ← Optional. Deep-dive docs loaded on demand
│   └── guide.md
└── scripts/          ← Optional. Python/Bash for deterministic tasks
    └── process.py
```

Skills use **progressive disclosure** — Claude loads only what it needs:
1. `name` + `description` → always in context (routing signal)
2. `SKILL.md` body → loaded when skill triggers
3. `references/` files → loaded only when needed

---

## 🗂️ Skills in This Repo

| Skill | Description | Trigger Phrases |
|---|---|---|
| [adaptive-research-agent](./skills/adaptive-research-agent/) | 3-phase research pipeline with reliability scoring | "research", "deep dive", "synthesize", "compare" |
| [prompt-engineer](./skills/prompt-engineer/) | Designs, critiques, and iterates prompts for any LLM task | "write a prompt", "improve this prompt", "system prompt for" |
| [code-reviewer](./skills/code-reviewer/) | Structured code review across quality, security, and performance | "review my code", "check this PR", "audit this function" |

---

## 🚀 How to Install a Skill

### Claude Code (Local)
```bash
# Global install (available in all projects)
cp -r skills/adaptive-research-agent ~/.claude/skills/

# Project-level install (only this project)
cp -r skills/adaptive-research-agent .claude/skills/
```

### Claude.ai
1. Go to your Project → **Skills**
2. Upload the skill folder (or the `.skill` bundle if provided)

### Anthropic API
```python
# Include in your API request with the beta header
headers = {
    "anthropic-beta": "agent-skills-2025-01-01"
}
body = {
    "model": "claude-opus-4-5",
    "container": {
        "skills": ["./skills/adaptive-research-agent"]
    }
}
```

---

## ✍️ How to Add a New Skill

1. **Create the folder** — use kebab-case: `skills/your-skill-name/`
2. **Write `SKILL.md`** — start with YAML frontmatter:

```markdown
---
name: your-skill-name
description: |
  [WHAT] What this skill does in 1-2 sentences.
  [WHEN] Use this skill when the user asks for X, Y, Z.
  [NOT] Do NOT invoke for A, B, C.
---

# Your Skill Name

## Overview
...
```

3. **Add references** — put large docs in `references/` and link them from `SKILL.md`
4. **Add a README** — copy the template from [SKILL_README_TEMPLATE.md](./SKILL_README_TEMPLATE.md)
5. **Open a PR** — follow the structure conventions below

---

## 📐 Conventions

| Convention | Rule |
|---|---|
| Folder name | `kebab-case`, matches `name` in frontmatter |
| `SKILL.md` | Always present, always starts with YAML `---` block |
| `description` | Include WHAT + WHEN + NOT. Be specific. Vague = undertriggering. |
| Body length | Under 500 lines. Split into `references/` if longer. |
| No technology lock | Don't assume a specific LLM provider in skill body |
| README | Every skill must have a `README.md` beside its `SKILL.md` |

---

## 📄 Skill README Template

Every skill folder contains a `README.md`. See [SKILL_README_TEMPLATE.md](./SKILL_README_TEMPLATE.md) for the standard format.

---

## 📜 License

MIT — use, modify, and share freely. Attribution appreciated.
