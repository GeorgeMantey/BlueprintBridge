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
