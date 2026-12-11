# 03 — Recursive Intelligence & Self-Improvement Engine (RISIE)

## Purpose
RISIE discovers improvement opportunities, designs candidate changes, runs controlled experiments, verifies outcomes and records accepted improvements. It improves agent procedures and platform workflows before attempting deeper software/model changes.

## Improvement loop
OBSERVE → DIAGNOSE → DESIGN → EXPERIMENT → VERIFY → APPROVE → DEPLOY → MEASURE → REPEAT.

## Improvement domains
Agent prompts and policies (non-authority changes); task decomposition; memory retrieval; tool selection; model routing; workflow graphs; UI usability; test coverage; latency/cost; reliability; documentation; commercial operations. Security policy, authority ceilings and safety-critical controls are never self-modified.

## Specialist roles
1. Performance Intelligence — identify measurable inefficiencies.
2. Failure Analysis — cluster incidents and determine likely root causes.
3. Research — gather candidate methods and evidence.
4. Improvement Architect — produce versioned proposals.
5. Experimentation — run controlled tests in isolated environments.
6. Benchmark — compare candidates against baseline and held-out tasks.
7. Independent Verification — challenge evidence and detect regressions.
8. Governance — assess policy, privacy, risk and approval requirements.
9. Learning — store verified reusable lessons with provenance and expiry.

## Experiment contract
Each experiment includes improvement_id, target/version, baseline, hypothesis, candidate, dataset/benchmark version, control group, treatment group, sample size, compute/time budget, success metrics, guardrail metrics, stopping rules, results, confidence/limitations, verifier outcome and approval state.

## Evaluation
Use representative task suites, held-out cases, repeat runs and comparable budgets. Measure task success, quality, latency, cost, reliability, generalization, safety and user correction rate. Report uncertainty and sample sizes. Avoid optimizing a single metric at the expense of quality or safety.

## Promotion gates
- Candidate runs in sandbox first.
- Reproducible tests pass.
- Independent verifier confirms evidence.
- Security/privacy review passes.
- Regression budget is not exceeded.
- Human approval required for production code, production prompts with material behavior changes, integrations, external actions, data retention, policy or permissions.
- Deploy gradually with rollback and post-deploy monitoring.

## Recursive self-evaluation
RISIE may evaluate its own experiment design, benchmark coverage and verifier performance using an independent benchmark suite. It cannot rewrite its own trust roots, evaluator independence, approval requirements, audit pipeline or deployment gates.

## Anti-patterns
No self-reported success as sole evidence; no benchmark leakage; no reward hacking; no hidden prompt mutation; no production experimentation on users without consent; no autonomous model weight updates in MVP; no unbounded agent loops.

## Registry states
proposed → triaged → designed → sandboxed → evaluating → verified → awaiting_approval → approved → staged → deployed → monitored → rolled_back/rejected/archived.
