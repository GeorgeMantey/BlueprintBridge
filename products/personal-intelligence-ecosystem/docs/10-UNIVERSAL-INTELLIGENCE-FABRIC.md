# 10 — Universal Intelligence Fabric and Hybrid Compute

## Provider abstraction
Adapters for hosted APIs and local/open-weight runtimes. Candidate ecosystem may include OpenAI, Anthropic, Google Gemini, Meta Llama, DeepSeek, Mistral, Groq, Together, Ollama, vLLM, NVIDIA and future providers. Availability and capabilities are discovered at runtime/configuration; do not promise parity.

## Routing factors
Task complexity; modality; tool calling; context window; structured output; privacy classification; region/data residency; hardware; latency; cost; reliability; user/provider preference; fallback availability.

## Execution modes
Local; hosted cloud; hybrid. Sensitive data defaults to the least external route that can complete the task. User may require local-only execution.

## Credential model
BYOK is distinct from platform credits. A consumer subscription does not imply API rights. Provider keys are server-side encrypted, scoped and never placed in browser bundles, prompts or logs. Show usage and billing attribution.

## Model evaluation
Versioned benchmark suites per task class. Compare quality, latency, cost, tool reliability, refusal behavior and safety. Pin model/version for reproducible workflows where needed. Routing changes go through RISIE experiments and rollback.

## Local compute
Detect hardware/runtime capabilities without assuming a GPU. Provide guided installer/health check, resource budgets, model compatibility and graceful fallback. Ollama/vLLM are optional adapters, not mandatory dependencies.

## Resilience
Timeouts, circuit breakers, retries only for idempotent requests, provider health, fallback routes and degraded-mode reporting. Preserve trace and provider/model provenance.
