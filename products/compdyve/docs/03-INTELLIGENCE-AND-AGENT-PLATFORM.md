# 03 — Intelligence and Agent Platform

## Universal Intelligence Fabric
Provider-neutral orchestration across language, vision, audio, speech, retrieval and structured tools. Model routing considers capability, language quality, privacy/data residency, latency, reliability, cost, context limits and fallback. Record model/version, prompt/skill version, retrieval references and tool outcomes for reproducibility where appropriate.

## AgentOS
Agent lifecycle: register → configure → authorise → plan → execute → observe → validate → report → pause/hand off/complete. Every task carries tenant, actor, purpose, scope, permissions, deadline, budget, risk class, idempotency key and audit correlation ID.

### Authority tiers
- Read-only: retrieve permitted data.
- Prepare: draft or stage changes.
- Low-risk execute: perform explicitly pre-authorised reversible actions within limits.
- Consequential execute: require transaction-specific confirmation (payments, publication, legal/tax submission, deletion, external communications, permission changes, irreversible actions).
- Prohibited: actions disallowed by policy or law.

## UASE — Universal Agent Skills Engine
Registry and versioning; skill manifests; typed input/output schemas; dependency graph; permission declarations; discovery; composition; sandboxed execution; provenance; evaluation suites; signing/approval; rollback; deprecation; user-created skill builder; marketplace and revenue-share controls. Separate the concepts of agent (identity/role), skill (reusable capability), tool (external action/API) and workflow (ordered process).

## CVIE — Computer and Vision Intelligence Engine
Image/document OCR; layout and table extraction; object and scene understanding; video summarisation; screen/UI interpretation; visual QA; spatial and motion interpretation where supported. Outputs include source reference, timestamp/page/region, confidence, model/version and uncertainty. CVIE may propose facts but must not silently turn uncertain visual observations into financial records, identity claims or operational truth.

## Business Vision Intelligence
A trader or business owner can voluntarily submit photos of shelves, goods, invoices, workspaces or equipment. CVIE proposes candidate products, categories, stock observations, business activities and workflow maps. Owner or authorised employee confirms/corrects before canonical records change. Image evidence retention and deletion are configurable.

## RISIE — Recursive Intelligence and Software Improvement Engine
Loop: monitor → detect opportunity/anomaly → formulate hypothesis → propose change → evaluate impact/risk → sandbox experiment → tests/security/privacy review → human approval → staged rollout → monitor → rollback or retain. No self-modifying production code or autonomous policy/permission expansion. Maintain experiment logs, baselines, decision rationale and rollback path.

## Shared intelligence governance
Every agent action must be attributable to an actor and policy. Agents cannot use one tenant's data to answer another tenant's question. Tool outputs are untrusted inputs. Prompt injection, data exfiltration, hallucination, tool misuse, runaway loops and cost abuse require threat models and tests.


## LISAS — Learning Intelligence & Skill Acquisition System
LISAS is the multimodal learning-to-capability subsystem specified in [16 — LISAS](16-LEARNING-INTELLIGENCE-AND-SKILL-ACQUISITION.md). It analyses authorised video, audio, documents and demonstrations; aligns speech, visual evidence and lesson flow on a timestamped timeline; builds a provenance-preserving lesson representation; and generates versioned reusable skill packages for UASE.

LISAS is distinct from generic summarisation. Every source-derived claim must link to source evidence; model inference and recommendations must be labelled separately. Generated skills begin as drafts/review candidates, declare inputs, outputs, prerequisites, dependencies, permissions, risk class and validation tests, and cannot self-grant authority. CVIE supplies visual understanding, UIF supplies multimodal model routing, AgentOS governs jobs and execution, UASE owns skill lifecycle, and RISIE may propose—but never autonomously promote—skill updates. Access to media must respect rights, platform terms and technical controls.
## HECKTE — Human Expertise Capture & Knowledge Transfer Engine
HECKTE captures authorised human demonstrations, browser/desktop workflows and expert explanations; reconstructs task sequence, decisions, exceptions and success criteria; and produces attributable, permissioned expertise records. LISAS performs multimodal synthesis and draft skill generation; UASE remains the canonical registry and governed skill lifecycle. Browser and desktop companions must be opt-in, visibly active, scoped, redacted and auditable. HECKTE does not replace remote workstation connectivity or work continuity. See `docs/17-HUMAN-EXPERTISE-CAPTURE-AND-KNOWLEDGE-TRANSFER.md`.
