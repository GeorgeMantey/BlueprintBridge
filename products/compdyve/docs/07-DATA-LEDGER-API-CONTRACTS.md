# 07 — Data, Ledger and API Contracts

## Canonical domains
Identity/tenant; consent/authority; business profile; country pack; product/service; unit/conversion; location; stock lot/balance/movement; customer; supplier; employee/role; transaction; journal/ledger; receivable/payable; payment/settlement; expense; order; channel; document/media; voice session/transcript; agent task; skill; approval; audit event; notification; subscription/usage; experiment; business twin observation.

## Event-first transaction model
Capture an immutable source event, validate it, classify it, request confirmation when required, then post an idempotent accounting/inventory event. Corrections use reversals or adjustment entries with links to the original; never silently overwrite posted financial history.

## Minimum transaction fields
Tenant/business ID; unique event and idempotency IDs; event type; actor and authority; source channel; occurred-at and recorded-at timestamps; currency; amount in minor units; line items; quantities and unit identifiers; payment method/status/reference; counterparty; evidence attachments; country pack version; confidence; confirmation status; posting status; audit correlation ID.

## Ledger principles
Use balanced double-entry journals for accounting-grade ledgers where supported. Keep operational cashbook mode clearly labelled if not yet a complete general ledger. Maintain separate receivables, payables, inventory valuation and COGS logic. Currency and rounding are explicit. Financial totals are reproducible from immutable posted entries.

## Voice capture lifecycle
Audio input → language/intent detection → structured candidate extraction → confidence and ambiguity evaluation → read-back → user confirmation or correction → event validation → posting → receipt/report. Preserve original evidence only under retention policy and consent. Store transcript/audio separately with restricted access.

## API conventions
Versioned REST/event contracts; OpenAPI; schema validation; tenant-scoped authorization; pagination; rate limits; idempotency keys; correlation IDs; explicit error codes; webhook signatures; event replay controls; data export/delete workflows. Never expose cross-tenant identifiers or rely on client-supplied tenant IDs without authorization.

## Data quality and provenance
Every derived metric includes formula, source records, time window, currency, exclusions, missing inputs and freshness. Distinguish reported, imported, inferred and verified data. Agents must cite the internal records used for business recommendations.

## Interoperability
Provide CSV/PDF exports and documented integrations. Accounting/ecommerce connectors must map fields explicitly and report unmapped or rejected records. Data portability and exit are product requirements.
