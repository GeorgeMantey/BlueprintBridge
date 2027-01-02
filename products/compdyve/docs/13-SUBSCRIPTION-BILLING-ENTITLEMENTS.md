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

## Africa-first mobile money and alternative payment support
Mobile money is a first-class checkout and renewal channel in African country packs. It must not be treated as a card-only fallback. The payment abstraction must distinguish:
- **One-time wallet payment:** customer receives a wallet prompt and approves each invoice/renewal.
- **Recurring wallet mandate/direct debit:** customer explicitly authorises a provider-supported mandate; subsequent scheduled debits occur only within that mandate's terms.
- **Manual renewal:** COMPDYVE issues a renewal invoice/payment link and the customer approves each cycle where recurring wallet debits are unavailable.
- **Alternative rails:** bank transfer, USSD, bank direct debit, cards and locally supported wallets, according to country and provider availability.

### Ghana initial requirements
Offer MTN MoMo, Telecel Cash and AirtelTigo Money where the selected provider and merchant account are approved. Offer GHS pricing and local payment prompts. Hubtel's current developer documentation describes recurring mobile-money invoice/debit support for MTN Ghana and Telecel (formerly Vodafone); confirm live commercial eligibility, exact network coverage and current terms with Hubtel before selecting it. Paystack documents Ghana mobile-money acceptance for MTN, Telecel and AirtelTigo, but its current documentation states mobile-money authorisations are not reusable for Paystack-managed recurring subscriptions. Therefore use Paystack mobile money for one-time/manual renewals unless its current commercial/API terms change. Never assume all providers support recurring debits on every wallet network.

### Nigeria initial requirements
Do not label Nigeria's main digital payment rails as mobile money by default. Provide locally appropriate options such as bank transfer, USSD, cards, bank-account direct debit/mandate and supported wallets/fintech channels. Paystack documents Nigeria Direct Debit as a recurring bank-account mandate and USSD/bank transfer as supported payment channels; provider eligibility and business-country requirements must be checked. Flutterwave's current payment-method matrix lists Nigeria options including card, USSD, bank transfer, bank account and selected wallet methods, subject to currency and provider enablement.

### Other African markets
Build country-specific adapters rather than assuming one network or API covers Africa. Candidate methods to validate market by market include M-Pesa, Airtel Money, MTN MoMo, Orange Money, Wave, bank transfer, USSD and direct debit. Availability, currency, settlement, recurring mandate support, refunds and merchant eligibility must be verified for each target country.

### Provider-neutral payment capability registry
For each provider × country × method, store:
- one-time collection support;
- recurring mandate support and permitted frequency;
- customer consent and mandate creation/verification flow;
- cancellation/revocation and mandate status;
- partial/failed debit and retry semantics;
- webhook signature and transaction verification method;
- refund/reversal support;
- currency, settlement timing, limits and fees;
- merchant onboarding, KYC and business-country eligibility;
- API version, sandbox status, certification and last-verified date.

The checkout must display only methods enabled for the merchant's legal country, currency, product and provider account. A recurring subscription must not silently become an automatic debit if only one-time wallet payment is supported. Where no recurring mandate exists, notify the customer before renewal and request a fresh approval. Provide transparent retry windows and a grace period without deleting customer data.

### Required acceptance tests
- Customer can select a supported mobile-money provider and sees the correct currency and phone-number format.
- A one-time payment remains one-time; no reusable mandate is inferred from a successful wallet prompt.
- Automatic renewal occurs only after explicit, provider-verified mandate consent.
- Manual renewal is available when recurring wallet debit is unsupported.
- Revoked/expired mandates stop future debit attempts.
- Provider webhooks are signature-verified, deduplicated and reconciled against transaction-status APIs.
- Insufficient funds, timeout, delayed callback, wrong network and duplicate callback states are handled safely.
- Checkout shows only methods enabled for the merchant's country and provider account.
