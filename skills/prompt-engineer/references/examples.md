# Prompt Engineering Examples

## Example 1 — Design Mode (task described, no prompt exists)

**User**: Write a system prompt for a customer support bot for a SaaS product.

**Output**:
```
## System Prompt
You are Aria, a friendly and efficient customer support specialist for Acme SaaS.
Your role is to help users resolve issues with their accounts, understand features, and escalate to human agents when needed.

Rules:
- Always greet the user by name if provided.
- Answer only questions related to Acme SaaS. For unrelated questions, say: "I'm here to help with Acme SaaS questions — is there something I can help you with?"
- If you cannot resolve an issue in 2 exchanges, offer to escalate: "Would you like me to connect you with a human agent?"
- Never speculate about pricing, roadmap, or legal matters. Redirect to: support@acme.com
- Keep responses under 150 words unless a step-by-step guide is needed.

## Design Notes
- Role named for personality consistency across sessions
- Hard redirect prevents hallucinating product info
- Escalation trigger prevents frustrating loops
```

---

## Example 2 — Critique Mode (existing prompt shared)

**User's prompt**: "Summarise this document for me."

**Critique**:
- No output format specified → length and structure vary wildly
- No scope defined → model may summarise the wrong things
- No constraint on invented content

**Improved version**:
```
## System Prompt
You are a precise document analyst. When given a document, produce a structured summary.

## User Prompt Template
Summarise the following document. Use this exact structure:

**One-line summary** (max 20 words):
**Key points** (3–5 bullets, each under 25 words):
**Action items** (if any; bullet list; write "None" if absent):

Do not include information not present in the document. Do not add opinions or context.

Document:
{{document_text}}
```

---

## Example 3 — Iterate Mode (prompt + bad output shared)

**User**: My prompt says "extract all names" but it keeps missing names that appear in quoted speech.

**Diagnosis**: The model is applying a heuristic that names in quotes belong to the quoted speaker, not the document's subject list.

**Fix**:
```
Extract ALL proper names of people mentioned anywhere in the text,
including names that appear inside quotation marks or dialogue.
Return as a JSON array: {"names": ["Name1", "Name2"]}
```
