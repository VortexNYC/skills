---
name: vortex-payments
description: 3-tier entrypoint for Vortex Payments — pick the right CLI, Remote MCP, or webhook-first integration path, navigate docs and OpenAPI reference, and load focused sub-skills for onboarding, integration, Stripe migration, and go-live.
---

# Vortex Payments

Vortex Payments is the `/v1` PayFac payments, billing, tax, and settlements API for US merchants (`https://api.vortex.nyc`, sandbox `https://api.sandbox.vortex.nyc`). Keys carry their environment (`vp_test_...` for sandbox, `vp_live_...` for production).

## 3-tier agent decision tree

Pick the tier that matches how you run:

1. **Tier 1 — Coding agents (Claude Code, Cursor, Codex, Antigravity, local terminals):** Use `@vortex-api/cli`.
   - `vortex agent setup` (`pnpm dlx @vortex-api/cli agent setup`; flags: `--status`, `--dry-run`, `--force`) — detects installed coding agents, wires Remote MCP, and installs Vortex skills.
   - `vortex onboard --save-draft` / `vortex onboard --submit --from-file -` — headless onboarding pre-fill or stdin vault submit with `missingFields` split into `agentFillable` vs `sensitivePii`.
   - `vortex search <query>`, `vortex schema <operationId>`, `vortex api <operationId> [flags]` — discover and call every OpenAPI operation (`--dry-run` works on any command).

2. **Tier 2 — Chat agents (ChatGPT, Claude, Gemini):** Connect Remote MCP `https://mcp.vortex.nyc` (sandbox: `https://mcp.sandbox.vortex.nyc`) with OAuth 2.1 browser consent.
   - Native MCP Prompts: `onboard-merchant`, `accept-first-payment`, `go-live`.
   - `onboard_merchant` tool — creates/pre-fills a merchant draft and returns the `missingFields` split plus a 1-click hosted link for sensitive PII only.
   - Code Mode `search` + `execute` — `codemode.request(...)` executes on the host so credentials never enter the sandbox.
   - Public zero-auth tools: `docs`, `search`, `compareRates`, `suggestMccCodes`.

3. **Tier 3 — Deployed / autonomous bots (Grok Bot, OpenClaw, server workers):** Connect Remote MCP `https://mcp.vortex.nyc` with `Authorization: Bearer vp_live_...` (sandbox: `https://mcp.sandbox.vortex.nyc` with `vp_test_...`) + webhook subscriptions — **zero polling**.
   - Subscribe to `merchant_account.updated`, `onboarding.*`, `sale.*`, `invoice.*`, and `payment_intent.*`.
   - Verify `Vortex-Signature` on the raw body and re-read canonical state (`GET /v1/sales/:saleId`, `GET /v1/merchant-accounts/{merchantAccountId}/state`) on each notification.

## Modular skills pack

Install all skills or pick one with `pnpm dlx skills add VortexNYC/skills` (source: `https://github.com/VortexNYC/skills`):

| Skill                        | Use when                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------- |
| `vortex-payments`            | Choosing a tier, navigating docs/OpenAPI, core conventions                                              |
| `vortex-onboard`             | Pre-filling merchant drafts, stdin vault submit, or hosted PII link                                     |
| `vortex-integrate`           | Checkout, payment intents, billing, Sale checks, webhooks, idempotency                                  |
| `vortex-migrate`             | Multi-provider migration scanner & playbooks (Lemon Squeezy, Stripe, Polar, Paddle, Chargebee, +8 more) |
| `vortex-migrate-from-stripe` | Mapping Stripe concepts/SDK calls, Shadow Webhook Mirror, PCI vault cutover, and `compareRates`         |
| `vortex-go-live`             | Sandbox → production promotion, live webhooks, $1 charge + refund proof                                 |

Install a single skill: `pnpm dlx skills add VortexNYC/skills --skill <name>`.

## Reading the docs

- Index: `https://docs.vortex.nyc/llms.txt` — every page, one line each.
- Markdown mirror: append `.md` to any docs URL (home: `https://docs.vortex.nyc/index.md`).
- Docs MCP (read, public, no key): `https://docs.vortex.nyc/mcp` — `search_docs`, `get_page`, `list_pages`, `get_navigation`.
- API MCP (operate, OAuth 2.1 or `vp_test_`/`vp_live_` bearer key): `https://mcp.vortex.nyc` (alias `https://api.vortex.nyc/mcp`). Sandbox: `https://mcp.sandbox.vortex.nyc` (alias `https://api.sandbox.vortex.nyc/mcp`).

## Workflow

1. Fetch `https://docs.vortex.nyc/llms.txt` and pick the page for the task — do not guess URLs.
2. Fetch that page's `.md` mirror and work from it.
3. For an exact endpoint contract, open `/reference/<group>/<operation>.md` or run `vortex schema <operationId>` / MCP `search`.
4. If a call fails, follow `docsUrl` in the error envelope and keep `requestId`.

## Navigation map

Start here:

- [Quickstart](https://docs.vortex.nyc/guides/quickstart.md): sign up, create an org, add a merchant, onboard.
- [Authentication](https://docs.vortex.nyc/guides/authentication.md): bearer API keys and hosted checkout tokens.
- [Sandbox & environments](https://docs.vortex.nyc/guides/sandbox.md): environment-bound `vp_test_` / `vp_live_` keys.
- [SDK quickstart](https://docs.vortex.nyc/sdk/quickstart.md): TypeScript (`@vortex-api/vortex/2026-09`), Python (`vortex-sdk`), Go (`github.com/vortexnyc/vortex-go`).

Guides (`/guides/<name>.md`):

- `merchant-onboarding` — data ownership split, requirements, approval states.
- `agent-provisioning` — anonymous `POST /v1/signup` → human claim → `promoteMerchantToLive`.
- `agent-payments` — server-to-server merchant-key payments (hosted card pages are human-only).
- `accept-a-payment`, `checkout-sessions`, `billing`, `subscriptions`, `refunds-and-disputes`.
- `document-executed-billing` — quote → order form → clickwrap acceptance → invoice/subscription.
- `webhooks`, `webhook-events`, `idempotency`, `errors`, `go-live`.
- `migrate-to-vortex`, `migrate-from-lemon-squeezy`, `migrate-from-stripe`, `migrate-from-polar`, `migrate-from-paddle`, `migrate-from-chargebee`, `migrate-away`, `how-vortex-compares`.
- `agents` — MCP servers, CLI setup, `llms.txt`, and markdown mirrors.

Reference: `https://docs.vortex.nyc/reference.md` (one page per public OpenAPI operation with curl/TS/Python samples).

## Rules that bite

- Send `Idempotency-Key` on every mutating `/v1` call; reuse the same key on retries.
- Money is integer minor units (cents); timestamps are ISO-8601 UTC.
- Never paste real keys into prompts, files, logs, or committed examples — use `vp_test_...` / `vp_live_...` placeholders.
- A `vp_test_` key cannot touch production and vice versa.
- Never handle raw card numbers or network token DPANs on merchant servers or automate hosted card pages — collect cards on `pay.vortex.nyc` or embedded Vortex Elements (`js.vortex.nyc`) to stay inside **PCI DSS SAQ-A** scope. Vaulted cards include automatic **Account Updater** (`payment_method.automatically_updated`, `lastUpdatedByAccountUpdaterAt`) and **Network Tokenization** (`networkTokenStatus`).

## Where to look

- [For agents](https://docs.vortex.nyc/guides/agents.md): MCP setup snippets and discovery surfaces.
- [API reference](https://docs.vortex.nyc/reference.md): every operation, schema, and sample.
- [llms-full.txt](https://docs.vortex.nyc/llms-full.txt): all docs pages in one file.
- [agent-readability.json](https://docs.vortex.nyc/agent-readability.json): machine-readable surface manifest.
