# Prompt Patterns & Anti-Patterns

## High-Signal Patterns

### Role Priming
```
You are a senior data engineer with 10 years of experience in distributed systems.
You write clear, maintainable SQL optimised for BigQuery.
```
**Why it works**: Activates domain-specific weight distributions. Be specific — "senior engineer" outperforms "expert".

### Constraint Layering
```
Rules:
- Always return valid JSON. No prose outside the JSON block.
- If the input is ambiguous, return {"error": "ambiguous_input", "reason": "..."}
- Never invent data not present in the source text.
```
**Why it works**: Explicit hard stops prevent the model from hallucinating to fill gaps.

### Output Scaffolding
```
Respond using this exact structure:
## Summary (2 sentences max)
## Key Points (bullet list, 3–5 items)
## Recommended Action (1 sentence, imperative)
```
**Why it works**: Structural priming dramatically improves consistency across runs.

### Chain-of-Thought Trigger
```
Think step by step before giving your final answer.
Show your reasoning in a <thinking> block, then give your answer in an <answer> block.
```

---

## Anti-Patterns to Avoid

| Anti-Pattern | Problem | Fix |
|---|---|---|
| "Please be helpful and..." | Vague, adds no signal | Remove politeness filler |
| "Don't be wrong" | Negation without guidance | "If uncertain, say so explicitly" |
| Prompt > 2000 tokens with no structure | Attention dilution | Split into system/user, use headers |
| "As an AI language model..." in system | Wastes tokens | Skip meta-commentary about AI nature |
| Mixing task + format + examples in one para | Ambiguous parsing | Separate each layer with headers |
| Asking for multiple unrelated outputs | Competing objectives | One task per prompt |
