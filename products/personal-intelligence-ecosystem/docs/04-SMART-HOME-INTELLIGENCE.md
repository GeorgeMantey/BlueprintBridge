# 04 — Smart Home Intelligence

## Scope
Local-first property intelligence across property → building → floor → room/zone → device. Support device discovery, capability registry, events, camera/NVR integrations, sensors, alerts, evidence clips, maintenance and bounded automations.

## Components
- Home Intelligence Gateway (HIG): local event processing, encrypted offline buffer, signed command validation and outbound authenticated/mTLS connection.
- Device Adapter Registry: manufacturer, model, firmware, protocol, capabilities and tested compatibility.
- Event Pipeline: normalized telemetry, health, motion, contact, temperature, water-leak, energy and device events.
- Media Service: local NVR references, event-based clips/snapshots and retention controls.
- Home Agent: summarize, correlate, notify and propose non-critical actions.
- Property Access Service: tenant/property/zone roles and immutable access logs.

## Local/cloud boundary
Gateway initiates outbound authenticated connections; do not expose raw camera LAN to public internet. Prefer local inference for sensitive media. Raw audio/video is not sent to hosted AI unless the owner explicitly opts in with purpose, retention and jurisdiction disclosed.

## Safety baseline
- Certified fire/gas/alarm systems remain independent of this platform.
- MVP prohibits autonomous unlock, gate/garage opening, alarm disarm or safety-system override.
- AI cannot suppress critical sensor alerts.
- Face recognition off by default and excluded from MVP.
- Audio recording off by default.
- Camera access requires explicit property-level authorization.
- Device compatibility must be verified for exact model/firmware.
- Event-based media over continuous cloud recording by default.
- Property and tenant data isolation mandatory.
- Legal review for local surveillance, consent and recording laws before deployment.

## Commands
All device commands are capability-checked, signed, scoped, expiring and idempotent. High-impact actuators require user confirmation; unsupported or unsafe commands are denied. Gateway fails closed when policy cannot be verified.

## Offline behavior
Local rules and certified safety systems continue independently. Gateway buffers allowed telemetry within storage quota and syncs with ordering/deduplication after reconnection. Cloud outage must not disable local safety operations.

## Acceptance
Verify gateway authentication, revocation, offline buffering, event integrity, property isolation, media consent, retention deletion, adapter compatibility and denied actuator cases.
