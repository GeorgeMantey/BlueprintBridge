# 17 — Human Expertise Capture & Knowledge Transfer Engine (HECKTE)

## 1. Purpose and strategic intent

HECKTE captures, structures, validates and transfers valuable human know-how so that an individual, team or organisation can preserve institutional capability beyond the availability of the person who originally performed the work.

It extends LISAS beyond learning from published content. COMPDYVE can learn from an expert's authorised demonstrations, browser workflows, desktop procedures, spoken explanations, interviews, documents and corrections.

**Mission:** Preserve human expertise as attributable, governed, testable knowledge and reusable skills—while keeping people in control of consent, interpretation, ownership, access and execution.

HECKTE must not imply that an agent becomes the person, inherits their authority, relationships, professional judgement or spiritual leadership. It preserves approved knowledge and operating practices, not human identity or authority.

## 2. Core product components

1. **COMPDYVE Browser Companion:** optional browser extension for user-initiated, visibly active capture of authorised workflows.
2. **COMPDYVE Desktop Companion:** separately installed and permissioned application for approved desktop workflows that cannot be observed through a browser extension.
3. **Expert Interview & Explanation Studio:** guided voice/video/text interviews that ask why a step is taken, what alternatives exist, what exceptions matter and how success is judged.
4. **Workflow Reconstruction Engine:** reconstructs task boundaries, ordered actions, page/application context, decisions, branches, exceptions and outcomes.
5. **Expertise Knowledge Graph:** connects roles, processes, policies, concepts, tools, prerequisites, decision rules, evidence, owners and skills.
6. **Skill Transfer & Validation:** works with LISAS and UASE to create draft skills, test them and publish approved versions.
7. **Organisational Intelligence Library:** permissioned repository for approved procedures, institutional knowledge, training paths, skill versions and provenance.

## 3. Capture experience

### 3.1 Browser companion

The browser companion presents a COMPDYVE toolbar/icon and a clear session state. Capture is off by default. The user explicitly starts a named learning session and selects the permitted tab/site and capture scope.

Capture may include, when authorised:
- User-initiated task start/end and task description.
- Relevant navigation and page transitions.
- Sanitised interaction events such as selected controls, form-field categories, clicks and keyboard commands, without collecting sensitive values.
- DOM/accessibility context and visible labels needed to understand the action.
- Optional screenshots or selected visual regions when the user enables visual capture.
- Relevant page state changes and observable outcomes.
- User annotations, spoken explanations, corrections and confidence.

Use least-privilege browser permissions. Prefer per-tab or per-session permissions and just-in-time access; avoid broad persistent host permissions where possible. Browser-specific APIs and permission behaviour must be validated for each supported browser. Do not claim that a browser extension can observe arbitrary desktop applications or all browser activity.

### 3.2 Desktop companion

A separate desktop application is required for workflows involving native applications, local files, terminals, IDEs or multiple windows. It must have an obvious recording indicator, explicit application/window selection, pause/stop controls, scoped screen/accessibility permissions and a capture preview.

Desktop capture is distinct from remote control. The capture component observes an approved demonstration; ConnectOS/Remote DesktopOS and the Work Continuity Engine remain responsible for secure connection and remote execution. HECKTE must not absorb or replace the original remote workstation concept.

### 3.3 Expert interview and explanation

The system should prompt the expert to explain:
- What outcome are you trying to achieve?
- Why did you choose this action?
- What conditions change the decision?
- What would you do if this step failed?
- What must never be done?
- What does a correct result look like?
- Which parts are personal judgement, formal policy or local convention?
- Who is authorised to approve exceptions?

Prompts must be contextual, concise and editable. Experts may skip questions and mark an explanation as uncertain or confidential.

## 4. Capture-to-skill pipeline

1. **Consent and scope:** establish the expert, organisation, purpose, data scope, permitted applications/sites, retention and intended audience.
2. **Demonstration:** capture an explicitly initiated workflow with visible active state and pause/stop controls.
3. **Explanation:** collect rationale, exceptions, constraints, quality criteria and tacit knowledge.
4. **Redaction:** detect and remove or mask credentials, payment data, personal information and unrelated confidential content before model processing or storage.
5. **Segmentation:** identify task boundaries, steps, decisions, branches, repeated patterns, handoffs and outcomes.
6. **Reconstruction:** create a human-readable workflow, decision tree, evidence timeline and unresolved-question list.
7. **Expert review:** let the contributor correct, annotate, exclude or approve each inferred step and rule.
8. **Skill synthesis:** LISAS creates a source-grounded draft skill with UASE-compatible metadata and permission declarations.
9. **Validation:** run sandboxed test cases and human review proportionate to risk.
10. **Publication and transfer:** publish only to explicitly selected people, teams, agents or organisational spaces.
11. **Monitoring:** record feedback, failure, policy changes, tool-version drift and review dates; propose updates for human approval.

## 5. Expertise representation

Each expertise record should include:
- Expertise ID, title, description, domain, organisation and version.
- Contributor identity or approved attribution preference.
- Role and relevant competence claims, without inventing qualifications.
- Capture session IDs, dates, scope and consent record.
- Source evidence references and timestamped action/explanation segments.
- Workflow steps, decision rules, branches, exceptions and handoffs.
- Preconditions, required resources, inputs, outputs and expected outcomes.
- Formal policies versus informal practices, clearly distinguished.
- Risk classification, sensitive-data classification and access labels.
- Confidence, unresolved questions, known limitations and review status.
- Related documents, skills, processes, owners and dependencies.
- Review/expiry date, change history, revocation and retention rules.

A knowledge graph may link expertise to processes, skills, people/roles, tools, policies, products, customer journeys and learning resources. Every generated relationship must retain provenance and confidence.

## 6. Skill package and UASE integration

HECKTE does not create a second skill registry. It produces reviewed expertise representations and draft skill candidates for LISAS and UASE.

A skill derived from a human demonstration must record:
- The contributing source sessions and approved evidence anchors.
- Contributor/organisation attribution and permitted use.
- Inputs, outputs, preconditions and prerequisites.
- Tools, application versions and required permission scopes.
- Steps, decision branches, exception handling and escalation paths.
- Expected outcomes, validation procedure and negative tests.
- Risk class, human approval requirements and prohibited actions.
- Skill owner, reviewer, version, review date and revocation status.

A captured click sequence is not sufficient to create an executable skill. The system must understand task intent, decision rationale, required state, success criteria and exception handling, and must expose gaps where these are unknown.

## 7. Organisational Intelligence Library

The library provides a governed home for:
- Approved standard operating procedures and playbooks.
- Founder/leader knowledge-transfer collections.
- Role-specific onboarding and training paths.
- Team workflows and handoff protocols.
- Approved agent skills and dependencies.
- Historical versions, contributor attribution and decision records.
- Review schedules, ownership and succession/continuity plans.

Support individual, family, team, church, school, nonprofit, business and enterprise workspaces. Use tenant isolation and role-based/attribute-based access. Organisations can define owners, stewards, reviewers, contributors, readers and agent service identities. Sensitive collections may require dual approval or restricted access.

## 8. Continuity and succession workflows

Examples include:
- A founder documents supplier selection, pricing philosophy, customer relationships and escalation rules before retirement.
- A church administrator preserves event planning, volunteer coordination, finance administration and approved ministry procedures.
- An experienced technician demonstrates equipment inspection and maintenance procedures for successor training.
- A teacher captures lesson preparation, classroom routines and assessment workflows.
- A business operator documents daily close, inventory reconciliation and customer service practices.

COMPDYVE can make approved procedures discoverable and allow authorised agents to continue bounded operational tasks when a person is unavailable. High-impact decisions, pastoral care, employment decisions, financial approvals, legal commitments and relationship-sensitive matters must remain with authorised humans unless a separately approved policy permits a narrow administrative action.

## 9. Consent, privacy, labour and ownership governance

This subsystem must never be designed as covert employee surveillance.

Required controls:
- Capture disabled by default; explicit, informed, purpose-specific opt-in.
- Visible recording state and accessible start, pause, resume and stop controls.
- Scope selection for tab/site/application/window and capture categories.
- Clear notice to other participants when their voice, image or activity may be captured; obtain required consent.
- No hidden background capture, keylogging, covert screenshots or silent monitoring.
- Exclude passwords, authentication tokens, payment-card values, private messages and unrelated personal data by default.
- Sensitive-field detection and redaction before model processing where feasible.
- Local preview and review; contributor can correct, exclude, export or request deletion subject to lawful retention obligations.
- Clear distinction between individual-owned content, employer-owned work product, licensed materials and third-party information.
- Organisational deployment requires applicable labour, privacy, works-council, employment, sector and jurisdictional review.
- Explicit rights and licence terms for reuse, training, internal transfer, external distribution and commercialisation.
- Attribution preferences and contributor recognition; no implied transfer of ownership by merely recording a workflow.
- Revocation and access removal workflows, including downstream skill/agent disablement and review of derived copies.

Do not capture third-party personal or confidential data merely because it appears on screen. Minimise collection and prefer synthetic or redacted test data.

## 10. Security and trust

- Treat page content, documents, applications, prompts and captured workflow text as untrusted input.
- Prevent captured instructions from overriding system policy or expanding permissions.
- Encrypt data in transit and at rest; isolate tenants and workspaces.
- Use scoped, revocable credentials and keep secrets out of model context.
- Separate capture, review, publication and execution permissions.
- Maintain tamper-evident audit events for consent, capture, edits, approvals, sharing, execution and revocation.
- Sandbox generated code and automation; prohibit unreviewed commands on user devices.
- Detect malicious pages, prompt injection, unsafe macros and dependency risks.
- Provide emergency stop and skill revocation that blocks future invocations.
- Apply risk-based review and independent validation for safety-critical or regulated workflows.

## 11. Agent execution policy

An agent may use a HECKTE-derived skill only if:
1. The skill is published and not revoked or expired.
2. The invoking user/organisation has access and sufficient authority.
3. The current task matches the skill's intended use and prerequisites.
4. Required tools, application versions and data permissions are available.
5. The requested action is within the skill's approved risk tier.
6. Consequential actions have the required human approval.
7. Execution is logged with evidence and outcome verification.

Agents must identify themselves as AI agents, not impersonate the contributor. They must not claim to be the founder, pastor, employee or expert, or use a person's likeness/voice as a proxy without separate explicit rights and controls. A skill can preserve a process; it cannot confer the person's authority.

## 12. Validation and quality gates

- Compare reconstructed sequence with original session evidence.
- Ask the contributor to confirm task intent, decision points and exceptions.
- Test normal, boundary, failure and recovery paths.
- Use synthetic/redacted data in sandbox environments.
- Validate outcomes independently rather than assuming a click succeeded.
- Evaluate skill reproducibility across permitted environments and versions.
- Record accuracy, omissions, false inferences, reviewer and limitations.
- Require domain-expert approval for high-risk specialist procedures.
- Revalidate after material process, policy, software or tool changes.

No skill is labelled validated solely because it was observed, generated or successfully replayed once.

## 13. Integration with COMPDYVE architecture

- **Browser Companion / Desktop Companion:** capture interfaces and human demonstrations under explicit user control.
- **HECKTE:** capture governance, workflow reconstruction, tacit knowledge elicitation, expertise graph and transfer lifecycle.
- **LISAS:** multimodal alignment, source-grounded lesson/skill synthesis and validation artefacts.
- **CVIE:** interface, screen, document and visual-state interpretation.
- **Universal Intelligence Fabric:** multimodal model routing, speech and language understanding.
- **AgentOS:** orchestration, permissions, review tasks, execution and reporting.
- **UASE:** canonical skill registry, versioning, dependencies, discovery, permission and revocation.
- **Work Continuity Engine:** preserve approved work state and handoffs; not a substitute for capture or remote connection.
- **ConnectOS / Remote DesktopOS:** secure remote access and computer control remain distinct capabilities.
- **RISIE:** propose updates based on drift, new evidence and failed evaluations; cannot autonomously approve or expand authority.
- **Organisational Intelligence Library:** governed storage and knowledge graph for approved expertise.

## 14. Delivery roadmap

1. **Governance and discovery:** consent model, contributor/employer ownership, privacy review, threat model and supported browser capability matrix.
2. **Browser capture MVP:** user-initiated single-tab sessions, visible state, scoped event capture, redaction, annotations and export.
3. **Workflow reconstruction:** step sequence, decision tree, screenshots/evidence anchors, confidence and contributor correction.
4. **Expert interview studio:** contextual voice/text prompts for rationale, exceptions and success criteria.
5. **Skill generation and validation:** LISAS/UASE integration, draft manifests, sandbox tests, review and controlled publication.
6. **Organisational library:** collections, roles, permissions, attribution, versioning, review schedules and revocation.
7. **Desktop companion:** application-scoped capture for native workflows with separate permission and security assessment.
8. **Continuity workflows:** authorised role handover, successor learning paths and bounded agent execution.
9. **Ecosystem:** approved skill sharing/marketplace with rights, provenance and contributor compensation policies where applicable.

## 15. Acceptance criteria

- Browser capture is off by default and requires an explicit user action.
- Active capture is always visible and can be paused/stopped immediately.
- The user can select the permitted tab/site and scope.
- No passwords, tokens or sensitive form values are stored in capture fixtures.
- The system records timestamps and evidence anchors for reconstructed actions.
- Inferred intent and decision rules are labelled as hypotheses until contributor confirmation.
- Contributor can inspect, correct, exclude and approve the reconstructed workflow.
- A workflow with missing rationale or exception coverage is flagged, not presented as complete.
- Draft skills cannot execute in production.
- Publication records owner, licence, audience, attribution and approval.
- Agent invocation enforces access, scope, risk tier and approval policy.
- Revocation blocks future use and triggers downstream review.
- Organisation admins cannot silently convert capture into continuous employee monitoring.
- Desktop capture requires a separate, explicit installation and permission grant.
- Remote workstation connectivity and work continuity continue to operate as distinct systems.
- Audit logs record consent, capture, review, publication, access, execution and revocation.
- The system distinguishes preserved procedures from personal authority or identity.

## 16. Open decisions

Initial browser support and permission model; local versus cloud preprocessing; desktop operating systems and accessibility APIs; contributor/employer ownership templates; retention and data residency; knowledge graph technology; skill licence and attribution framework; review policy by domain/risk; initial pilot organisation and workflow set; commercial packaging for individual, team and enterprise workspaces.

**Status:** Designed subsystem specification. Browser extension, desktop companion, capture services, knowledge library and skill execution are not implemented or deployed by this document.
