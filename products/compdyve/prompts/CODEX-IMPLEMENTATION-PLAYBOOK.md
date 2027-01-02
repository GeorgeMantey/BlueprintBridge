# Codex Implementation Playbook — COMPDYVE

## Mandatory first actions
1. Read this README and every linked architecture, security, data, UX, roadmap and decision document.
2. Read the existing Personal Intelligence Ecosystem v2.0 pack before changing shared foundations.
3. Inspect the repository and current application state. Do not assume a service or integration exists because it is specified.
4. Produce a gap analysis mapping requirements to existing code, tests, infrastructure and evidence.
5. Propose an implementation plan in small vertical slices with dependencies, migration plan, risks and acceptance tests.
6. Wait for human review of the plan before consequential implementation.

## Implementation rules
- Preserve all existing documents and unrelated product behaviour.
- Use additive branches and pull requests; never merge or deploy unless explicitly instructed.
- Mobile-first responsive UI; localization-ready; no hard-coded user-facing strings.
- Use shared design tokens and reusable components; preserve established brand/product visual decisions after clearance.
- Typed contracts, schema validation, idempotency and audit events for all consequential workflows.
- Tenant isolation and least-privilege authorization at every API boundary.
- Human approval for payments, publication, external messaging, destructive actions, permission changes and production releases.
- Keep secrets out of source control; document setup with secure managed-secret patterns.
- Add unit, integration, contract, end-to-end, accessibility, security and regression tests appropriate to each slice.
- Test buttons, links, empty/error/loading states, keyboard/touch behaviour, mobile layouts and broken navigation.
- Document decisions, migrations, operational runbooks and known limitations.

## Definition of done
A module is done only when implementation, tests, review, security/privacy checks, docs, observability, rollback and acceptance evidence are complete. A successful build is not proof of correct business behaviour. A PR is not a deployment. A design document is not an implemented feature.

## Required Codex report
Summarise files changed; requirements covered; architecture decisions; tests run and actual results; security/privacy review; migration/rollback; screenshots or evidence; unresolved issues; deployment status; and human decisions required.


## LISAS implementation instructions
Before implementing LISAS, read `docs/16-LEARNING-INTELLIGENCE-AND-SKILL-ACQUISITION.md` and map requirements to existing CVIE, UIF, AgentOS, UASE, storage, workflow and security components. Do not create duplicate registries or bypass existing remote workstation/work-continuity services.

Implement in vertical slices: (1) source/access and media job contracts; (2) timestamped transcript/keyframe extraction; (3) cross-modal lesson timeline and provenance; (4) typed skill manifest and draft package; (5) sandboxed validation and review/promotion workflow; (6) multi-source synthesis. Add fixtures for missing captions, sparse frames, timestamp drift, conflicting evidence, prompt injection, malicious code, rights/access denial, cancellation and resume. Never download or bypass restrictions on third-party media without an approved lawful access path. Do not expose generated skills to production agents until their status, permissions and evaluation policy permit it.


## HECKTE implementation instructions
Read `docs/17-HUMAN-EXPERTISE-CAPTURE-AND-KNOWLEDGE-TRANSFER.md` before implementation. First map existing consent, audit, tenant isolation, CVIE, LISAS, UASE, AgentOS and remote-workstation services. Build a browser capture MVP with opt-in, visible active state, per-tab scope, pause/stop, sensitive-field redaction, evidence timestamps and user review. Do not begin with continuous or broad host monitoring. Add workflow reconstruction and contributor confirmation before skill generation. Keep browser and desktop capture separate; desktop capture needs its own permissions and security review. Use synthetic/redacted fixtures for validation, and test revocation, tenant isolation, prompt injection, secret leakage, scope escape, interruption and audit integrity. Never let capture imply rights to reuse employer or third-party material; obtain explicit rights and approval. Do not create a second skill registry or replace ConnectOS/Remote DesktopOS/Work Continuity Engine.
