# 01 — Master Architecture

## 1. Vision
Deliver one coherent Personal Intelligence Ecosystem (PIE, working label) spanning Home, Workstation and Cloud. It should help a person delegate work safely, maintain continuity across devices, coordinate agents, operate approved integrations and improve its own workflows using evidence.

## 2. Product pillars
1. Universal Remote Access — secure access to authorized workstations and sessions.
2. Personal Intelligence & AgentOS — agent orchestration, context, memory, tasks and approvals.
3. Work Continuity Engine — resumable tasks, artifacts, checkpoints and cross-device handoff.
4. Universal Intelligence Fabric — provider/model-agnostic inference and tool routing.
5. Hybrid Computing Infrastructure — local, hosted and hybrid execution.
6. Smart Home Intelligence — local-first property/device observation and bounded automation.
7. Use Case Template & Agent Marketplace Engine (UCTAME) — discover, compose, test, publish and install agents/workflows.
8. Software Intelligence & Commercialization Engine (SICE) — technical/product/market/business assessment.
9. Autonomous Web Application Quality Assurance (AWA-QA) — authorized end-to-end web app testing.
10. Recursive Intelligence & Self-Improvement Engine (RISIE) — controlled evidence-based improvement.

## 3. System context
- Client surfaces: responsive web app, mobile web/app shell, desktop companion and local gateway UI.
- Control plane: identity, policy, orchestration, registry, approvals, billing, audit and observability.
- Execution plane: isolated agent workers, browser workers, code workers, model adapters and workflow runners.
- Local plane: workstation host agent and Home Intelligence Gateway.
- Data plane: relational records, encrypted object storage, vector/semantic retrieval where justified, event stream and append-only audit.
- External plane: model providers, GitHub, email, calendar, storage, smart-home devices and payment providers through scoped adapters.

## 4. Architectural principles
- Local-first for sensitive home data and safety-critical local operation.
- Cloud optional for local workflows; offline operation degrades gracefully.
- Control plane never assumes that an AI model is an authorization authority.
- All consequential actions pass through a server-side policy gateway and, where required, human approval.
- Multi-provider and local-model support; no provider lock-in in domain contracts.
- Every agent action has a task, actor, scope, policy decision and trace.
- No completion claim without observable evidence.
- No silent changes to approved decisions, installed template permissions or production policy.
- Mobile-first, accessible, multilingual and localization-ready; no hard-coded user-facing strings.
- Brand clearance precedes public brand commitment.

## 5. Logical topology
Client → API Gateway → Identity & Policy → Orchestrator → Task/Workflow Runtime → capability adapters → local/cloud execution targets.
Events return through the event bus → evidence store → evaluators → dashboards/alerts → RISIE improvement registry.

## 6. Bounded contexts
Identity; User Context; AgentOS; Task/Workflow; Memory/Knowledge; Integrations/Capabilities; Model Routing; Remote Workstation; Smart Home; Marketplace; SICE; AWA-QA; RISIE; Billing/Usage; Audit/Trust; Notifications; Localization.

## 7. Deployment topology
MVP: managed application/API/database/object storage plus isolated worker pool; optional local workstation agent and home gateway. Later: tenant-dedicated deployment, regional data residency, self-hosted model runtime and multi-site gateway federation. Do not choose vendors until repository discovery, threat model, cost and regional requirements are validated.

## 8. Trust boundaries
TB1 user device ↔ cloud; TB2 cloud control plane ↔ execution workers; TB3 cloud ↔ workstation host agent; TB4 cloud ↔ home gateway; TB5 platform ↔ third-party provider; TB6 marketplace publisher ↔ installer; TB7 RISIE experiment sandbox ↔ production.

## 9. Critical invariants
1. Models cannot grant permissions.
2. Child agents cannot exceed parent authority.
3. Raw home media is not uploaded to hosted inference without explicit opt-in.
4. Certified alarm/fire/gas systems remain independent.
5. No production self-modification without approval.
6. AWA-QA tests only authorized scopes.
7. Marketplace installs never silently grant new permissions.
8. Audit records are attributable and tamper-evident.
