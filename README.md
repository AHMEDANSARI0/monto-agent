# Montolab Agent Module

A **lightweight, reusable AI agent module** built with [Mastra](https://mastra.ai) + TypeScript.
One JSON config file turns it into the assistant for *any* website: different business,
different personality, different models, different knowledge, different tools.

Originally built for [montolab.com](https://montolab.com) (AI automation consultancy).

```
What you get
├── Intelligent agent      multi-turn chat, tool calling, multi-step behaviour
├── Knowledge system       md / txt / pdf / websites → local semantic search (RAG)
├── Memory                 persistent, thread-based, per-user isolated (LibSQL)
├── Tools                  knowledge search, lead capture, consultation booking (human approval)
├── REST API               /v1/chat, /v1/chat/stream, /v1/leads, /v1/actions, …
├── Embeddable widget      one <script> tag for any website
├── React example          drop-in chat component
└── Everything tested      unit + integration + HTTP smoke tests (offline capable)
```

## Design principles

- **Least custom code possible** — Mastra handles the agent loop, memory, tool
  approval, model fallback and the server. This repo only adds configuration,
  knowledge, tools and a thin REST layer.
- **Free-tier friendly** — local (ONNX) embeddings by default, model fallback chain
  across Groq → Gemini → OpenRouter free models, graceful quota handling.
- **Reusable** — swap `config/*.json` + `knowledge/*` to re-brand for another site.

---

## 1. Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Node.js | **≥ 22.13** | Mastra v1 requires it. Windows: install "LTS" from [nodejs.org](https://nodejs.org) (the 22.x LTS line) |
| npm / pnpm | any recent | both work (`npm install` or `pnpm install`) |
| An LLM API key | at least one | free keys: [Groq](https://console.groq.com) · [Google AI Studio](https://aistudio.google.com/apikey) · [OpenRouter](https://openrouter.ai/keys) |

No database server needed — everything runs on a local SQLite/LibSQL file.

## 2. Windows setup (step-by-step)

```powershell
# 1. Open PowerShell and go to your projects folder
cd $env:USERPROFILE\Desktop

# 2. Get the code (git) — or just copy the folder
git clone <your-repo-url> montolab-agent-module
cd montolab-agent-module

# 3. Install dependencies
npm install

# 4. Create your environment file
copy .env.example .env
notepad .env      # add at least ONE provider key (GROQ_API_KEY recommended)

# 5. Index the knowledge base (knowledge/*.md + configured websites)
npm run ingest

# 6. Start the server (Mastra Studio + REST API on http://localhost:4111)
npm run dev
```

Open **http://localhost:4111** — Mastra Studio lets you chat with the agent,
inspect memory and test tools. The REST API and widget live at
`http://localhost:4111/v1/...` (see below).

> macOS / Linux: identical commands in your terminal.

### First conversation checklist

1. Studio → agent `montolab-assistant` → ask *"What does Montolab do?"* — the
   answer must come from the knowledge base (watch the `knowledge_search` tool call).
2. Ask in Urdu/Hindi — the agent mirrors the visitor's language.
3. Say *"I'd like to book a call"* — the `schedule_consultation` tool pauses for
   **human approval** (approve it in Studio, or via `POST /v1/actions/decide`).

---

## 3. Configuration (how the module is reused)

Everything is driven by **one JSON file**: `config/montolab.agent.json`
(override the path with `AGENT_CONFIG=...` in `.env`).

| Section | Controls |
|---|---|
| `agent` | id, name, identity, personality, instructions, suggested questions |
| `models.chain` | ordered fallback chain of `provider/model` ids (see below) |
| `memory` | `lastMessages`, semantic recall `topK`/`messageRange`, working memory |
| `knowledge` | folder, websites to ingest, chunk size, retrieval `topK`, min score |
| `tools.enabled` | which tools the agent may use |
| `api` | per-group rate limits |
| `widget` | title, colors, greeting, position |

### Models: three providers, automatic fallback

```jsonc
"models": {
  "chain": [
    { "model": "groq/openai/gpt-oss-120b", "maxRetries": 2 },          // fastest (Groq free tier)
    { "model": "google/gemini-3.8-flash", "maxRetries": 2 },           // quality fallback (Gemini free tier)
    { "model": "openrouter/google/gemma-4-31b-it:free", "maxRetries": 1 } // genuinely free models
  ]
}
```

Mastra tries the chain in order and **fails over automatically** on rate limits,
5xx errors, timeouts or quota exhaustion. Model ids use Mastra's
[model router](https://mastra.ai/models) (`provider/model`); keys are read from
`GROQ_API_KEY`, `GOOGLE_API_KEY`, `OPENROUTER_API_KEY`. Change ids in the config
— never in code.

### Knowledge files (replaceable without code changes)

```
knowledge/
├── services.md     # what the business does
├── pricing.md      # prices & packages
├── faq.md          # approved FAQ answers
└── about.md        # company background
```

- Add/replace/edit `.md`, `.txt` or `.pdf` files — then run `npm run ingest`.
- Websites listed in `config.knowledge.websites` are fetched and indexed too.
- The index is rebuilt from scratch on every ingest (idempotent).
- Answers are **grounded**: the system prompt forbids fabricating business facts;
  when retrieval returns nothing the agent says so and offers human follow-up.

Embeddings: local & free by default (`@mastra/fastembed`, nothing leaves your
machine). For non-English corpora set `EMBEDDER=fastembed-multilingual`; on
platforms without ONNX (Cloudflare Workers) set `EMBEDDER=google` (Gemini
embeddings, free tier).

---

## 4. REST API

Base URL: `http://localhost:4111` (dev) or your deployed host.
Auth: `x-api-key: <key>` header (keys from `AGENT_API_KEYS`, comma-separated).
CORS: restricted by `ALLOWED_ORIGINS`.

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/v1/health` | public | liveness + which provider keys are configured |
| GET | `/v1/config/public` | public | widget branding |
| GET | `/v1/widget.js` | public | embeddable chat widget |
| POST | `/v1/chat` | key | one chat turn → `{ reply, threadId, toolCalls, pendingApproval? }` |
| POST | `/v1/chat/stream` | key | one chat turn as Server-Sent Events |
| POST | `/v1/leads` | key | direct lead capture (custom forms) |
| GET | `/v1/leads` | key | list captured leads |
| GET | `/v1/threads/:threadId/messages?userId=` | key | conversation history |
| GET | `/v1/actions?threadId=&userId=` | key | pending human-approval actions |
| POST | `/v1/actions/decide` | key | `{ runId, toolCallId?, approved, reason? }` |

### Examples

```bash
# Chat
curl -X POST http://localhost:4111/v1/chat \
  -H "content-type: application/json" -H "x-api-key: dev-key-change-me" \
  -d '{"message":"What does Montolab do?","userId":"u1","threadId":"t1"}'

# Streaming (SSE)
curl -N -X POST http://localhost:4111/v1/chat/stream \
  -H "content-type: application/json" -H "x-api-key: dev-key-change-me" \
  -d '{"message":"Tell me about your services","userId":"u1"}'

# Capture a lead from your own form
curl -X POST http://localhost:4111/v1/leads \
  -H "content-type: application/json" -H "x-api-key: dev-key-change-me" \
  -d '{"name":"Ali","email":"ali@example.com","message":"Needs CRM automation"}'
```

SSE events: `{"type":"text","text":...}`, `{"type":"tool_call",...}`,
`{"type":"approval",...}`, `{"type":"error",...}`, `{"type":"done","threadId":...}`.

---

## 5. Embeddable widget (any website)

Add one script tag — no build step, no framework:

```html
<script src="https://YOUR-HOST/v1/widget.js"
        data-api-key="your-publishable-key"
        data-position="right"
        data-color="#2563eb"
        data-title="Montolab Assistant"
        defer></script>
```

- Streaming replies, typing indicator, mobile-friendly, XSS-safe rendering.
- Branding via `data-*` attributes or `config.widget` (baked into the served script).
- The widget stores its anonymous user id in `localStorage` so conversations persist.

**React apps:** use `examples/react-integration/ChatWidget.tsx` (drop-in component,
no dependencies) — see the README next to it.

---

## 6. Tools & human approval

| Tool | Risk | Approval | Notes |
|---|---|---|---|
| `knowledge_search` | none | – | semantic search over ingested docs, with sources |
| `capture_lead` | low | – | validated lead rows in `data/*.leads.db` + optional webhook |
| `schedule_consultation` | consequential | **required** | `requireApproval: true` — pauses until a human approves |
| `get_current_datetime` | none | – | date-aware answers |

When a consequential action is requested, `/v1/chat` returns
`pendingApproval: { runId, toolCallId, toolName, args }` and the reply tells the
visitor a team member will confirm. An operator then calls:

```bash
curl -X POST http://localhost:4111/v1/actions/decide \
  -H "content-type: application/json" -H "x-api-key: ..." \
  -d '{"runId":"...","toolCallId":"...","approved":true}'
```

Declining (`"approved": false, "reason": "..."`) returns the decline reason to the
model so the conversation can continue gracefully.

**Custom API integrations:** set `NOTIFY_WEBHOOK_URL` to any endpoint (Slack
incoming webhook, Zapier/Make, your CRM) — every captured lead is POSTed there as
JSON. Add new tools in `src/mastra/tools/index.ts` and enable them in config.

---

## 7. Memory & isolation

- Thread-based history in LibSQL (`data/mastra.db`), surviving restarts.
- Addressing: `resource = "<project>:<userId>"`, `thread = "<conversation id>"`.
  Mastra enforces thread ownership — **no cross-user leakage** (tested).
- Limits are configurable: `memory.lastMessages`, semantic-recall `topK` /
  `messageRange`. Semantic recall is embedded locally (free).

---

## 8. Security

- API key auth on all non-public routes (`x-api-key` / `Bearer`), constant-time compare.
- CORS allowlist (`ALLOWED_ORIGINS`) + per-key/IP rate limiting (`RATE_LIMIT_*`).
- Request size limits, input validation (zod) on every tool and route.
- Request timeout per chat turn (`AGENT_REQUEST_TIMEOUT_MS`).
- Provider keys stay server-side — the widget only ever sees a publishable key.
- Structured JSON error logs; errors never leak stack traces to clients.

---

## 9. Deployment

### Local / single VPS (simplest)

```bash
npm run build     # production bundle
npm run start     # serve on PORT (default 4111)
```

Put it behind any reverse proxy (Caddy, nginx, Cloudflare Tunnel). Keep `data/`
on persistent storage. Use a real `AGENT_API_KEYS` value!

### Cloudflare Workers

Mastra supports building for Cloudflare; two storage/embedding swaps are required:

1. `DATABASE_URL=libsql://<your-db>.turso.io` + `DATABASE_AUTH_TOKEN=...`
   (free Turso tier — LibSQL is Cloudflare-friendly).
2. `EMBEDDER=google` (local ONNX embeddings can't run on Workers; Gemini
   embeddings have a free tier).
3. Build/deploy with Mastra's Cloudflare deployer
   (`npx mastra build --deployer cloudflare` — see
   [Mastra deployment docs](https://mastra.ai/docs/deployment)).

> The embeddable widget and REST API work identically wherever the module is hosted.

---

## 10. Testing

```bash
npm run typecheck   # TypeScript
npm test            # unit + integration (mock LLM — no API keys needed)
npm run smoke       # full HTTP smoke test (mock LLM): server boot, auth,
                    # rate limit, chat, tools, approval, restart persistence, widget
npm run smoke -- --live   # same suite against real providers (needs 1+ API key)
```

**Test hook:** `AGENT_MOCK_LLM_URL` points the whole model chain at any
OpenAI-compatible endpoint (used by the offline suite via
`tests/mock-llm-server.ts` — a deterministic mock that can emit tool calls,
streaming and approvals).

### Test results (this build)

See `TESTING.md` for the full transcript. Summary:

| Area | Status | How verified |
|---|---|---|
| Startup + LibSQL init | ✅ | smoke test boots `mastra dev`, health endpoint |
| Knowledge ingest + semantic search | ✅ | integration: pricing/services queries return right sources |
| Tool calling (search, lead, approval) | ✅ | integration + smoke (mock LLM emits real tool calls) |
| Multi-turn memory + restart persistence | ✅ | integration + smoke (restart, history intact) |
| User/thread isolation | ✅ | integration + smoke (secret in user A unseen by user B) |
| REST auth / validation / rate limit | ✅ | smoke (401/400/429 cases) |
| Widget serving | ✅ | smoke (script + embedded config) |
| Real LLM responses | ⏳ pending keys | `npm run smoke -- --live` after adding keys to `.env` |

## 11. Known limitations

- **LLM keys not provided at build time** — live-model behaviour (final wording
  quality, exact latency) should be validated with `npm run smoke -- --live`
  and one Studio conversation after you add keys.
- In-memory rate limiting — correct for one instance; for multi-instance
  deployments put rate limiting at your proxy/edge instead.
- Knowledge ingestion re-indexes everything on each run (fine for hundreds of
  docs; very large corpora would want incremental ingest).
- `fastembed` downloads a ~130 MB model on first use (one-time, cached).
- OpenRouter `:free` model ids change occasionally — if one 404s, pick a current
  free id from [mastra.ai/models](https://mastra.ai/models) in the config.
- Lead storage is a small local table — for high volume, point
  `NOTIFY_WEBHOOK_URL` at your CRM and treat the table as a log.

## 12. Troubleshooting

| Symptom | Fix |
|---|---|
| `LibSQL ... unable to open database file` | the module resolves `DATABASE_URL` to an **absolute** `file:` path automatically (the classic error came from relative paths + `mastra dev` using a different cwd). Keep `data/` writable. |
| `ENOTDIR ... mkdir '~/.config/devcert'` at startup | your `~/.config` is not a directory (some sandboxes ship it as a file). Fix: `mkdir -p ~/cfg && export XDG_CONFIG_HOME=~/cfg` (Windows uses `%LOCALAPPDATA%` and is unaffected). |
| `Missing API key` / 401 from provider | add the key named in the error to `.env` (`GROQ_API_KEY`, `GOOGLE_API_KEY`, `OPENROUTER_API_KEY`). |
| `402/429` from a provider | expected on free tiers — the chain falls back automatically; tune `maxRetries`. |
| Knowledge answers say "I don't have that information" | run `npm run ingest` after editing `knowledge/`. |
| Node version error | install Node ≥ 22.13. |
| Widget shows "could not reach the assistant" | check `x-api-key`, `ALLOWED_ORIGINS` and that `/v1/health` responds. |

---

## Repository layout

```
montolab-agent-module/
├── config/montolab.agent.json    # ← the reusable configuration
├── knowledge/                    # ← replaceable knowledge files (md/txt/pdf)
├── src/mastra/
│   ├── index.ts                  # Mastra instance (storage, agent, routes)
│   ├── agent.ts                  # instructions + model chain builder
│   ├── config.ts                 # config/env loading (zod-validated)
│   ├── memory.ts                 # memory + LibSQL storage
│   ├── leads.ts                  # lead capture store + webhook
│   ├── knowledge/                # ingest + semantic search
│   ├── tools/                    # tool registry (createTool)
│   └── server/                   # REST routes + middleware
├── widget/montolab-widget.js     # embeddable widget (standalone)
├── examples/react-integration/   # React component + docs
├── scripts/ingest.ts             # knowledge ingestion CLI
├── scripts/smoke.ts              # end-to-end smoke suite
├── tests/                        # vitest unit + integration + mock LLM
└── data/                         # runtime databases (git-ignored)
```
"# monto-agent" 
