# 08 — Data Model and API Contracts

## Core entities
User; Tenant; Device; Session; AgentDefinition; AgentRun; Task; Workflow; Approval; CapabilityGrant; IntegrationConnection; ModelProvider; ModelRoute; MemoryRecord; Artifact; AuditEvent; Template; TemplateVersion; Experiment; ImprovementProposal; BenchmarkRun; QAProject; QARun; QAFinding; SoftwareAssessment; Property; Zone; HomeGateway; DeviceAdapter; UsageLedger; Notification.

## Common envelope
Every mutating request includes request_id, actor_id, tenant_id, idempotency_key, timestamp and trace_id. Every response includes request_id, status, result or structured error, trace_id and policy_decision_ref where relevant.

## API conventions
Versioned REST/JSON for public contracts; event-driven internal integration where justified. OpenAPI is canonical for HTTP endpoints; AsyncAPI/event schemas for event streams. Use pagination, filtering, stable IDs, UTC timestamps, explicit currency and locale.

## Representative endpoints
- POST /v1/tasks
- GET /v1/tasks/{task_id}
- POST /v1/tasks/{task_id}/cancel
- POST /v1/approvals
- POST /v1/approvals/{approval_id}/decide
- GET /v1/agents
- POST /v1/agent-runs
- POST /v1/templates/{template_id}/install
- POST /v1/risie/improvements
- POST /v1/risie/experiments
- POST /v1/qa/projects
- POST /v1/qa/runs
- POST /v1/sice/assessments
- POST /v1/home/events
- POST /v1/home/commands

## API security
OAuth/OIDC or equivalent session identity; service-to-service short-lived credentials; tenant-scoped authorization; request validation; rate limiting; idempotency; audit events. Never expose provider secrets to clients.

## Event names
task.created, task.state_changed, agent.run_started, agent.action_requested, approval.requested, approval.decided, capability.granted, capability.revoked, home.event_received, home.command_denied, qa.run_completed, qa.finding_confirmed, sice.assessment_completed, risie.experiment_completed, risie.improvement_promoted, deployment.candidate_ready.

## Schema evolution
Backward-compatible additions by default; explicit versioning and migration for breaking changes. Preserve event provenance and schema version.
