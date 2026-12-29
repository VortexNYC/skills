---
name: vortex-migrate-from-stripe
description: Migrate from Stripe to Vortex Payments — run compareRates first, map Stripe concepts and SDK calls to Vortex equivalents, and execute an incremental zero-downtime cutover.
---

# Migrate from Stripe to Vortex

Migrate incrementally: stand up sandbox, mirror catalog and customer IDs, run webhooks in parallel, route new traffic first, and transfer vaulted cards last.

## 1. Run `compareRates` first

Compare your current processing fees against Vortex's published flat rates (2.9% + 30¢ online/invoicing, 2.6% + 15¢ in-person, 0.8% + 25¢ ACH capped at $10; no monthly fee) via zero-auth `POST /v1/compare`, the SDK, or MCP `compareRates` on `https://mcp.vortex.nyc`:

```bash
curl -sS -X POST "https://api.vortex.nyc/v1/compare" \
  -H "Content-Type: application/json" \
  -d '{
    "processor": "stripe",
    "channel": "online",
    "monthlyVolumeCents": 5000000,
    "avgTicketCents": 12500
  }'
```

Optional override: pass `"currentRate": { "basisPoints": 290, "fixedFeeCents": 30 }` to compare against your negotiated effective rate.

## 2. Import catalog, coupons, customers & subscriptions with a read-only `rk_*` key

Create a read-only Restricted Key (`rk_live_*` or `rk_test_*`) at [https://dashboard.stripe.com/apikeys/create](https://dashboard.stripe.com/apikeys/create) with **Read** permissions for Products, Prices, Coupons, Customers, and Subscriptions. Full live secret keys (`sk_live_*`) are rejected. Export the key as `STRIPE_RESTRICTED_KEY` rather than passing it in CLI arguments.

- **API:** `POST /v1/migrations/stripe/import` with `{ stripeKey: "$STRIPE_RESTRICTED_KEY", merchantAccountId: "ma_...", dryRun: true }`
- **CLI:** `STRIPE_RESTRICTED_KEY=rk_... vortex migrate stripe --dry-run --merchant-account-id ma_...` (drop `--dry-run` to apply)
- **MCP:** `import_stripe_account` (requires auth; supports `dryRun: true`)

Every run returns a `parityReport` with per-resource counts, loud `primitiveGaps` (metered/tiered prices, repeating/forever coupons, `past_due` subscriptions, unsupported currencies), and estimated monthly fee savings vs. Stripe (`2.9% + 30¢` + `0.7%` Billing + `0.5%` Tax). Re-runs are idempotent and produce zero duplicates.

## 3. Concept & SDK mapping

| Stripe                                 | Vortex Payments                                                                       |
| -------------------------------------- | ------------------------------------------------------------------------------------- |
| `sk_test_...` / `sk_live_...`          | `vp_test_...` / `vp_live_...` (environment is bound to the key)                       |
| `stripe.customers.create(...)`         | `PUT /v1/customers` (upsert keyed on your existing ID)                                |
| `stripe.products` / `stripe.prices`    | `POST /v1/products` and `POST /v1/prices`                                             |
| `stripe.checkout.sessions.create(...)` | `POST /v1/checkout/sessions` (`checkoutUrl` + `token` returned once)                  |
| `stripe.paymentIntents.create(...)`    | `POST /v1/payment-intents` (`captureMode: "automatic" \| "manual"`)                   |
| `stripe.subscriptions.*`               | `/v1/subscriptions` (previewable item changes)                                        |
| `stripe.invoices.*`                    | `/v1/invoices` (draft, finalize, collect, void, uncollectible)                        |
| `stripe.refunds.create(...)`           | `POST /v1/refunds` (track returned `refundId`)                                        |
| `stripe.webhooks.constructEvent(...)`  | `handleVortexWebhookRequest` / `verifyVortexWebhook` (`Vortex-Signature` on raw body) |
| Payment Element                        | `vortex.js` + `<VortexPaymentElement>` (hosted card entry)                            |
| Connect accounts                       | `/v1/merchant-accounts` (onboarding, capabilities, readiness)                         |
| `idempotencyKey` option                | `Idempotency-Key` HTTP header                                                         |

All money amounts remain integer minor units (cents).

## 4. Scan repo, Shadow Webhook Mirror, PCI vault cutover & Better Auth swap

- **Repo scanner & living plan:** Run `pnpm dlx @vortex-api/cli migrate scan . --json --output migration-plan.json` (detects all 13 supported providers: `stripe`, `lemon_squeezy`, `polar`, `paddle`, `chargebee`, `orb`, `metronome`, `sequence`, `square`, `braintree`, `recurly`, `paypal`, `lago`). Fetch the synced GitHub living plan with `pnpm dlx @vortex-api/cli migrate plan --format markdown` or MCP resource `vortex://migration/plan`.
- **Shadow Webhook Mirror (zero-charge live parity):** Call `POST /v1/migrations/stripe/shadow` (`configureStripeShadowWebhook`) to mint an encrypted `whsec_...` secret and `/webhooks/stripe-shadow/{merchantAccountId}` URL, then verify parity via `GET /v1/migrations/stripe/shadow/status` (`getStripeShadowStatus`) confirming `processorChargesInitiated: 0` and `parityMismatchCount: 0`.
- **PCI Level 1 PAN vault cutover:** Run `pnpm dlx @vortex-api/cli migrate stripe checklist --merchant-account-id ma_demo` (~10 business day Stripe export SLA; exports `card`, `us_bank_account`, `sepa_debit`, `apple_pay`, `google_pay`; flags unexportable Stripe `link` for re-capture). Apply the mapping file with `pnpm dlx @vortex-api/cli migrate stripe import-vault-mapping --file mapping.csv --merchant-account-id ma_demo --apply --send-link-recapture-emails` (`POST /v1/migrations/stripe/import-vault-mapping`).
- **1-line `@vortex-api/better-auth` swap:** Replace `stripe()` from `@better-auth/stripe` with `vortex()` from `@vortex-api/better-auth`. Existing `stripeCustomerId` columns stay untouched and `vortexCustomerId` backfills automatically on first lookup.

## 5. Incremental cutover order

1. **Stand up sandbox (`vp_test_...`).** Use `https://api.sandbox.vortex.nyc` or `pnpm dlx @vortex-api/cli signup`.
2. **Mirror catalog.** Create matching products and prices on `/v1/products` and `/v1/prices`, then verify by listing.
3. **Upsert customers with existing Stripe IDs.** `PUT /v1/customers` accepts your existing identifier so no ID-mapping table is required.
4. **Run webhooks in parallel.** Register the Shadow Webhook Mirror (and your own Vortex webhook endpoint); verify `Vortex-Signature` and confirm parity on `sale.*`, `invoice.*`, and `payment_intent.*`.
5. **Move new activity before old.** Route new signups and one-off charges to Vortex while legacy subscriptions continue on Stripe.
6. **Transfer vaulted card credentials last.** Card vault transfers are coordinated provider-to-provider (~10 business day SLA). Migrated billing accounts stay in manual collection until credentials finish transferring and auto-collection is enabled.

## Other supported providers

For non-Stripe migrations, use the `vortex-migrate` skill and dedicated guides:

- [Migrate from Lemon Squeezy](https://docs.vortex.nyc/guides/migrate-from-lemon-squeezy.md) (March 31, 2027 sunset)
- [Migrate from Polar](https://docs.vortex.nyc/guides/migrate-from-polar.md)
- [Migrate from Paddle](https://docs.vortex.nyc/guides/migrate-from-paddle.md)
- [Migrate from Chargebee](https://docs.vortex.nyc/guides/migrate-from-chargebee.md)

## References

- [Migrate from Stripe](https://docs.vortex.nyc/guides/migrate-from-stripe.md)
- [Migrate to Vortex](https://docs.vortex.nyc/guides/migrate-to-vortex.md)
- [Migrate away](https://docs.vortex.nyc/guides/migrate-away.md) (no lock-in)
- [How Vortex compares](https://docs.vortex.nyc/guides/how-vortex-compares.md)
