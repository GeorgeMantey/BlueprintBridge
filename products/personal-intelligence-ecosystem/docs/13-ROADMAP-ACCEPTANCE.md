# 13 — Roadmap, Dependencies and Acceptance

## Phase 0 — Foundation
Repository discovery; architecture decisions; threat model; data classification; brand clearance plan; design tokens; CI; environment strategy; identity and audit foundation.

## Phase 1 — AgentOS core
Identity; task lifecycle; policy gateway; approvals; agent registry; model adapter interface; basic memory separation; task timeline; resumable checkpoints.

## Phase 2 — Workstation and hybrid compute
Host agent; secure outbound connection; remote session control; local execution sandbox; file/artifact handling; session revoke; offline recovery.

## Phase 3 — RISIE foundation
Metrics and feedback; improvement registry; baseline benchmarks; sandbox experiments; independent verifier; human promotion workflow.

## Phase 4 — AWA-QA and SICE
Authorized URL projects; Playwright journeys; evidence reports; defect-to-Codex handoff; software audit; market and financial report with evidence labels.

## Phase 5 — UCTAME marketplace
Manifest validation; template builder; sandbox; install/uninstall; permission grants; version management; billing integration after legal/payment review.

## Phase 6 — Smart Home
Gateway and adapter framework; local event pipeline; privacy controls; property roles; non-actuating alerts and summaries. Actuator control remains excluded until dedicated safety review.

## Phase 7 — Scale and ecosystem
Local model support; multi-property; enterprise isolation; regional deployment; advanced analytics; creator payouts; external developer APIs.

## Definition of Done
Requirements mapped to tests; no critical policy violations; migrations tested; security checks passed; mobile/responsive and accessibility checks; AWA-QA critical journeys pass; independent verification complete; documentation and runbooks updated; rollback plan; human release approval.

## MVP acceptance scenarios
1. Create an agent task; see plan, authority and trace; request approval; approve exact payload; execute and verify.
2. Revoke a capability; subsequent action is denied.
3. Resume a checkpointed task without duplicate side effects.
4. RISIE proposes prompt/workflow change; runs sandbox benchmark; verifier compares baseline; promotion requires approval.
5. AWA-QA finds a deliberately broken link/button and creates reproducible defect; repair reruns test.
6. SICE generates a report distinguishing evidence, estimates and assumptions.
7. Marketplace template install requests explicit scopes; permission expansion on update is blocked pending consent.
8. Home gateway buffers telemetry offline; certified safety system remains independent; prohibited actuator command is denied.
9. Tenant A cannot read Tenant B records or property events.
10. User can inspect and revoke an integration/capability grant.
