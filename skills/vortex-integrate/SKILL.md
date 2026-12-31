---
name: vortex-integrate
description: Integrate Vortex Payments checkout, payment intents, billing, canonical Sale status checks, idempotency, and verified webhooks in Next.js, Express, or Cloudflare Workers using the official SDKs and CLI.
---

# Vortex Integration

Build and verify in sandbox (`vp_test_...` → `https://api.sandbox.vortex.nyc`) before switching to production (`vp_live_...` → `https://api.vortex.nyc`).

## 1. Install SDK & scaffold

- TypeScript: `pnpm add @vortex-api/vortex` (import dated surface `@vortex-api/vortex/2026-09`)
- Python: `pip install vortex-sdk`
- Go: `go get github.com/vortexnyc/vortex-go`
- Scaffold webhook adapter: `pnpm dlx @vortex-api/cli quickstart init --target-dir . --adapter next|express|worker`
- Discover any endpoint: `vortex search <query>` → `vortex schema <operationId>` → `vortex api <operationId> --dry-run`

## 2. Core API conventions

- **Idempotency:** Send `Idempotency-Key` on every mutating request (`POST`, `PUT`, `PATCH`, `DELETE`). Reuse the same key when retrying the same logical write.
- **Money & time:** Integer minor units (cents for `USD`). Timestamps are ISO-8601 UTC.
- **Pagination:** Keyset pagination with `?limit=` (max 100) and `?cursor=` from `nextCursor`.
- **PCI SAQ-A boundary:** Merchants using hosted checkout (`pay.vortex.nyc`) or embedded `vortex.js` / `<VortexPaymentElement>` (`js.vortex.nyc`) stay in minimal **PCI DSS SAQ-A** scope. Raw PANs, CVVs, and network token DPANs never enter merchant servers, browser DOM, API responses, or webhooks — only safe metadata (`last4`, `expiryMonth`, `expiryYear`, `networkTokenStatus`, `lastUpdatedByAccountUpdaterAt`).
- **Retention primitives:** Vaulted cards are automatically enrolled in **Account Updater** and track **Network Tokenization** via `networkTokenStatus` (`active`, `suspended`, `deleted`, `inactive`, `not_enrolled`). Subscribe to `payment_method.automatically_updated` to react to silent card refreshes (previous vs. new `last4`/`expiryMonth`/`expiryYear` and `lastUpdatedByAccountUpdaterAt`) with zero customer re-entry.

## 3. Checkout, charges, and billing

- **Hosted checkout (`POST /v1/checkout/sessions`):** Supports `mode: "payment"` (open invoices) or `"subscription"`. Persist `checkoutUrl` and `token` from the create response immediately — they are bearer secrets returned once only (`GET` and replays return `null`).
- **Card-not-present charges (`POST /v1/payment-intents`):** Pass `amount`, `currency`, `captureMode: "automatic" | "manual"`, `paymentMethodId`, and `customerProfileId`. Follow `canCapture`, `canCancel`, `canRetry`, and `nextStep` rather than guessing from status alone.
- **Billing primitives:** Upsert customers with your own ID via `PUT /v1/customers`; manage `/v1/products`, `/v1/prices`, `/v1/subscriptions`, `/v1/invoices`, and metered `/v1/usage-events`.
- **Check whether a sale is paid:** Read the canonical `Sale` aggregate via `GET /v1/sales/:saleId` (`getSale`) — or find it via `listSales` (`GET /v1/sales?source=...&sourceId=...`). Inspect `paid`, `status`, `amountRemaining`, `amountPaid`, and `amountRefunded`. On any `sale.*` webhook, re-read `GET /v1/sales/:saleId`.

## 4. Register & verify webhooks

Register an endpoint with `POST /v1/webhook-endpoints` (`environment`, `merchantAccountId`, `destinationUrl`, `subscribedEventTypes`) and store the returned `whsec_...` secret as `VORTEX_WEBHOOK_SECRET`.

Always verify `Vortex-Signature` against the **raw request body** before parsing JSON, and make writes idempotent on `event.id` / `context.deliveryId`.

### Next.js App Router (`app/vortex/webhooks/route.ts`)

```ts
import { handleVortexWebhookRequest } from "@vortex-api/vortex/2026-09";

export async function POST(request: Request) {
  return handleVortexWebhookRequest({
    request,
    secret: process.env.VORTEX_WEBHOOK_SECRET!,
    async onEvent(event, context) {
      await recordVortexEvent({
        eventId: event.id,
        deliveryId: context.deliveryId,
        type: event.type,
        payload: event,
      });
    },
  });
}
```

### Express (`src/vortex-webhooks.ts`)

```ts
import { handleVortexWebhookPayload } from "@vortex-api/vortex/webhooks";
import express from "express";

const app = express();
const firstHeader = (v: string | readonly string[] | undefined) =>
  Array.isArray(v) ? (v[0] ?? null) : (v ?? null);

app.post(
  "/vortex/webhooks",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const response = await handleVortexWebhookPayload({
      payload: req.body.toString("utf8"),
      signatureHeader: firstHeader(req.headers["vortex-signature"]),
      deliveryId: firstHeader(req.headers["vortex-delivery-id"]),
      eventId: firstHeader(req.headers["vortex-event-id"]),
      secret: process.env.VORTEX_WEBHOOK_SECRET!,
      async onEvent(event, context) {
        await recordVortexEvent({
          eventId: event.id,
          deliveryId: context.deliveryId,
          type: event.type,
          payload: event,
        });
      },
    });
    res.status(response.status);
    response.headers.forEach((value, key) => res.setHeader(key, value));
    res.send(Buffer.from(await response.arrayBuffer()));
  }
);
```

### Cloudflare Workers (`src/webhooks.ts`)

```ts
import { handleVortexWebhookRequest } from "@vortex-api/vortex/webhooks";

export default {
  async fetch(
    request: Request,
    env: { VORTEX_WEBHOOK_SECRET: string }
  ): Promise<Response> {
    const url = new URL(request.url);
    if (request.method !== "POST" || url.pathname !== "/vortex/webhooks") {
      return new Response("Not found", { status: 404 });
    }
    return handleVortexWebhookRequest({
      request,
      secret: env.VORTEX_WEBHOOK_SECRET,
      async onEvent(event, context) {
        await recordVortexEvent({
          eventId: event.id,
          deliveryId: context.deliveryId,
          type: event.type,
          payload: event,
        });
      },
    });
  },
};
```

For localhost tests, sign synthetic payloads with `generateVortexWebhookTestHeader({ payload, secret })` from `@vortex-api/vortex/2026-09`.

## References

- [Accept a payment](https://docs.vortex.nyc/guides/accept-a-payment.md)
- [Customers & payment methods](https://docs.vortex.nyc/guides/customers-and-payment-methods.md) (Account Updater, Network Tokenization & PCI SAQ-A)
- [Checkout sessions](https://docs.vortex.nyc/guides/checkout-sessions.md)
- [Webhooks](https://docs.vortex.nyc/guides/webhooks.md) & [Webhook events](https://docs.vortex.nyc/guides/webhook-events.md)
- [Idempotency](https://docs.vortex.nyc/guides/idempotency.md)
