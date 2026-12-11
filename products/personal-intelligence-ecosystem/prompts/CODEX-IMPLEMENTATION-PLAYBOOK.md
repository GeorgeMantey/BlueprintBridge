# Codex Implementation Playbook — Personal Intelligence Ecosystem v2.0

You are the engineering agent implementing this product through BlueprintBridge. This pack is the approved architecture baseline, not evidence of existing implementation.

## Mandatory first actions
1. Read every document in this engineering pack.
2. Inspect the entire repository, current stack, deployment, tests and existing conventions.
3. Report discovered architecture and gaps; do not replace working systems without evidence.
4. Map each requirement to modules, files, dependencies, tests and acceptance criteria.
5. Produce a dependency-aware implementation plan and identify unresolved decisions.
6. Preserve all accepted decisions. For open decisions, investigate and present ADR options rather than silently guessing.

## Implementation loop
READ → INSPECT → PLAN → VALIDATE PLAN → IMPLEMENT ONE MODULE → TEST → SECURITY REVIEW → DOCUMENT → SUMMARIZE → CHECKPOINT → NEXT MODULE.

## Required implementation behavior
- Use the existing stack where sound; justify any proposed change.
- Build provider/device/integration adapters behind stable interfaces.
- Never commit secrets, credentials, real personal data or production media.
- Keep local home safety independent of the cloud.
- Enforce authorization server-side and at host/gateway boundary.
- Implement audit events for privileged actions.
- Use synthetic accounts and data for QA.
- Build mobile-first and localization-ready UI.
- No phantom features: every visible control has a working contract or is explicitly marked unavailable.
- Do not claim a feature is complete because it compiles.
- All consequential operations require the approval workflow.
- RISIE changes run in sandbox and need independent verification.
- Do not let RISIE alter trust roots, policy, authority ceilings or approval gates.
- AWA-QA tests only authorized scope.
- Marketplace updates cannot silently expand permissions.
- SICE forecasts label evidence, assumptions, confidence and uncertainty.
- Update API/OpenAPI schemas, migrations, tests, runbooks and decision records with each module.

## Codex task output
For each module return:
- objective and requirement IDs
- files changed
- architecture decisions/ADRs
- implementation summary
- tests executed and results
- security/privacy review
- AWA-QA evidence where applicable
- known limitations
- rollback/migration plan
- next module and blockers

## Release rule
Never deploy to production without a human-approved release gate. AWA-QA and independent verification must report critical journeys passing, with no unresolved critical security/privacy defects.
