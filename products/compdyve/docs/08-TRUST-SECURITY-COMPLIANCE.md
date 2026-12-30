# 08 — Trust, Security, Privacy and Compliance

## Security baseline
Threat model by product and tenant; encryption in transit and at rest; managed secrets; strong authentication; optional/passkey MFA; role-based and attribute-based authorization; least privilege; secure session/device management; tenant isolation; signed webhooks; input/output validation; rate limiting; abuse detection; dependency and supply-chain scanning; backups; tested restore; incident response and vulnerability disclosure.

## Sensitive business data
Financial records, customer details, supplier pricing, employee data, voice recordings, location and identity documents require data minimisation, purpose limitation, access logging, retention controls and export/deletion processes. Do not train shared models on customer data by default. Any optional data use requires clear informed consent and documented controls.

## Agent and tool safety
Tool allowlists, scoped tokens, action budgets, approval gates, sandboxing, prompt-injection defenses, untrusted-content isolation, output validation and human override. No silent privilege escalation or autonomous movement of funds. Consequential actions require transaction-specific approval and clear preview.

## Privacy and data governance
Document controller/processor roles, subprocessors, data flows, cross-border transfers, residency options, retention schedules, user rights, breach notification procedures and lawful bases per jurisdiction. Obtain specialist legal review before launch in each market.

## Regulatory posture
Country-specific accounting, tax, payments, ecommerce, consumer, employment and data-protection rules must be researched from current authoritative sources. UAE VAT, Ghana tax, Nigeria tax and US federal/state/local obligations are not interchangeable. COMPDYVE provides configurable records and workflow assistance; do not claim to be a regulated payment institution, licensed accountant, tax adviser or legal adviser unless the relevant entity and permissions actually exist.

## Payments
Use licensed payment providers. Tokenise or delegate sensitive payment data to providers; do not store raw card data. Separate initiated, authorised, captured, settled, failed, reversed and refunded states. Reconcile provider settlement reports and fees.

## Trust UX
Show what the system heard, what it inferred, why it recommends an action, what data it used, what will happen next and whether approval is required. Make revoke, pause, export, delete and human support paths discoverable.

## Assurance gates
Security review, privacy impact assessment, penetration testing, access-control tests, tenant-isolation tests, backup/restore test, incident tabletop and jurisdictional legal review before production release.
