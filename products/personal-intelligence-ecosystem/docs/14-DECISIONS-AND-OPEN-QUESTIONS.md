# 14 — Architecture Decisions and Open Questions

## Accepted baseline decisions
- The product spans Home, Workstation and Cloud.
- AgentOS and Smart Home use separate resource/authority domains under a shared orchestrator.
- Local safety systems remain independent of cloud and AI.
- RISIE is a first-class subsystem; bounded improvement precedes any model self-training.
- SICE assesses internal and third-party software.
- AWA-QA is standard capability across software projects and tests authorized deployed URLs.
- UCTAME is a first-class agent/use-case marketplace.
- BlueprintBridge → Codex is the production workflow; not a disconnected planning process.
- Human approval for production deployment and other consequential actions.
- Mobile-first, multilingual, no hard-coded UI strings.
- Product name is provisional until Brand Clearance Gate.

## Open decisions Codex must investigate, not silently guess
1. Existing repository stack and architecture.
2. Identity provider and tenant model.
3. Database, event bus and object storage.
4. Desktop/mobile distribution approach.
5. Remote desktop protocol and host-agent security model.
6. Regional hosting/data residency and legal review.
7. Billing provider, currency/tax handling and mobile-money availability.
8. Email/notification providers and consent model.
9. Home device vendors/protocols and exact compatibility targets.
10. Initial model providers and local runtime targets.
11. Observability, incident response and support operations.
12. Brand name, domains, trademarks and product positioning.

## ADR requirement
Any change to a baseline decision requires an ADR with context, alternatives, security/privacy impact, cost, migration, rollback and explicit approval where consequential.
