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
