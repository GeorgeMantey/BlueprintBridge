# 09 — Experience, Voice, Accessibility and Localization

## Design principles
Mobile-first; low cognitive load; large touch targets; visual cards and clear status; minimal scrolling; progressive disclosure; audio-first options; offline-friendly capture; accessible contrast, screen-reader labels, keyboard navigation and adjustable text. Avoid accounting jargon; explain concepts in the user's language.

## Voice interaction
Support open-day, transaction capture, correction, query and close-day intents. Ask one useful clarification at a time. Read back amount, currency, product, quantity, unit, customer/supplier and payment method before posting when confidence is not sufficient. Provide undo/correction through auditable reversal.

## Language quality
Language support is a tested capability, not a checkbox. Test dialects, accents, code-switching, market noise, numerals, names, currency, units and domain vocabulary with consented native speakers. Display supported/limited language status and fall back to confirmation or text/manual entry.

## Multilingual product architecture
All strings externalised; locale-aware dates, numbers, currency, pluralisation and right-to-left layouts; country-specific terminology packs; user-selectable language; per-session language switching; localized help and audio prompts. Do not hard-code language assumptions.

## Offline and shared devices
Encrypted local queue; visible unsynced count; device PIN/biometric where supported; separate profiles; quick lock; automatic timeout; safe recovery; conflict review. Shared-device mode must not expose another trader's books, audio or notifications.

## Accessibility and inclusion
Design for low literacy, hearing/visual/motor differences, intermittent connectivity, older devices and shared phones. Offer voice, icon-assisted, text and assisted onboarding. Never make voice the only way to correct financial records.

## User research
Observe real workflows in Ghana and UAE pilots. Do not assume units, business roles, literacy, device access or customer practices. Research Nigerian and US users separately before launch.

## Personal Agent Identity and Relationship Layer
During onboarding, each user can choose the name by which they address their personal agent. This is a core personalization setting, not an authentication factor.
- Ask for a preferred agent name during onboarding; allow skip and choose-later.
- Support Unicode names and validated scripts; apply length, display-safety and prohibited-content validation without forcing a preset list.
- Use the chosen name consistently in voice greetings, chat, notifications and agent introductions where appropriate.
- Voice recognition should resolve the chosen name as a wake/address phrase only within the user's authorised session; it must not authenticate the speaker.
- Let users rename the agent at any time without losing conversation history, tasks, memory settings or audit records.
- Store a stable agent identity ID separately from its mutable display name. Preserve rename history only where operationally necessary and under retention policy.
- Support multiple specialist agents with distinct user-assigned names in a later release; prevent collisions in the same user workspace.
- Provide controls for agent tone/personality separately from its name. Never imply that a chosen name creates human consciousness, exclusive confidentiality or professional qualifications.
- Acceptance: selected name appears correctly across supported surfaces and languages; rename propagates; previous identity/history links remain stable; the name is never accepted as proof of identity or authority.
