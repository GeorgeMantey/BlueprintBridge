# 13 — Subscription, Billing, Entitlements and Monetization

## Purpose
A shared subscription platform serves COMPDYVE Core, MARKET, Opportunityverse, premium agents/skills and future products. It owns plan catalogues, market-specific offers, subscriptions, entitlements, invoices, payment attempts, usage metering, credits, trials, discounts, refunds, dunning and billing support. Product modules call the central entitlement service rather than implementing separate billing rules.

## Commercial principles
- Offer a useful free entry experience where economically justified.
- Charge for durable customer value, not confusing feature gates.
- Disclose price, currency, renewal frequency, usage limits, taxes, cancellation and refund terms before purchase.
- No hidden charges, dark patterns, forced annual commitment or surprise overages.
- Adapt offers to local purchasing power and payment availability.
- Keep subscription state, payment state and product access as separate concepts.
- Metered usage must be auditable; AI estimates are not billable facts.
- Subscription lapse must never delete user data or business records.

## Plan architecture
Configurable plan families (hypotheses, not final pricing):
1. Personal — individual PIOS capabilities, personal agent and usage allowance.
2. Market Starter — voice bookkeeping, daily close, basic cash/credit records.
3. Market Growth — inventory, supplier/customer management, insights, exports and storefront integration.
4. Business/Team — roles, approvals, locations and advanced reporting.
5. Enterprise/Partner — negotiated seats, APIs, administration and support.
6. Add-ons — premium agents/skills, extra locations, storage, analytics and commerce capabilities.

Validate names, included features, price points and willingness to pay in each market. Define fair-use limits and model the cost of serving free users.

## Country-specific offers
Each immutable offer version must specify market, currency, amount, billing interval, effective dates, tax treatment, included quotas, trial eligibility, overage policy, provider product/price identifiers, cancellation and refund terms. Do not mechanically convert a USD price and assume affordability. Country packs define supported payment methods and invoice fields only after legal and provider validation.

## Core data entities
CustomerAccount; ProductCatalogItem; Plan and immutable PlanVersion; Offer/Price; Subscription; Entitlement; UsageEvent; UsageAggregate; Invoice/Receipt/CreditNote; PaymentAttempt/PaymentTransaction/Refund; Promotion/Referral/CreditGrant; BillingDispute/SupportCase. Each record has tenant scope, timestamps, audit provenance and retention classification.

## Lifecycle
Offer review → affirmative consent → checkout/payment authorisation → active or trialing → renewal invoice/payment → active, past_due or configured grace → recovery, downgrade, pause or cancellation → expired. Support immediate and period-end cancellation according to disclosed terms. Verify provider webhook signatures; process events idempotently and tolerate duplicates, delays and out-of-order delivery.

## Entitlement enforcement
Central API returns allow/deny, reason, feature/quota, remaining allowance, reset time and policy version. Cache decisions safely and invalidate after plan/payment/refund changes. Define explicit outage grace rules. Never conflate login permission with paid entitlement. Keep export and access to legally required records available after cancellation.

## Usage metering
Possible disclosed units: voice/transcription minutes, model credits, storage, automation runs, agent execution, API calls or locations. Capture provider-neutral usage events with source, unit, quantity, timestamp and idempotency key. Show usage history and quota warnings. Offer spend caps. Never silently incur paid overage after a cap.

## Payment and finance controls
Select payment providers per jurisdiction after procurement and security review. Tokenise payment methods; do not store raw card data. Distinguish initiated, authorised, captured, settled, failed, reversed and disputed. Reconcile invoices, provider transactions, refunds, chargebacks and settlement. Use signed webhooks, daily reconciliation, exception queues and finance audit logs. A payment integration is not considered live until certified and tested.

## User experience
Provide plain-language plan comparison, full price and renewal disclosure, affirmative consent, receipt, current plan, next renewal, usage, invoices, upgrade/downgrade, payment method change, cancellation, export and support. Explain recurring billing in audio and text for low-literacy and shared-device users.

## Security and jurisdictional review
Apply least privilege, tenant isolation, encryption, audit and retention controls. Determine tax, invoicing, recurring-payment consent, consumer protection, data residency and payment requirements with qualified local counsel/providers before launch in Ghana, UAE, Nigeria or USA. Do not claim PCI or tax compliance without evidence.

## Illustrative APIs and events
GET /v1/billing/catalog
POST /v1/checkout-sessions
GET /v1/subscriptions/{subscription_id}
POST /v1/subscriptions/{subscription_id}/change
POST /v1/subscriptions/{subscription_id}/cancel
GET /v1/entitlements/me
GET /v1/usage/summary
GET /v1/invoices
Events: subscription.created, subscription.renewed, subscription.past_due, subscription.cancelled, entitlement.changed, usage.recorded, invoice.paid, payment.failed, refund.completed. Exact OpenAPI contracts are a required implementation deliverable.

## Acceptance tests
- No paid capability without valid entitlement or explicitly configured grace.
- Duplicate/out-of-order webhooks do not duplicate invoices, entitlements or credits.
- Plan changes take effect at disclosed times and preserve invoice history.
- Cancellation stops future renewal and does not erase records.
- Usage reconciles to source events and displayed allowances.
- No undisclosed overage; refunds and payment failures correctly update access.
- Currency/market mismatch is safely rejected.
- Billing records are tenant-isolated and exportable under policy.

## Decisions still required
Provider selection, final tiers/prices, trial length, quota units, grace periods, refund policy, tax calculation, build-vs-buy and launch jurisdictions.
