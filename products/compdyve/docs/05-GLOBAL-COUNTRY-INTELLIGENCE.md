# 05 — Global Country Intelligence Packs

## Strategy
Build one global core and versioned Country Intelligence Packs (CIPs). Country configuration is data and policy, not a code fork. Each pack is independently researched, reviewed, versioned, testable and deployable.

## Country pack schema
- Country and subnational jurisdictions; effective dates; pack owner and reviewer.
- Languages, locales, script direction, speech variants, terminology and confidence thresholds.
- Currency, minor units, formatting, rounding and exchange-rate source/policy.
- Business categories, local trade practices, units/measures and sector templates.
- Accounting conventions and chart-of-account mappings, where reviewed.
- Tax concepts, thresholds, filing calendars and recordkeeping references, with official source URLs and review dates.
- Payment rails, provider availability, settlement semantics and reconciliation rules.
- Invoicing, consumer, ecommerce, privacy, data residency and employment requirements.
- Date/time, holidays, address formats, units, delivery and logistics conventions.
- Local onboarding, support, escalation and accessibility considerations.
- Country-specific feature flags and unsupported capability declarations.

## Initial design markets
**Ghana:** GHS; local-language validation including Twi and Ga first; mobile money, cash, bank and POS record capture; market-specific units and informal trade workflows. Other languages such as Ewe, Hausa, Dagbani and Fante require separate validation.
**United Arab Emirates:** AED; Arabic and English plus user-selected languages subject to speech validation; cash/card/bank transfer capture; VAT and business recordkeeping workflows must be reviewed against current official rules; data protection, licensing and payment provider obligations require UAE legal review.
**Nigeria:** NGN; English, Pidgin and selected local languages subject to validation; market and wholesale workflows; local payment and tax workflows require current official verification.
**United States:** USD; English and multilingual support; sales tax varies by state/locality; business entity, tax, privacy and recordkeeping requirements vary by jurisdiction and sector.

These are target configurations, not a claim that the packs are legally complete or integrations are available.

## Governance
Every legal/tax rule must include authoritative source, jurisdiction, effective date, last verified date, reviewer and confidence. Expired or disputed rules are disabled or marked for review. No generated answer may imply professional certification. Country pack changes require regression tests across affected workflows.

## Rollout sequence
Ghana and UAE are first validation environments; Nigeria and USA are architecture-ready expansion targets. Country launch gates include language testing with real users, legal review, provider integration testing, data-protection review, customer support readiness and unit-economics validation.
