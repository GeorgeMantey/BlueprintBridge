# 02 — AgentOS, Task Lifecycle and Authority

## Agent lifecycle
Understand → Plan → Policy Check → Act → Observe → Verify → Report → Learn. Each stage emits structured events and evidence.

## Task lifecycle
draft → planned → awaiting_approval → queued → running → blocked/retrying → verifying → completed/failed/cancelled. Remote-session lifecycle is separate from task lifecycle.

## Authority levels
- A0 Observe: read permitted data and report.
- A1 Prepare: draft plans, messages, files or proposed actions.
- A2 Execute bounded/reversible: perform pre-authorized low-risk operations.
- A3 Delegated autonomy: operate within explicit scope, budget, duration and risk ceiling.
- A4 Approval required: prepare action and request human authorization.
- A5 Denied: prohibited operation.

## Permission tuple
principal, agent_id, task_id, resource_scope, operation, data_classification, environment, duration, budget, risk_class, approval_ref. Default deny.

## Approval binding
Approval binds exact action, target, parameters/payload hash, requesting agent/task, expiry and one-time nonce. Any material parameter change invalidates approval. Silence is not consent. Approval is enforced server-side and, for local execution, again by host agent.

## Always approval-gated
External email/messages; public publishing; purchases/payments; production deployment; destructive actions; credential/security changes; home access-control changes; sensitive data export; new camera/microphone access; permissions escalation.

## Agent isolation
Each run gets a scoped identity, short-lived credentials, isolated workspace, bounded network access, resource quota and immutable task trace. Tool output is untrusted input, not policy.

## Memory boundaries
Separate user memory, project memory, agent working memory and audit history. Cross-agent sharing is opt-in and policy-filtered. Users can inspect, correct, export and request deletion subject to legal retention obligations. Secrets never enter model memory.

## Delegation
A child agent receives a capability subset and budget no greater than its parent. Delegation is time-bound, revocable and logged. Agents cannot self-assign A3 or relax their own constraints.

## Failure behavior
Timeout, provider outage, policy uncertainty, missing approval or verifier disagreement moves task to blocked/failed; never silently retry a consequential action. Retry must be idempotent or protected by deduplication keys.
