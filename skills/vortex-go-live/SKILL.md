---
name: vortex-go-live
description: Promote a Vortex sandbox merchant to production, verify live readiness and webhooks, run a live $1 charge + refund proof, and drop sandbox-only tooling.
---

# Vortex Go-Live Checklist

From chat/deployed agents, you can also run the native MCP Prompt `go-live` on `https://mcp.vortex.nyc`.

## 1. Promote sandbox → production

1. For agent-provisioned orgs, verify ownership is claimed first:
   `GET https://api.sandbox.vortex.nyc/v1/org/provisioning-status` → require `claimStatus: "claimed"` and `canPromoteToProduction: true`.
2. Promote the sandbox merchant (creates the production twin and mints the org's first `vp_live_...` key):
   ```bash
   curl -sS -X POST "https://api.sandbox.vortex.nyc/v1/merchant-accounts/{merchantAccountId}/promote" \
     -H "Authorization: Bearer $VORTEX_TEST_API_KEY" \
     -H "Content-Type: application/json" \
     -H "Idempotency-Key: promote_ma_sandbox_once" \
     -d '{ "environment": "sandbox", "merchantAccountId": "ma_sandbox" }'
   ```
3. Switch clients to `https://api.vortex.nyc` with `vp_live_...` (never mix `vp_test_` keys with production).
4. Verify live readiness before charging:
   - `GET https://api.vortex.nyc/v1/merchant-accounts/{ma_live}/state?environment=production&merchantAccountId={ma_live}` → confirm `canAcceptPayments: true` and status `active`.
   - `GET https://api.vortex.nyc/v1/merchant-accounts/{ma_live}/capabilities?environment=production&merchantAccountId={ma_live}` → confirm `card_payments` is active.

## 2. Register and verify production webhooks

Register your production endpoint **before** the first live charge:

```bash
curl -sS -X POST "https://api.vortex.nyc/v1/webhook-endpoints" \
  -H "Authorization: Bearer $VORTEX_LIVE_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: wh_live_endpoint_1" \
  -d '{
    "environment": "production",
    "merchantAccountId": "ma_live",
    "destinationUrl": "https://example.com/vortex/webhooks",
    "subscribedEventTypes": [
      "payment_intent.*",
      "sale.*",
      "refund.*",
      "dispute.*",
      "merchant_account.updated",
      "onboarding.*"
    ]
  }'
```

Store `VORTEX_WEBHOOK_SECRET`, verify `Vortex-Signature` on the raw request body, and deduplicate handlers on `event.id` / `deliveryId`.

## 3. Live $1 charge + refund proof

1. Create and capture a live `$1.00` charge (`amount: 100`, `currency: "USD"`) on `https://api.vortex.nyc` with `Idempotency-Key`. Save the returned `paymentId`, `saleId`, and `requestId`.
2. Confirm `status: "captured"`, verify `GET /v1/sales/:saleId` returns `paid: true` and `amountPaid: 100`, and confirm your production webhook endpoint received the signed delivery.
3. Refund the full `$1.00` immediately:
   ```bash
   curl -sS -X POST "https://api.vortex.nyc/v1/refunds?environment=production&merchantAccountId=ma_live" \
     -H "Authorization: Bearer $VORTEX_LIVE_API_KEY" \
     -H "Content-Type: application/json" \
     -H "Idempotency-Key: rf_go_live_proof_1" \
     -d '{
       "environment": "production",
       "merchantAccountId": "ma_live",
       "paymentId": "pay_live",
       "amount": 100,
       "reason": "customer_request",
       "requestedByType": "merchant",
       "requestedByRef": "go_live_proof"
     }'
   ```
4. Re-read `GET /v1/sales/:saleId` and confirm `amountRefunded: 100`. Record the charge and refund `requestId` values as proof.

## 4. Leave sandbox-only tooling behind

Remove any runtime dependency on sandbox-only endpoints before shipping:

- Test clocks (`/v1/test-clocks/*`)
- Sandbox seed / fixture payment instruments
- Sandbox webhook test deliveries

Keep `requestId` from responses and errors for fast support correlation, and retry `rate_limited` / 5xx responses with exponential backoff using the same `Idempotency-Key`.

## References

- [Go-live checklist](https://docs.vortex.nyc/guides/go-live.md)
- [Refunds & disputes](https://docs.vortex.nyc/guides/refunds-and-disputes.md)
- [Webhooks](https://docs.vortex.nyc/guides/webhooks.md)
