---
name: vortex-onboard
description: Onboard a Vortex merchant account cleanly — pre-fill non-sensitive fields, inspect missingFields split into agentFillable vs sensitivePii, then either submit headlessly via stdin from a vault or hand the founder a 1-click hosted link for sensitive PII only.
---

# Vortex Merchant Onboarding

Never send raw EIN, SSN/DOB, or settlement bank details through argv, disk files, or chat history.

## 1. Data ownership split

Onboarding data lives on two resources:

- **Merchant account** (`POST` / `PATCH /v1/merchant-accounts`): product profile (`displayName`, `legalEntityType`, `country`, `merchantMode`, `defaultCurrency`, `mcc`, `url`, `maxTransactionAmount`, `businessPhone`, `associatedIdentities`, `underwriting`).
- **Org legal entity** (`PUT /v1/org/legal-entity`, requires `Idempotency-Key` header): legal/KYC/bank fields (`firstName`, `lastName`, `dateOfBirth`, `personalAddress`, `incorporationDate`, `taxId`, `businessTaxId`, `businessAddress`, `doingBusinessAs`, `email`, `phone`, `principalPercentageOwnership`, `annualCardVolume`, `hasAcceptedCreditCardsPreviously`, `settlementBankAccount`).

`PATCH /v1/merchant-accounts/{merchantAccountId}` rejects legal fields with `legal_fields_are_org_owned` — write them to `PUT /v1/org/legal-entity` instead.

## 2. Check the readiness split

Call `GET /v1/merchant-accounts/{merchantAccountId}/onboarding/readiness` to inspect `ready`, `invalidFields`, and `missingFields` split into:

- `agentFillable`: business name, URL, MCC, address, email, phone, DBA, underwriting volume estimates, description, refund policy.
- `sensitivePii`: `businessTaxId`, `taxId`, `dateOfBirth`, `settlementAccountNumber`, `settlementBankCode`.

## 3. Choose your onboarding path

### Path A — Coding agent + vault stdin (zero browser)

Pre-fill the draft first, inspect `missingFields`, then pipe the complete payload from a secret vault (for example `op`) via stdin (`--from-file -`) so secrets never hit argv, disk, or chat transcripts:

```bash
# 1. Create or update draft and return readiness split + onboardingUrl
cat <<'EOF' | pnpm dlx @vortex-api/cli onboard --save-draft --from-file -
{
  "name": "Acme LLC",
  "url": "https://acme.example",
  "businessDescription": "B2B SaaS platform",
  "businessAddress": { "line1": "123 Main St", "city": "New York", "region": "NY", "postalCode": "10001", "country": "US" }
}
EOF

# 2. Submit complete underwriting payload straight from a vault via stdin
op read "op://Agents/Acme-Underwriting/payload.json" \
  | pnpm dlx @vortex-api/cli onboard --submit --from-file - --merchant-account-id ma_...
```

Always pass `--merchant-account-id ma_...` on follow-up calls so iterative `save-draft` → `submit` reuses the existing draft merchant.

### Path B — Chat / interactive agent (1-click hosted link for sensitive PII only)

1. Call MCP `onboard_merchant` (or invoke the native MCP Prompt `onboard-merchant`) on `https://mcp.vortex.nyc` with all known `agentFillable` fields (`name`, `url`, `businessAddress`, `email`, `businessPhone`, `doingBusinessAs`, `billingMode`, `businessDescription`, `annualCardVolume`, `maxTransactionAmount`).
2. Read the returned `missingFields` (`agentFillable` vs `sensitivePii`) and `nextAction` (`"complete_in_browser"` vs `"ready_to_submit"`).
3. Hand the founder **only** the 1-click `onboardingUrl` to enter the remaining `sensitivePii` fields in the browser.

## 4. Zero-to-claimed sandbox bootstrap

If no organization exists yet, bootstrap an unclaimed sandbox org over REST (no auth required):

1. `POST https://api.sandbox.vortex.nyc/v1/signup` with `{ "name": "...", "createdVia": "agent", "agentRef": "<client>" }` → returns a 7-day `vp_test_...` key and single-use `claimUrl` (`#token=` fragment).
2. Hand `claimUrl` to the human owner to claim at `https://app.vortex.nyc/claim/{orgId}#token=...`.
3. Check `GET /v1/org/provisioning-status` until `claimStatus: "claimed"` and `canPromoteToProduction: true`.
4. Call `POST https://api.sandbox.vortex.nyc/v1/merchant-accounts/{merchantAccountId}/promote` with the `vp_test_...` key to create the production twin merchant and mint the org's first `vp_live_...` key.

## 5. Track approval with zero polling

Register a webhook endpoint (`POST /v1/webhook-endpoints`) subscribed to `merchant_account.updated` and `onboarding.*`. On each verified notification, re-read `GET /v1/merchant-accounts/{merchantAccountId}/state` (`canAcceptPayments`) and `.../onboarding/readiness`.

## References

- [Merchant onboarding](https://docs.vortex.nyc/guides/merchant-onboarding.md)
- [Agent provisioning](https://docs.vortex.nyc/guides/agent-provisioning.md)
