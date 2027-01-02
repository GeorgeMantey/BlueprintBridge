# 12 — Decisions, Risks and Open Questions

## Recorded product decisions
- COMPDYVE is the current working master brand; domain purchase and email verification were confirmed by founder. Legal/commercial clearance remains open.
- Global core with country intelligence packs; no separate hard-coded product forks.
- Ghana and Mussafah, Abu Dhabi are first validation markets.
- Nigeria and USA are included in global architecture and country-pack planning, not represented as active pilots.
- COMPDYVE MARKET is voice-first but must also support text, visual and manual correction.
- Immediate transaction capture and end-of-day summary workflows are both supported concepts.
- Opportunityverse Website Builder integration is a core growth pathway.
- Public storefront data is separated from private business books and customer/supplier records.
- Architecture documents are additive; existing Personal Intelligence Ecosystem v2.0 is preserved.
- Architecture specification is not proof of implementation or deployment.

- LISAS is a formal COMPDYVE subsystem for authorised multimodal learning-resource analysis and reusable skill acquisition; it integrates with CVIE, UIF, AgentOS, UASE and RISIE without replacing them.
- LISAS-generated skills require provenance, explicit permissions, validation evidence and governed lifecycle states; generated does not mean validated.

## Principal risks and mitigations
- Speech errors in noisy markets → read-back, confidence thresholds, correction, language-specific evaluation.
- False profit reporting → accounting invariants, missing-data disclosure, ledger validation.
- Inconsistent local units → merchant-defined conversions and verification.
- Fraud or unauthorised actions → scoped roles, audit, transaction approvals.
- Cross-tenant data exposure → tenant isolation tests and least privilege.
- Country regulatory variation → authoritative research, local counsel and versioned country packs.
- Payment disputes → provider-authoritative states and settlement reconciliation.
- Low adoption/low willingness to pay → co-design, assisted onboarding, pricing experiments and measurable value.
- Model/provider dependency and cost → provider abstraction, routing, fallbacks and unit economics.
- Overexpansion → staged roadmap, evidence-based gates and product focus.
- Video/source rights and platform access → use permitted access methods, user-provided assets or authorised APIs; no bypass of DRM, paywalls or access controls; preserve attribution.
- Incorrect skill extraction or unsafe instructions → source-to-claim traceability, uncertainty labels, sandbox tests, expert review for high-risk domains and execution permissions.
- Prompt injection in media or captions → treat all ingested content as untrusted data; policy isolation and adversarial tests.
- Processing cost and long-running jobs → quotas, deduplication, resumable checkpoints, cancellation and transparent usage metering.
- Brand conflict → trademark/common-law/company/domain/app/social clearance before launch.

## Open decisions
- Exact initial legal entity and IP ownership structure for COMPDYVE.
- Domain registrar/DNS configuration, email provider and hosting architecture.
- Final visual identity and brand clearance.
- Pilot partners, cohort size, consent, incentives and local support model.
- Initial language and dialect release matrix.
- Ledger/accounting partner and professional review arrangements.
- Payment and messaging providers in each country.
- Hosting/data residency and cross-border transfer strategy.
- Pricing and subscription/payment collection model.
- Which PIOS capabilities are in first public MVP versus later phases.
- LISAS initial media providers/access methods, canonical skill manifest and export adapters, sampling/retention policy, supported language quality thresholds, domain-specific review requirements, evaluation datasets and pricing for processing/validation.

## Change control
Every decision records ID, date, owner, rationale, alternatives, status and affected documents. Superseded decisions remain in history. No product name, legal claim, country rule, integration or launch date becomes a hard-coded assumption without verification.

- HECKTE is approved as a formal subsystem for permission-based human expertise capture and transfer, integrating with LISAS and UASE.
- Browser and desktop capture must be opt-in, visibly active, purpose-limited, scoped, redacted and auditable; no covert employee surveillance.
- Organisational knowledge transfer preserves approved procedures and expertise with attribution and rights; it does not transfer a person's identity, authority or relationships to an AI agent.
