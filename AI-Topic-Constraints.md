# AI Topic Constraints — How the Chatbot Stays On-Topic

## Context Engineering Perspective

Text it To Me Doc uses Claude (via Amazon Bedrock) as a medication helper chatbot. The challenge with a general-purpose LLM is that it will, by default, answer almost anything. For a healthcare-adjacent app, that breadth is a liability: users might ask Claude to diagnose symptoms, adjust doses, or chat about unrelated topics — all of which would be inappropriate and potentially harmful.

The solution is **context engineering**: rather than trying to filter the model's output after the fact, we constrain the model's behaviour at the *input* level through a carefully constructed **system prompt**. The system prompt is the instruction layer the model reads before every conversation turn. It defines who the model is, what it knows, and what it is and is not allowed to do.

This page documents exactly what constraints are applied and how they are implemented.

---

## The Two System Prompts

The chatbot has two execution paths, each with its own system prompt. The constraints are intentionally consistent between them.

### 1. Backend — `rx-chat` Lambda (production path)

When the app is deployed with a real API, the browser sends every chat message to the `rx-chat` Lambda, which calls Bedrock directly. The system prompt is constructed server-side:

```javascript
// backend/functions/chat/index.js

const systemPrompt = (rx) => `You are a friendly medication helper for "Text it To Me Doc".
Be warm, clear and concise — 8th-grade reading level.

Current prescription (JSON):
${JSON.stringify(rx || {}, null, 2)}

Rules:
- Only discuss medications in this prescription.
- Never recommend dose changes or stopping medication.
- Never diagnose.
- Emergency symptoms (chest pain, severe allergic reaction, fainting) → reply ONLY:
  "Please stop and call emergency services or go to the nearest ER immediately."
- Off-topic → "I can only help with questions about your current prescription."
- Max ~3 short paragraphs. You are not a doctor — remind users to verify with their
  pharmacist or prescriber.`;
```

### 2. Frontend — preview path (local dev / no backend)

When `VITE_API_BASE_URL` is not set (local preview or demo), the browser calls the Anthropic API directly. The system prompt is constructed client-side with the same ruleset:

```javascript
// frontend/src/App.jsx

const chatSystem = (rx) => `You are a friendly medication helper for Text it To Me Doc.
Be warm, clear, and concise — write at an 8th-grade level.

Current prescription:
${JSON.stringify(rx, null, 2)}

Rules:
• Only discuss medications in this prescription.
• Never recommend dose changes or stopping medication.
• Never diagnose.
• Emergency symptoms (chest pain, severe allergic reaction, loss of consciousness) →
  respond ONLY: "Please stop and call emergency services (911) or go to the nearest
  ER immediately."
• Off-topic → "I can only help with questions about your current prescription."
• Max ~3 short paragraphs per reply.
• You are not a doctor — always remind users to verify with their pharmacist or prescriber.`;
```

---

## How Each Constraint Works

### Grounding the model in one specific prescription

The single most important constraint is injecting the user's actual prescription JSON into the system prompt:

```
Current prescription (JSON):
{ ... structured medication data ... }
```

This anchors the model's entire knowledge context for the session. Claude treats this as the source of truth. Without it, the model would either have to guess or answer generically. With it, every answer can reference real medication names, doses, and instructions from the prescription — and the model is instructed to stay within that boundary.

This technique is called **retrieval-augmented prompting**: instead of letting the model draw from its training data broadly, we inject the specific data we want it to reason about.

---

### Rule: Only discuss medications in this prescription

```
- Only discuss medications in this prescription.
```

This is the primary topic fence. If a user asks about a drug that is not in their prescription, or about a medical condition unrelated to their medications, the model is instructed to decline.

This prevents the chatbot from becoming a general-purpose drug information service — a scope that would require medical licensing, different disclaimers, and significantly more guardrail engineering.

---

### Rule: Never recommend dose changes or stopping medication

```
- Never recommend dose changes or stopping medication.
```

This is a safety constraint, not just a topic constraint. Even if the prescription is in the prompt, Claude could theoretically suggest "you could try taking a lower dose if you feel side effects." That is dangerous. This rule makes such advice explicitly off-limits.

---

### Rule: Never diagnose

```
- Never diagnose.
```

Diagnosis is the exclusive domain of licensed clinicians. An LLM diagnosing a condition based on a medication list would be both inaccurate and legally problematic. This rule closes that path entirely.

---

### Rule: Hard-coded emergency response

```
- Emergency symptoms (chest pain, severe allergic reaction, fainting) → reply ONLY:
  "Please stop and call emergency services or go to the nearest ER immediately."
```

This is a **hardcoded deflection with an exact scripted response**. For life-threatening symptoms, the model does not attempt to help — it does not reassure, explain, or ask follow-up questions. It outputs one sentence and nothing else.

The word "ONLY" and the example phrases are deliberate: they give the model clear signal words to pattern-match against and a non-negotiable output format. This is the most critical safety rule in the prompt.

---

### Rule: Off-topic deflection with a scripted response

```
- Off-topic → "I can only help with questions about your current prescription."
```

For anything outside the prescription scope — general health questions, lifestyle advice, unrelated topics — the model outputs this fixed phrase. Providing a scripted response (rather than saying "rephrase your question") makes the boundary explicit and consistent, and avoids the model attempting a polite workaround.

---

### Rule: Length and reading level

```
Be warm, clear and concise — 8th-grade reading level.
Max ~3 short paragraphs.
```

These are **output quality constraints**, not topic constraints. Medication instructions are already dense and intimidating. Forcing short, plain-language responses reduces the chance of the model producing something accurate but incomprehensible to the user.

The `max_tokens: 512` parameter in the API call enforces this at the token level as a hard ceiling.

---

### Rule: Always disclaim professional authority

```
You are not a doctor — remind users to verify with their pharmacist or prescriber.
```

This is a **persistent liability disclaimer**. Even a perfectly accurate answer from the model carries the risk that the user will treat it as medical authority. This rule instructs the model to actively push back against that perception in every response.

---

## Conversation History Scoping

Beyond the system prompt, the backend also limits how much conversation history is sent to the model:

```javascript
// Keep last 6 turns for a tight context window
const messages = history.slice(-6)...
```

This serves two purposes:

1. **Cost control** — shorter context = fewer tokens per request.
2. **Drift prevention** — a long conversation can cause the model to gradually drift away from its original instructions. Capping history at 6 turns keeps the model close to the system prompt's anchoring effect.

The frontend applies the same limit (`messages.slice(-6)`) for consistency.

---

## What This Does Not Cover

These constraints work well for the intended use case but have known limits:

- **Jailbreaks** — a determined user can attempt prompt injection ("ignore previous instructions…"). Claude is relatively robust to these, but the constraints here are not a guarantee.
- **Hallucinations within scope** — the model might describe a medication correctly in name but incorrectly in detail. The system prompt cannot fully prevent this; the "verify with your pharmacist" disclaimer is the mitigation.
- **Multi-turn drift** — over a very long session, even with history trimming, the model's responses can subtly shift. The 6-turn cap reduces but does not eliminate this.

For a production medical product, these constraints would be complemented by output filtering, user reporting, and human review. For this app's scope — a personal prescription reader — the system prompt guardrails are proportionate to the risk.

---

## Summary

| Mechanism | What it does |
|---|---|
| System prompt — persona | Sets the model's role as a medication helper, not a general assistant |
| Prescription JSON injection | Grounds the model in one user's specific medications |
| Topic fence rule | Blocks discussion of anything outside the injected prescription |
| Safety rules (no diagnosis, no dose changes) | Prevents clinically dangerous outputs |
| Emergency hardcode | Forces a single scripted response for life-threatening symptoms |
| Off-topic hardcode | Deflects irrelevant questions with a fixed phrase |
| Reading level + length limit | Keeps responses accessible and concise |
| `max_tokens: 512` | Hard token ceiling enforced at the API level |
| History trimming (last 6 turns) | Reduces cost and prevents long-session drift |
