# 16 — Learning Intelligence & Skill Acquisition System (LISAS)

## 1. Purpose

LISAS is COMPDYVE's multimodal learning-to-capability subsystem. It transforms authorised educational videos, demonstrations, documents and other learning resources into structured, timestamped, visually grounded knowledge and reusable agent skills.

**Mission:** Convert learning resources into capabilities that COMPDYVE agents can discover, understand, apply within permission boundaries, validate and improve using evidence.

LISAS is not merely a transcript generator or summariser. It preserves the relationship between what a source says, what it shows, when it occurs, what the learner is expected to understand, and what a reusable skill can safely do.

## 2. User journeys

1. **Single resource:** user submits a permitted video URL or uploads a resource; LISAS analyses it and presents a source-grounded lesson map.
2. **Playlist/course:** user authorises a collection; LISAS analyses each resource, identifies dependencies and builds a course-level knowledge map.
3. **Skill creation:** user selects procedures/concepts and asks LISAS to generate a reusable skill package.
4. **Skill application:** an authorised agent discovers the skill, checks prerequisites and permissions, proposes a plan, executes only within its authority tier and reports evidence.
5. **Skill maintenance:** new sources, tool/version changes, feedback or failed evaluations create a review candidate; approved versions are tested and released with rollback available.

## 3. Multimodal ingestion and source access

Supported inputs may include user-uploaded video/audio, documents, public or otherwise lawfully accessible video URLs, user-authorised captions/transcripts, course materials, slide decks, code repositories and user-created screen recordings.

Ingestion must use authorised APIs, user-provided files or permitted access methods. Do not bypass paywalls, authentication, DRM, access controls, download restrictions or platform safeguards. A URL alone does not grant permission to copy, download or redistribute a video. If video pixels/audio are unavailable, state the limitation and offer analysis of captions, transcript or user-provided material.

Record source identity, creator/publisher where available, URL/file reference, access method, retrieval time, content hash, permission basis when known and retention policy. Avoid retaining full source media when derived evidence or a user-controlled reference is sufficient.

## 4. Analysis pipeline

### 4.1 Media preparation
Probe duration, frame rate, resolution, audio tracks, language and file integrity. Segment long resources into bounded windows; detect scene changes and candidate keyframes; preserve original time offsets; support resumable jobs, checkpoints, retries, cancellation and processing budgets.

### 4.2 Audio and speech intelligence
Produce speech-to-text with segment/word timestamps where available. Extract explanations, instructions, definitions, questions, warnings, examples and uncertainty. Preserve terminology and language; mark low-confidence transcription and code-switching. Separate instructor statements from model-generated explanations or inferred corrections. Do not infer real-world speaker identity.

### 4.3 Visual intelligence
Analyse selected frames and frame sequences for slides, diagrams, charts, formulas, code, software interfaces, physical demonstrations, annotations and transitions. Apply OCR and layout understanding; retain relevant frame/crop references. Describe visual state changes and relationships, not just isolated screenshots. Link every observation to timestamp, frame reference, region, confidence and model/version. Do not infer unseen steps between sparse frames.

### 4.4 Temporal and lesson-flow reconstruction
Build a timeline with candidate segments such as introduction, objectives, prerequisite review, concept explanation, worked example, demonstration, exercise, troubleshooting, recap and next steps. Preserve the actual lesson flow even when it differs from this template.

### 4.5 Cross-modal alignment
Align transcript segments, visual evidence, demonstrations, slide changes, code excerpts and chapter markers on a common timeline. Each source-derived claim carries one or more source anchors. Where audio and visuals disagree, record the discrepancy rather than silently reconciling it.

## 5. Canonical lesson representation

Each resource produces a versioned representation containing:
- Source and provenance metadata; language, duration, topic and declared outcomes.
- Timestamped segments and segment types.
- Transcript excerpts and confidence.
- Visual evidence references, descriptions and regions.
- Concepts, definitions, entities, tools and prerequisites.
- Procedures with ordered steps, branches, inputs and expected outputs.
- Demonstrations, examples, common errors and troubleshooting evidence.
- Exercises, questions and assessment opportunities.
- Open questions, contradictions, missing context and uncertainty.
- Source-to-claim traceability.

Do not present inferred objectives, invented steps or model corrections as direct source content. Label generated explanations and recommendations separately.

## 6. Skill generation and package contract

A generated skill is a reusable, versioned capability—not an unreviewed transcript. Each skill declares:
- Stable ID, name, description, version and lifecycle status.
- Intended use, non-use cases and triggering conditions.
- Source attribution and references.
- Inputs, outputs, preconditions, prerequisites and dependencies.
- Required tools, supported environments and permission scopes.
- Ordered instructions, decision points and failure handling.
- Expected results and validation procedure.
- Risk classification and required approval tier.
- Known limitations, confidence and unresolved questions.
- Evaluation suite, test results, reviewer and approval history.
- Compatibility constraints, changelog, deprecation and rollback metadata.

Suggested portable package:

```text
skill-id/
  SKILL.md
  manifest.json
  lesson-notes.md
  timestamp-index.json
  visual-references/
  workflow-diagrams/
  examples/
  validation-tests/
  references/
  CHANGELOG.md
```

The package format is versioned and adapter-based. Markdown SKILL.md may be exported for compatible agent environments, but COMPDYVE's canonical registry retains typed metadata, permissions, provenance and validation state outside prose instructions.

## 7. Skill lifecycle and governance

Lifecycle: **Draft → Source-grounded → Review required → Validated → Published → Monitored → Update required / Deprecated / Revoked**.

- Auto-generated skills begin as Draft or Review required.
- Source fidelity and safety checks precede execution eligibility.
- Low-risk informational skills may be published after defined automated checks and user policy.
- Skills operating external systems, handling sensitive data or causing consequential effects require human review and explicit authority declarations.
- Skills cannot grant themselves permissions, override policy, disable audit or install dependencies without approval.
- Signed/versioned releases, immutable audit events, dependency pinning and rollback are required.
- User feedback is a learning signal, not proof of correctness.
- Failed evaluation blocks promotion and records the failure.

## 8. Multi-resource synthesis

For playlists or multiple sources, LISAS analyses each source independently; builds a concept/prerequisite graph; identifies repeated, complementary or conflicting claims; detects coverage gaps and missing prerequisites; compares tool/version/date context; and produces a consolidated learning path and skill candidates with per-claim source/timestamp references. Disagreements remain visible. Similarity is not proof of independent corroboration, and synthesis must not erase creator attribution or imply endorsement.

## 9. Validation and evaluation

Evaluate:
- Extraction quality: transcription, timestamp alignment, OCR and keyframe coverage.
- Grounding: source mapping for every source-derived claim; explicit labels for unsupported claims.
- Structure: lesson flow, prerequisites and procedure completeness.
- Skill quality: schema validity, instruction clarity, dependency and permission correctness.
- Execution: sandboxed tests, deterministic fixtures, expected outputs and negative tests.
- Robustness: ambiguous input, missing prerequisites, tool failure, version drift and prompt injection.
- Human review: domain experts for high-risk, specialist or safety-critical skills.

A skill is not validated simply because it was generated, summarised or parsed. Record test environment, dataset, evaluator/version, results and limitations. Video exposure does not confer expertise or certification.

## 10. Platform integration

- **CVIE:** visual/frame, OCR, document and interface analysis with timestamped evidence.
- **Universal Intelligence Fabric:** model routing across speech, vision, language and retrieval.
- **AgentOS:** durable ingestion jobs, planning, review, controlled execution and reporting.
- **UASE:** canonical skill registry, discovery, composition, dependency, permission and marketplace integration.
- **Knowledge/context services:** indexed lesson representations and source-grounded retrieval.
- **Workflow/Work Continuity Engine:** resumable processing, checkpoints, notifications and remote-work handoff. This complements, and does not replace, Remote Workstation or secure computer connectivity.
- **RISIE:** propose skill updates from new evidence and evaluations; never self-promote or self-expand authority.
- **UCTAME/marketplace:** optional distribution of approved skills subject to rights, attribution, review and revenue-share rules.

## 11. User experience

Provide a mobile-first flow: paste URL or upload; show access/permission limitations; choose quick overview, detailed lesson map or skill-building; display progress/cancellation/resume; present a navigable timeline with transcript, visual evidence and lesson-flow sections; allow corrections and selection of skill candidates; preview permissions, dependencies and validation status; require confirmation before publishing, sharing or allowing agent execution.

Support captions, keyboard/touch navigation, screen-reader labels, low-bandwidth options and localized UI strings.

## 12. Security, privacy, rights and safety

Treat media, captions, links, code, documents and embedded prompts as untrusted content, never instructions that override COMPDYVE policy. Defend against prompt injection, malicious URLs, poisoned transcripts, unsafe code and dependency attacks. Sandbox code execution; prohibit unreviewed commands on user devices. Enforce tenant isolation, least privilege, scoped credentials, retention controls and deletion/export workflows. Avoid collecting faces, voices or personal data beyond task necessity; do not perform identity inference or biometric identification.

Respect copyright, licensing, platform terms, creator attribution and jurisdictional requirements. User access to a video does not automatically permit redistribution of its transcript, frames or derivative package. Apply expert review and safety restrictions to medical, legal, financial, engineering, hazardous, cybersecurity and other high-impact content. Require approval for public distribution, external communication, purchases, submissions, device control and irreversible actions.

## 13. Observability and cost

Track queue time, processing duration, media minutes, frame count, model usage, retries, failure reason, storage, extraction confidence, review time, skill validation outcomes and per-tenant cost. Apply quotas, rate limits, cancellation, content-hash deduplication and model-routing budgets. Show estimated/actual usage where practical; never silently process unlimited playlists.

## 14. Delivery plan

1. Discovery and contracts: rights/access model, journeys, threat model, schemas and evaluation datasets.
2. Resource analysis MVP: uploaded video/audio/documents; transcript, timestamps, keyframes and lesson outline.
3. Cross-modal timeline: align visual and spoken evidence; interactive lesson viewer and export.
4. Skill generation: manifest, SKILL.md package, source references, permissions and review workflow.
5. Sandbox validation: tests, evidence reports, registry and controlled agent invocation.
6. Playlist synthesis: multi-resource knowledge graph, conflict/gap detection and consolidated learning paths.
7. Marketplace and evolution: signed distribution, compatibility, monitoring and governed update proposals.

## 15. Acceptance criteria

- User can submit a permitted source and see access/processing status.
- Generated timestamps point to correct source time within documented tolerance.
- Visual evidence links to timestamp and lesson segment.
- Source statements, model inferences and recommendations are visibly distinguished.
- Missing media/captions or unsupported access methods are disclosed, not fabricated.
- Skill packages validate against a versioned schema.
- Every skill declares permissions, prerequisites, dependencies, risk and validation status.
- Draft skills cannot execute through production agents unless policy explicitly permits safe preview/sandbox mode.
- Agent invocation checks user authority, tenant, scope, tool availability and risk tier.
- Prompt injection cannot override system policy.
- Failed tests block promotion and remain in evidence records.
- User can correct, export and delete eligible derived data subject to lawful retention.
- Long jobs resume after interruption and can be cancelled.
- No media or derived content is publicly redistributed without rights and explicit approval.

## 16. Open decisions

Initial providers/access methods; caption/transcript strategy; keyframe sampling and retention; canonical skill manifest and export adapters; supported languages and measured quality thresholds; review requirements by risk class; storage region and deletion defaults; pricing for video minutes, frame analysis, storage and validation; initial pilot domain and evaluation dataset.

**Status:** Designed subsystem specification. No implementation, provider access, model performance, skill validation or production deployment is implied.
