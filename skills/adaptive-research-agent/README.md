# 🔬 Adaptive Research Agent

> A structured 3-phase research pipeline that gathers evidence, synthesises findings from first principles, and adversarially reviews its own output — with a reliability score on every report.

---

## What Is It?

The Adaptive Research Agent turns Claude into a disciplined research analyst for **any domain** — AI, biology, finance, history, cybersecurity, and beyond. Instead of returning a single unverified answer, it executes a three-phase pipeline:

1. **Phase 1 — Gather**: Multi-source web research with source-type tagging and confidence labels
2. **Phase 2 — Synthesise**: First-principles decomposition using Chain-of-Thought reasoning and evidence triangulation
3. **Phase 3 — Review**: Adversarial self-critique (Reflexion loop) that checks completeness, accuracy, consistency, edge cases, and bias

Every claim in the output is traced to a source and assigned a weighted confidence score. The final report includes an aggregate **Reliability Score (0–100%)**.

---

## When to Use It

- You want a **deep-dive report** on an unfamiliar topic, framework, or concept
- You need a **literature review** across multiple sources
- You want **comparative analysis** (e.g. "How does X differ from Y?")
- You need **pre-study knowledge building** before a project or course
- You want **fact-checking** or claim verification with source transparency

---

## When NOT to Use It

- Simple one-question factual lookups (e.g. "What year was X founded?")
- Code generation tasks
- Real-time data queries (stock prices, live feeds)
- Casual conversation

---

## Trigger Phrases

```
"research X"
"deep dive into X"
"compare X and Y"
"synthesize findings on X"
"literature review of X"
"what do we know about X"
"analyze X in depth"
```

---

## Inputs

| Input | Required | Description |
|---|---|---|
| Primary topic | Yes | The subject to research |
| Reference links | No | URLs to read first (boosts reliability) |
| Scope in / out | No | What to include and exclude |
| Depth | No | `OVERVIEW` (5 sources), `STANDARD` (10), `DEEP` (20) |

---

## Output Format

```markdown
# [Topic] — Research & Analysis Report
**Session Topic ID:** T1 | **Depth:** STANDARD | **Sources Consulted:** 10
**Aggregate Reliability Score:** 78% — Moderate | **Phase 3 Status:** ACCEPTED

## Executive Summary
## 1. Overview & Purpose (WHAT & WHY)
## 2. Core Architecture & Mechanisms (HOW)
## 3. Fundamental Primitives
## 4. Component Relationships
## 5. Strengths & Differentiators
## 6. Limitations & Open Questions
## 7. Sources & Confidence Table
## Appendix A: Reliability Score Breakdown
## Appendix B: Reasoning Trace
## Appendix C: Adversarial Review Log
```

---

## File Structure

```
adaptive-research-agent/
├── README.md                        ← This file
├── SKILL.md                         ← Core pipeline instructions
└── references/
    ├── examples.md                  ← Quick-start usage examples
    └── methodology-and-scoring.md   ← Source weighting + scoring formulas
```

---

## How to Install

```bash
# Claude Code — global (available in all projects)
cp -r skills/adaptive-research-agent ~/.claude/skills/

# Claude Code — project only
cp -r skills/adaptive-research-agent .claude/skills/
```

For Claude.ai: Project → Skills → Upload this folder.

---

## Example Usage

```
User: Research the MCP (Model Context Protocol)

→ Skill triggers automatically
→ Phase 1: Searches web, reads official docs, tags sources
→ Phase 2: Decomposes WHAT/WHY/HOW/PRIMITIVES, triangulates evidence
→ Phase 3: Adversarial review — checks completeness and bias
→ Outputs full report with 82% reliability score
```

**Multi-topic session:**
```
User: Research autonomous agents
→ Registers T1, runs full pipeline

User: Switch to cybersecurity fundamentals
→ Pauses T1, registers T2, runs full pipeline

User: Compare the two
→ Cross-topic Phase 2 synthesis on T1 + T2 data
```

---

## Notes & Limitations

- Requires **web search tool** to be enabled for scored results. Without it, all findings are tagged `[FROM_TRAINING]` and reliability drops to ~15%
- Does **not** replace peer-reviewed academic research
- Reliability score measures source quality and corroboration — not absolute truth
- Works across Claude, GPT, Qwen, and Gemini (tool names mapped in SKILL.md)
