# 11 — Delivery Roadmap, Quality Gates and Acceptance

## Delivery stages
**Stage 0 — Foundation and discovery:** confirm product boundaries, user research, threat models, brand clearance, data model, country research, language feasibility and pilot partners.
**Stage 1 — Core platform:** identity/tenant, authority, audit, event model, voice capture pipeline, ledger/cashbook foundation, offline queue, basic reporting and support tooling.
**Stage 2 — Ghana/UAE pilot:** configure two country packs; validate language/workflows; pilot with recruited and consenting businesses; monitor accuracy, retention and reconciliation.
**Stage 3 — Opportunityverse connection:** approved catalogue publishing, merchant storefront, inquiry/order capture, inventory reservation and order reconciliation.
**Stage 4 — Intelligence:** business twin, stock insights, cash-flow indicators, anomaly detection and explainable recommendations.
**Stage 5 — Nigeria/USA readiness:** legal and tax research, language and user research, provider integrations, regional architecture and support readiness.
**Stage 6 — Platform expansion:** UASE marketplace, broader PIOS capabilities, remote workstation, smart home and additional domain modules according to validated demand.
**Stage 7 — LISAS learning-to-skill capability:** authorised media/document ingestion, timestamped audio-visual lesson representation, source-grounded skill generation, sandbox validation, controlled UASE publication and later multi-resource synthesis. Sequence only after access/rights, security, schema and evaluation gates are approved.

## Release gates
1. Product requirements and user journeys reviewed.
2. Architecture and threat model approved.
3. Data contracts and migrations reviewed.
4. Unit, integration, contract, end-to-end and accessibility tests pass.
5. Tenant isolation, permissions and audit tests pass.
6. Financial invariants and reconciliation tests pass.
7. Offline sync, duplicate prevention and recovery tests pass.
8. Language accuracy evaluated with representative users.
9. Observability, alerting, backups and rollback verified.
10. Legal/compliance/provider review completed for launch jurisdiction.
11. Human release approval recorded.

## MARKET acceptance criteria
- User can open/close a business day and see the exact records included.
- Speech transactions are read back and confirmed when ambiguous.
- Sales, receipts, expenses, credit, stock purchases and profit are separately represented.
- Incomplete cost data never produces an unqualified profit claim.
- Corrections preserve audit trail and original event.
- Offline transactions sync once, with conflict visibility.
- Owner can export records and correct/delete data subject to legal retention requirements.
- Private business data is never published to Opportunityverse without explicit approval.
- Order and payment states are distinct and reconcilable.

## Pilot scorecard
Set baseline and target before pilot. Report per-language and per-sector performance, sample size, confidence interval where appropriate, missing data and adverse outcomes. No vanity-only reporting. A pilot may fail; failure should produce a documented decision and learning.

## Engineering discipline
Small vertical slices; feature flags; migrations with rollback; code owners; reviewable PRs; dependency pinning; CI; security scanning; test data separated from production; staging before production; release notes; incident runbooks. No direct production deploy by Codex or autonomous agents without human release approval.


## LISAS acceptance gate
See [16 — LISAS](16-LEARNING-INTELLIGENCE-AND-SKILL-ACQUISITION.md) for subsystem-specific requirements. Before release, verify timestamp accuracy, visual/audio alignment, provenance for source-derived claims, explicit separation of inference, skill schema validation, permission/risk declarations, sandbox evaluation, prompt-injection resistance, resumable jobs, user cancellation, retention/deletion controls and rights-compliant source access. Generated skills must not be labelled validated without recorded test evidence.
**Stage 8 — HECKTE expertise capture and transfer:** consent/governance discovery, scoped browser companion, workflow reconstruction, expert explanation, LISAS/UASE skill validation, organisational knowledge library, then separately permissioned desktop companion and continuity workflows. Do not introduce covert monitoring or publish unapproved skills.
