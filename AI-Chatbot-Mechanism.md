# AI Chatbot Mechanism — How a Chat Message Becomes a Reply

This page documents the **architecture and request flow** of the medication-helper chatbot: where the code lives, the three execution modes, which model runs in each, and the full lifecycle of a single message. For the *content* of the guardrails (system-prompt rules and why each exists), see [[AI Topic Constraints|AI-Topic-Constraints]].

---

## Diagram

![AI Chatbot Mechanism](ai-chatbot-mechanism.png)

> Editable source: [`ai-chatbot-mechanism.drawio`](ai-chatbot-mechanism.drawio) — open in [draw.io](https://app.diagrams.net) to modify, then re-export the PNG.

---

## Where the code lives

| Layer | File | Role |
|---|---|---|
| **Frontend** | `frontend/src/App.jsx` (chat panel ~2435–2720, send logic ~2560–2615) | Renders the chat UI, trims history, chooses the execution mode, displays replies |
| **Backend** | `backend/functions/chat/index.js` | Lambda `rx-chat` — builds the system prompt and calls Bedrock |
| **Infrastructure** | `template.yaml` (`ChatFunction` ~391–412, `BedrockModelId` ~29–35) | Defines the `POST /chat` route, IAM for `bedrock:InvokeModel`, and the model id |

---

## Which model runs?

| Mode | Trigger | Path | Model |
|---|---|---|---|
| **Production** | Deployed app (`!PREVIEW`) | Browser → `POST /chat` Lambda → Bedrock | **`jp.anthropic.claude-sonnet-4-6`** (Claude Sonnet 4.6, JP cross-region inference profile) |
| **Preview** | Local preview **and** `VITE_ANTHROPIC_KEY` set | Browser → `api.anthropic.com` directly | `claude-haiku-4-5` |
| **Demo** | No key and no backend | No model call | — (static message) |

> ⚠️ **The deployed app always uses Sonnet 4.6 via Bedrock.** The Haiku path (`App.jsx:2577`) is a developer convenience for local preview only and never runs in production. The model id is configurable through the `BedrockModelId` SAM parameter (`BEDROCK_MODEL_ID` env var), so production can be repointed without a code change.

---

## Request lifecycle (production path)

1. **User sends a message** in the chat panel (`App.jsx` ~2540). The frontend assembles `history` and trims it to the **last 6 turns** for context-window control.
2. **Frontend POSTs** to `${API_BASE}/chat` (`App.jsx:2596`) with:
   ```json
   { "message": "...", "history": [ ... ], "prescription": { ... } }
   ```
3. **`rx-chat` Lambda** (`backend/functions/chat/index.js`) then:
   1. **Builds the system prompt** — embeds the current prescription as JSON plus the guardrail ruleset.
   2. **Re-trims to the last 6 turns** and maps them to Bedrock's message shape `{ role, content: [{ type: "text", text }] }`, ensuring the newest user message is present.
   3. **Calls `InvokeModelCommand`** with `anthropic_version: "bedrock-2023-05-31"` and `max_tokens: 512`.
   4. **Returns `{ reply }`** as a `200` JSON response (`reply = parsed.content?.[0]?.text`).
4. **Frontend renders** the assistant bubble in the chat panel (`App.jsx:2609`).

The demo and preview branches converge on the same final step (render the bubble), but skip the Lambda/Bedrock hop.

---

## Why two system prompts exist

The guardrail ruleset is intentionally duplicated:

- **Backend** (`chat/index.js`) — the authoritative production prompt.
- **Frontend** (`App.jsx` `chatSystem()`) — used only by the preview/Haiku path.

Because they are maintained separately, **they can drift out of sync.** If you change a guardrail, update both. The detailed rule-by-rule breakdown lives in [[AI Topic Constraints|AI-Topic-Constraints]].

---

## Security & cost notes

- **IAM scope** — `ChatFunction` is granted only `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` (`template.yaml` ~403). No other AWS permissions.
- **Most-abusable route** — `POST /chat` is a relay to a paid LLM, so it is the highest-risk public endpoint. See [[Cloudflare Turnstile Setup|Cloudflare-Turnstile-Setup]] for abuse protection on public endpoints.
- **Token ceiling** — `max_tokens: 512` caps response length (and per-call cost).
- **History trimming** — the last-6-turns cap (applied on both frontend and backend) limits prompt size and reduces long-session drift.

---

## See also

- [[AI Topic Constraints|AI-Topic-Constraints]] — the guardrail rules in depth
- [[Security & Secrets|Security-and-Secrets]] — how SAM secrets are managed
- [[Async/Await in This Codebase|Async-Await-In-This-Codebase]] — why the handler is `async`
