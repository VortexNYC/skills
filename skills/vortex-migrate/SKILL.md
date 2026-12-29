---
name: vortex-migrate
description: Multi-provider migration playbook for moving off Lemon Squeezy (March 31, 2027 sunset), Stripe, Polar, Paddle, Chargebee, Orb, Metronome, Sequence, Square, Braintree, Recurly, PayPal, Lago, Dodo Payments, Whop, or Creem onto Vortex Payments.
---

# Migrate to Vortex Payments (All Supported Providers)

Use this skill when migrating an existing payments or billing integration onto Vortex Payments (`https://api.vortex.nyc`, sandbox `https://api.sandbox.vortex.nyc`). Always start in sandbox (`vp_test_...`), preserve incumbent IDs via `externalCustomerRef` on `PUT /v1/customers` and `metadata.sourceId`, send `Idempotency-Key` on every mutating call, and move stored payment credentials last.

## 1. Scan the repository first (all 16 supported providers)

Run the published CLI scanner against the target repo or monorepo:

```bash
pnpm dlx @vortex-api/cli migrate scan . --json --output migration-plan.json
```

Supported providers detected by `vortex migrate scan`:

- **Dedicated migration guides published:** `lemon_squeezy`, `stripe`, `polar`, `paddle`, `chargebee`
- **Additional scanner & importer providers:** `orb`, `metronome`, `sequence`, `square`, `braintree`, `recurly`, `paypal`, `lago`, `dodo_payments`, `whop`, `creem`

If the GitHub Migration App is linked, fetch the synced living plan (also available via MCP resource `vortex://migration/plan`):

```bash
pnpm dlx @vortex-api/cli migrate plan --format markdown
```

## 2. Estimate fee savings with `compareRates`

Compare current published processing or Merchant of Record fees against Vortex (**2.9% + 30¢** online/invoicing, **2.6% + 15¢** in-person, **0.8% + 25¢** ACH capped at $10; no monthly fee) via zero-auth `POST /v1/compare` or MCP `compareRates` on `https://mcp.vortex.nyc`:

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

Pass `"currentRate": { "basisPoints": 500, "fixedFeeCents": 50 }` for Lemon Squeezy or Paddle MoR, or `{ "basisPoints": 400, "fixedFeeCents": 40 }` for Polar MoR.

## 3. Pick the provider playbook

| Source provider                                                                                              | Guide (`.md` mirror)                                                                          | Key migration specifics                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lemon Squeezy**                                                                                            | [migrate-from-lemon-squeezy.md](https://docs.vortex.nyc/guides/migrate-from-lemon-squeezy.md) | **March 31, 2027 sunset** — MoR (5% + 50¢) → PayFac (2.9% + 30¢), license keys → entitlements & `/v1/license-keys` (`key_short` only, never raw keys), tax profile setup                                                                                                                                          |
| **Stripe**                                                                                                   | [migrate-from-stripe.md](https://docs.vortex.nyc/guides/migrate-from-stripe.md)               | Read-only `rk_*` import (`POST /v1/migrations/stripe/import`), zero-charge Shadow Webhook Mirror (`POST /v1/migrations/stripe/shadow` & `GET /v1/migrations/stripe/shadow/status`), PCI Level 1 vault cutover (`vortex migrate stripe checklist` / `import-vault-mapping`), 1-line `@vortex-api/better-auth` swap |
| **Polar**                                                                                                    | [migrate-from-polar.md](https://docs.vortex.nyc/guides/migrate-from-polar.md)                 | MoR (4% + 40¢) → PayFac (2.9% + 30¢), benefits → entitlements & wallets, meters (`POST /v1/meters` + `POST /v1/usage-events`), 1-line `@vortex-api/better-auth` swap                                                                                                                                              |
| **Paddle**                                                                                                   | [migrate-from-paddle.md](https://docs.vortex.nyc/guides/migrate-from-paddle.md)               | MoR (5% + 50¢) → PayFac (2.9% + 30¢), `taxBehavior: "inclusive" \| "exclusive"` on invoices/tax quotes, multi-currency USD/CAD overrides, customer portal links                                                                                                                                                   |
| **Chargebee**                                                                                                | [migrate-from-chargebee.md](https://docs.vortex.nyc/guides/migrate-from-chargebee.md)         | Item families, tiered/package prices, coupons, customer balances (`POST /v1/customers/{customerId}/balance/grant`), credit notes (`POST /v1/credit-notes`), dunning campaigns, multi-item subscriptions                                                                                                           |
| **Orb / Metronome / Sequence / Square / Braintree / Recurly / PayPal / Lago / Dodo Payments / Whop / Creem** | [migrate-to-vortex.md](https://docs.vortex.nyc/guides/migrate-to-vortex.md)                   | Use `vortex migrate scan` + upsert APIs (`PUT /v1/customers`, `/v1/products`, `/v1/prices`, `/v1/meters`, `/v1/usage-events`, `/v1/subscriptions`)                                                                                                                                                                |

## 4. Key execution rules

1. **Preserve incumbent IDs:** Always pass `externalCustomerRef` on `PUT /v1/customers` and record original IDs in `metadata.sourceId`.
2. **Never copy secret credentials or raw license keys:** Never use live Stripe `sk_live_*` keys (require read-only `rk_test_*` / `rk_live_*` exported via `STRIPE_RESTRICTED_KEY`, never `--stripe-key` in argv). For Lemon Squeezy license keys, store only `key_short` prefixes in metadata — never raw serials.
3. **Avoid double-charges:** Import active subscriptions in `collectionMode: "manual"` until PCI vault transfers finish or customers re-enter cards via `POST /v1/customers/{customerId}/portal-links`.
4. **Verify Stripe parity in shadow mode:** Confirm `processorChargesInitiated: 0` and `parityMismatchCount: 0` via `GET /v1/migrations/stripe/shadow/status`.
5. **Handle MoR → PayFac tax ownership:** For Lemon Squeezy, Polar, and Paddle, configure `PUT /v1/merchant-accounts/{merchantAccountId}/tax-profile` and pass `taxBehavior: "inclusive" | "exclusive"` on quotes/invoices.
6. **Swap Better Auth in one line:** For `@better-auth/stripe` and `@polar-sh/better-auth`, replace with `@vortex-api/better-auth` (`vortex()` + `vortexClient()`). Existing `stripeCustomerId` columns stay untouched and backfill `vortexCustomerId` lazily; `/vortex/webhook` verifies both `Vortex-Signature` and Standard Webhooks headers.
7. **Always use exact OpenAPI paths:** Usage ingestion is `POST /v1/usage-events` (not `/v1/usage/events`).

## 5. Verify in 1 command

```bash
# General catalog & subscriptions check
pnpm dlx @vortex-api/cli billing catalog get --merchant-account-id ma_demo && pnpm dlx @vortex-api/cli billing subscriptions list

# Stripe shadow mirror + vault readiness
pnpm dlx @vortex-api/cli api getStripeShadowStatus --merchant-account-id ma_demo && pnpm dlx @vortex-api/cli migrate stripe checklist --json
```

## References

- [Migrate to Vortex](https://docs.vortex.nyc/guides/migrate-to-vortex.md)
- [Migrate from Lemon Squeezy](https://docs.vortex.nyc/guides/migrate-from-lemon-squeezy.md)
- [Migrate from Stripe](https://docs.vortex.nyc/guides/migrate-from-stripe.md)
- [Migrate from Polar](https://docs.vortex.nyc/guides/migrate-from-polar.md)
- [Migrate from Paddle](https://docs.vortex.nyc/guides/migrate-from-paddle.md)
- [Migrate from Chargebee](https://docs.vortex.nyc/guides/migrate-from-chargebee.md)
- [How Vortex compares](https://docs.vortex.nyc/guides/how-vortex-compares.md)
- [Migrate away](https://docs.vortex.nyc/guides/migrate-away.md) (no lock-in)
