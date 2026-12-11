# 09 — Security, Privacy and Compliance

## Security baseline
Threat model at each trust boundary; secure SDLC; dependency/SBOM scanning; signed builds where feasible; least privilege; tenant isolation; encryption in transit/at rest; secret vault; key rotation; session revocation; rate limiting; abuse monitoring; backup/restore tests; incident response.

## Data classification
Public; internal; confidential; sensitive personal; highly sensitive (credentials, raw home media, financial records). Classification controls storage, retention, model routing, tool access and export.

## Privacy controls
Purpose limitation; data minimization; explicit consent; retention schedule; user access/export/correction/deletion workflows; regional processing configuration; vendor data-processing review; no training reuse without appropriate explicit consent and contractual basis.

## Home privacy
Raw video/audio local-first; audio recording off by default; no face recognition by default; property/tenant consent and access logging; media retention and deletion; jurisdiction review before activation.

## Agent security
Prompt injection and untrusted tool output defenses; sandboxed execution; capability-scoped tokens; egress controls; output validation; human approvals; audit and kill switch.

## Supply chain
Verify package provenance, license, maintenance, vulnerabilities and transitive dependencies. Record SBOM and source provenance for imported/open-source code.

## Compliance
Maintain a jurisdiction register and map applicable privacy, consumer, communications, employment, surveillance, AI and payment obligations before launch. This specification is not legal advice or a certification.

## Incident response
Detect → contain → revoke credentials → preserve evidence → assess impact → notify per applicable law/contract → remediate → post-incident review. Define owner, severity and response SLA before production.
