# 12 — Operations, Reliability and Observability

## Signals
Structured logs, metrics, traces, audit events, task outcomes, model usage, provider health, queue depth, worker saturation, gateway connectivity, QA failures, improvement experiments and billing events.

## SLO candidates (validate during MVP)
API availability; task completion latency by task class; approval delivery; event ingestion delay; local gateway sync; QA critical journey pass rate. Do not advertise SLOs until measured in production.

## Operations
Health/readiness endpoints; queue retry/dead-letter policy; backup/restore; disaster recovery; feature flags; staged rollout; canary; rollback; incident playbooks; cost budgets; data retention jobs.

## Reliability rules
Fail closed for authorization and sensitive commands. Fail safe for local home safety; certified systems remain independent. Preserve resumability with durable checkpoints. Do not duplicate non-idempotent external actions.

## Cost controls
Per-user/tenant budgets; per-agent limits; model routing guardrails; media storage caps; experiment budgets; alert thresholds; usage attribution and clear platform-vs-provider charges.

## Support
User-visible activity timeline with action, agent, scope, status, approval and evidence. Support staff access is audited and time-limited.
