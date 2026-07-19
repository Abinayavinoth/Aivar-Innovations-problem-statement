# Agent Budget Controller — PS-8.1 (Unit 8: Cost & Resource Governance)

A production-deployed **LLM budget enforcement gateway**. AI agents call this
gateway instead of the Anthropic API directly. Every request is pre-checked
against **team, agent, and session budgets**, metered from **real token usage**
returned by the provider, and recorded as a **governance event**. Enforcement
happens *before* the spend occurs — not on next month's bill.

## What it does (mapped to the problem statement)

| PS-8.1 requirement | Implementation |
|---|---|
| Budget config at 3 levels (team / agent / session) | `PUT /admin/budgets` — monthly USD per team and agent, USD per session |
| Metering layer intercepting every LLM call | `POST /v1/messages` proxy; cost computed from the provider's `usage` field via a per-model pricing table (`src/pricing.js`) |
| 80% warning | `budget_warning_80pct` event + `X-Budget-Warning` response header |
| 100% hard block | HTTP 429 `budget_exhausted` before the upstream call is made |
| Session budget closes session | Session marked closed; all further calls in it rejected |
| Real-time dashboard | `/dashboard` — spend vs. limit bars for teams/agents/sessions + live governance event feed (2s refresh) |
| Model substitution on budget pressure | Per-agent premium-model budget; when exhausted, requests for the preferred model are transparently rerouted to the cheaper fallback (e.g. Sonnet → Haiku) instead of hard-blocked |
| **Bonus:** runaway agent detector | If an agent spends more than a configured % of its monthly budget within one hour, it is **paused for human review**; `POST /admin/resume` reactivates it |

Production-readiness boxes: deployed on Cloudflare Workers (cloud, globally
distributed), **concurrent-safe state** via a Durable Object (all budget
updates are serialized, so parallel agents cannot race the counter), persisted
state (survives restarts), usable HTTP API, structured logging (`wrangler
tail`), `/health` endpoint, error handling, and a **real LLM provider**
(Anthropic API) with an optional zero-cost mock mode for testing.

## Architecture

```
 Agent 1 ─┐
 Agent 2 ─┼── POST /v1/messages ──► Cloudflare Worker (gateway)
 Agent 3 ─┘   x-gateway-key            │ 1. precheck ─────► Durable Object
              x-agent-id               │    (block / allow /   "BudgetController"
              x-session-id             │     substitute model)  · budgets & spend
                                       │ 2. forward ──► Anthropic API (real usage)
                                       │ 3. record cost ─► Durable Object
                                       ▼                       · events, warnings,
              response + budget headers                          session close,
                                                                 runaway pause
 Admin ── /admin/budgets /admin/status /admin/events /admin/resume
 Browser ── /dashboard  (live bars + governance event feed)
```

Key design choices:

- **Single Durable Object as the ledger.** Durable Objects process requests
  one at a time, which makes budget accounting correct under concurrency
  without locks or transactions — the exact failure mode of the "50,000 calls
  overnight" scenario in the problem statement.
- **Enforce-then-meter.** Budgets are checked *before* forwarding (fail
  closed), and actual cost is recorded *after* from the provider's own token
  counts (accurate, not estimated). A single in-flight request can overshoot a
  limit by at most one call — an accepted, documented tolerance.
- **Agents never hold the real API key.** Only the gateway has it (Workers
  secret). Agents authenticate with a gateway key — key centralization is
  itself a governance win.

## Step-by-step execution

### 0. Prerequisites
- Node.js 18+, a free Cloudflare account, an Anthropic API key
  (optional — mock mode works without one).

### 1. Install
```bash
cd agent-budget-controller
npm install
npx wrangler login        # first time only
```

### 2. Local smoke test (free, no API key needed)
```bash
# set MOCK_MODE = "1" in wrangler.toml, then:
npx wrangler dev
# in another terminal:
curl http://localhost:8787/health
```

### 3. Deploy to the cloud
```bash
bash deploy.sh
# prompts for: Anthropic API key, an admin key you choose, a gateway key you choose
```
Or manually:
```bash
npx wrangler secret put ANTHROPIC_API_KEY
npx wrangler secret put ADMIN_KEY
npx wrangler secret put GATEWAY_KEY
npx wrangler deploy
```
Note the deployed URL, e.g. `https://agent-budget-controller.<subdomain>.workers.dev`.

### 4. Run the full demo (all success criteria)
```bash
export GATEWAY_URL=https://agent-budget-controller.<subdomain>.workers.dev
export ADMIN_KEY=<your admin key>
export GATEWAY_KEY=<your gateway key>
bash demo/demo.sh
```
Open `$GATEWAY_URL/dashboard` in a browser (enter the admin key) **before**
running the demo so the bars and events update live on screen — this is the
shot for the video. Demo budgets are cents-scale; the whole run costs under
$0.05 of API credit.

### 5. Observe logs (production observability)
```bash
npx wrangler tail
```

## API reference

- `POST /v1/messages` — Anthropic-compatible. Extra headers required:
  `x-gateway-key`, `x-agent-id`, `x-session-id`. Responses add
  `x-model-used`, `x-substituted`, `x-budget-agent-spend`,
  `x-budget-warning`, etc. Blocked calls return HTTP 429 with a
  machine-readable reason.
- `PUT /admin/budgets` — set budgets (see `demo/demo.sh` for the payload shape).
- `GET /admin/status` — full spend vs. limit snapshot (drives the dashboard).
- `GET /admin/events?limit=N` — governance event log.
- `POST /admin/reset` — clear state (`{"keep_config": true|false}`).
- `POST /admin/resume` — `{"agent_id": "..."}` reactivates a runaway-paused agent.
- `GET /health`, `GET /dashboard`.

All admin routes require `x-admin-key` (or `?key=` for the dashboard's fetch).

## Notes & limitations

- Pricing table in `src/pricing.js` is prefix-matched per model family; update
  it if provider prices change.
- One in-flight request can exceed a limit by its own cost (enforce-then-meter
  tolerance); a streaming-aware pre-estimation layer would tighten this.
- Multi-provider support (OpenAI adapter) is a straight extension: the ledger
  is provider-agnostic — only the forwarding step and pricing table change.
- Cloudflare Workers was chosen for deployment speed and globally consistent
  Durable Object state. The same code maps 1:1 to AWS: Lambda + API Gateway
  for the proxy, DynamoDB (conditional writes) for the ledger.

## Submission checklist (per the assessment brief)

- [ ] Zip this folder (exclude `node_modules/`) — do **not** publish to
      GitHub/LinkedIn/social media (explicitly prohibited by the brief).
- [ ] 5–8 min video: demo first (dashboard + `demo/demo.sh` running), then
      architecture walk-through.
- [ ] PDF write-up: problem, architecture diagram, how it works, comparison
      to market tools (LiteLLM budgets, Helicone, provider-native spend
      limits) and what this adds (session-level budgets, model substitution
      as governance, runaway pause with human-in-the-loop resume).
- [ ] Include README + `deploy.sh` so reviewers can verify independently.
