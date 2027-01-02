# 01 — Master Product and System Architecture

## 1. Product vision
COMPDYVE is a Personal Intelligence Operating System (PIOS): a secure, multimodal, user-governed environment that understands goals and context, coordinates specialised agents and authorised tools, and helps complete work across personal, professional and business domains.

The system is a platform, not one monolithic chatbot. It comprises a shared intelligence and trust foundation, modular domain products, user-facing experiences, and a governed ecosystem of connectors, skills and partners.

## 2. Architectural layers
- **Experience layer:** mobile-first web/mobile surfaces, voice, chat, dashboards, notifications, accessibility, multilingual interaction.
- **Identity and authority layer:** users, organisations, households, roles, delegated authority, consent, authentication, sessions and approvals.
- **Context and memory layer:** user-approved profile/context, preferences, goals, working memory, durable memory policies, retention and correction.
- **Universal Intelligence Fabric:** model routing, multimodal orchestration, retrieval, planning, tool selection, evaluation, cost/latency policies and fallback.
- **AgentOS:** agent lifecycle, task planning, delegation, execution, supervision, policy enforcement, audit and human handoff.
- **Universal Agent Skills Engine (UASE):** skill registry, composition, discovery, sandboxing, versioning, permissions, verification and marketplace.
- **Learning Intelligence & Skill Acquisition System (LISAS):** authorised multimodal learning-resource analysis, timestamped lesson reconstruction, source-grounded knowledge synthesis, reusable skill generation and governed validation.
- **Computer/Vision Intelligence Engine (CVIE):** visual understanding, OCR, scene/object recognition, screen/UI interpretation, document/image/video analysis and spatial context.
- **Workflow and execution layer:** durable workflows, event processing, schedules, background tasks, remote workstation and connected-app actions.
- **Domain intelligence layer:** personal concierge, business intelligence, smart home, remote work, learning, publishing, commerce and future verticals.
- **Data and integration layer:** canonical entities, event bus, APIs, connectors, data ingestion, sync, export and interoperability.
- **Trust, safety and governance layer:** privacy, security, safety policies, provenance, explainability, financial/action safeguards and compliance controls.
- **Operations layer:** observability, SLOs, cost controls, incident management, release management, experimentation and quality assurance.

## 3. Product portfolio
- **COMPDYVE Core / PIOS:** personal intelligence, goals, memory/context, concierge, planning, research, task execution and personal agent coordination.
- **COMPDYVE MARKET:** voice-first business operations and intelligence for micro, small and medium businesses.
- **Opportunityverse:** business discovery, digital presence, website/storefront creation, customer acquisition, opportunity and growth pathways. It integrates with MARKET through approved data contracts.
- **Remote Workstation:** secure phone-to-workstation continuity, remote access, agent-assisted development and workflow execution.
- **Smart Home Intelligence:** authorised home/device monitoring, routines, energy/comfort insights and safety-aware automation.
- **Agent and Skills Marketplace (UCTAME/UASE):** discover, compose, verify and distribute agents, skills and workflow templates.
- **Business Vision Intelligence:** convert business-owner-approved images and observations into candidate business activity, asset, process and inventory insights, subject to human validation.
- **Future domain modules:** learning, publishing, professional services and other verticals are separate bounded contexts, not assumed to be part of the first release.

## 4. Shared platform principles
- Shared identity, permission, context, audit, notification, billing, search and analytics services.
- Domain-owned data and bounded contexts; no unrestricted cross-product database access.
- APIs and events are versioned and documented.
- Tenant isolation and organisation membership are explicit.
- Model/provider abstraction avoids dependence on one AI vendor.
- Hybrid local/cloud execution is selected according to privacy, latency, availability, capability and cost.
- No autonomous privilege escalation. Agent permissions are least-privilege, scoped, time-bound and revocable.

## 5. Core end-to-end flow
User intent → identity and permission check → context retrieval → plan and risk classification → agent/skill/model selection → tool execution or user clarification → evidence/provenance capture → result validation → user presentation → approval where required → audit and learning signal.

## 6. Reliability and scale
Design for stateless horizontal services where appropriate, asynchronous queues, idempotent commands, retry with bounded backoff, dead-letter handling, regional data controls, backup/restore, disaster recovery, graceful degradation and tenant-aware rate limits. Define service-level objectives only after workload baselines exist.

## 7. Non-functional requirements
Security and privacy by design; accessibility; responsive mobile-first UX; localization; offline capture for supported workflows; observability; testability; data portability; explainability; predictable cost; and graceful failure.

## 8. Architecture decision boundaries
The initial product is not required to launch every portfolio capability. Shared foundations should be designed for reuse, while delivery is staged around validated customer problems. Product-market fit and evidence determine sequencing.

## Human Expertise Capture & Knowledge Transfer
HECKTE adds permission-based browser and desktop demonstrations, expert interviews, workflow reconstruction, expertise knowledge graphs and governed organisational knowledge transfer. It integrates with LISAS and UASE; it does not replace ConnectOS, Remote DesktopOS or the Work Continuity Engine. See [17 — HECKTE](17-HUMAN-EXPERTISE-CAPTURE-AND-KNOWLEDGE-TRANSFER.md).
