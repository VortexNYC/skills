---
name: vortex-payments
description: Navigate the Vortex Payments docs — guides, SDK pages, and the OpenAPI reference — for payments, billing, checkout, receipts, and webhooks. Use when a task touches the Vortex Payments API, SDKs, webhooks, or merchant onboarding, or when you need the current docs URL for a Vortex Payments topic.
---

# Vortex Payments docs

Vortex Payments is the public product boundary for US merchants on Vortex-owned payment infrastructure: a `/v1` REST API at `https://api.vortex.nyc`, generated TypeScript/Python/Go SDKs, hosted checkout and pay links, and outbound webhooks. The docs are built to be read by agents: every page is served as Markdown and indexed in `llms.txt`.

## Reading the docs

- Index: https://vortex.nyc/payments/docs/llms.txt — every page, one line each.
- Any page as Markdown: append `.md` to its URL. The home page is https://vortex.nyc/payments/docs/index.md.
- Docs MCP (read, public, no key): https://vortex.nyc/payments/docs/mcp — tools `search_docs`, `get_page`, `list_pages`, `get_navigation`.
- API MCP (operate, needs a bearer key): https://api.vortex.nyc/mcp — typed tools for the merchant API; every call is a real authenticated API call. Authenticate with a `vp_test_...` or `vp_live_...` key; the key carries its environment, so a sandbox key cannot touch production. Never paste a real key into prompts, files, tickets, logs, or committed examples — use `vp_test_...` placeholders.

## Workflow

1. Fetch `llms.txt` and pick the page for the task. Do not guess URLs.
2. Fetch that page's `.md` mirror and work from it.
3. For a specific endpoint, go to the reference page for that operation — it carries runnable curl/TypeScript/Python samples.
4. If a call fails, the error envelope's `docsUrl` links back to the relevant docs section.

## Navigation map

Start here:

- [Quickstart](https://vortex.nyc/payments/docs/guides/quickstart.md): sign up, create an organization, add a merchant, onboard.
- [Authentication](https://vortex.nyc/payments/docs/guides/authentication.md): bearer API keys and hosted checkout tokens.
- [Sandbox & environments](https://vortex.nyc/payments/docs/guides/sandbox.md): the key carries the environment — `vp_test_` is sandbox-only.
- [SDK quickstart](https://vortex.nyc/payments/docs/sdk/quickstart.md): first merchant + onboarding-link call in TypeScript, Python, or Go.

Guides (`/guides/<name>.md`):

- `merchant-onboarding` — underwriting data, requirements, approval states.
- `migrate-to-vortex` / `migrate-away` — coming from Stripe; leaving Vortex.
- `billing` — customers, invoices, checkout, money amounts.
- `document-executed-billing` — quote → order form → clickwrap acceptance → invoice/subscription.
- `agent-provisioning` — zero-to-claimed agent provisioning (`POST /v1/signup` → human claim → `getOrgProvisioningStatus` → `promoteMerchantToLive`), capability matrix, and abuse controls.
- `agent-payments` — server-to-server merchant-key payments for AI agents; hosted card pages are human-only.
- `agents` — MCP servers, `llms.txt`, markdown mirrors in detail.
- `webhooks` — `Vortex-Signature` verification on the raw body, delivery handling.
- `idempotency` — `Idempotency-Key` on every mutating call; retries return the original result.
- `errors` — the shared error envelope and `docsUrl`.
- `sandbox`, `how-vortex-compares` — environments; PayFac vs PSP vs merchant of record.

SDK pages (`/sdk/<name>.md`): `quickstart`, `typescript`, `python`, `go` — install commands, dated API surface `2026-09`, retry/idempotency/pagination behavior.

Reference: https://vortex.nyc/payments/docs/reference.md — one page per public OpenAPI operation with request/response schemas and code samples; group pages under `/reference/<group>/<operation>.md`.

## Rules that bite

- Mutating calls require `Idempotency-Key`; the SDKs generate one constant across retries.
- Money is integer minor units; dates are ISO-8601 UTC.
- A `vp_test_` key cannot touch production and vice versa — there is no environment flag to misconfigure.
- For money movement from an agent, use the `/v1` API with a merchant key — do not automate the hosted card page.

## Where to look

- [For agents](https://vortex.nyc/payments/docs/guides/agents.md): MCP setup snippets for Claude Code, Cursor, Codex.
- [API reference](https://vortex.nyc/payments/docs/reference.md): every operation, schemas, samples.
- [llms-full.txt](https://vortex.nyc/payments/docs/llms-full.txt): all pages in one file.
- [agent-readability.json](https://vortex.nyc/payments/docs/agent-readability.json): machine-readable manifest of every agent surface.
