# ✍️ Prompt Engineer

> Designs, critiques, and iterates prompts for any LLM task — from zero-shot system prompts to structured output schemas — with explicit design reasoning on every output.

---

## What Is It?

The Prompt Engineer skill turns Claude into a disciplined prompt designer. It operates in three modes:

- **Design** — write a prompt from scratch when you describe a task
- **Critique** — analyse an existing prompt for weaknesses and rewrite it
- **Iterate** — diagnose why a prompt produces bad output and fix it with an explanation

Every prompt delivered includes design notes explaining *why* each choice was made, so you learn as you use it.

---

## When to Use It

- You need a **system prompt** for a chatbot, agent, or workflow
- Your existing prompt is **inconsistent** or producing wrong outputs
- You want to understand **why a prompt isn't working**
- You need a **structured output prompt** (JSON schema, fixed format)
- You want to convert a vague instruction into a **robust, edge-case-safe prompt**

---

## When NOT to Use It

- General questions about AI concepts (use research skill instead)
- Code generation tasks unrelated to prompts
- Casual conversation

---

## Trigger Phrases

```
"write a prompt for X"
"improve this prompt"
"create a system prompt for X"
"why isn't my prompt working"
"make Claude do X consistently"
"critique this prompt"
"design a few-shot prompt for X"
```

---

## Inputs

| Input | Required | Description |
|---|---|---|
| Task description | Yes (Design mode) | What you want the LLM to do |
| Existing prompt | Yes (Critique/Iterate mode) | The prompt to analyse |
| Bad output example | No (Iterate mode) | Shows what's going wrong |
| Target LLM | No | Claude, GPT, Gemini — affects style |

---

## Output Format

```
## System Prompt
[ready to copy-paste]

## User Prompt Template
[with {{placeholders}} for dynamic values]

## Design Notes
- Reason for role choice
- Reason for format specification
- Edge cases handled
```

---

## File Structure

```
prompt-engineer/
├── README.md                ← This file
├── SKILL.md                 ← Core design process + prompt anatomy
└── references/
    ├── patterns.md          ← High-signal patterns and anti-patterns
    └── examples.md          ← Worked examples for all 3 modes
```

---

## How to Install

```bash
# Claude Code — global
cp -r skills/prompt-engineer ~/.claude/skills/

# Claude Code — project only
cp -r skills/prompt-engineer .claude/skills/
```

For Claude.ai: Project → Skills → Upload this folder.

---

## Example Usage

```
User: Write a system prompt for a customer support bot for a SaaS product.

→ Skill triggers (Design mode)
→ Clarifies input/output/failure mode
→ Delivers system prompt + user template + design notes
```

```
User: My prompt says "extract all names" but it keeps missing names in quoted speech.

→ Skill triggers (Iterate mode)
→ Diagnoses root cause (heuristic about quoted text)
→ Delivers fixed prompt with explanation
```

---

## Notes & Limitations

- Works for any LLM — prompts are provider-agnostic by default; mention target model for provider-specific optimisations
- Does not execute or test the prompts — it designs them; you validate with your target system
