# 07 — Autonomous Web Application Quality Assurance (AWA-QA)

## Purpose
Test authorized deployed web applications as a real user would, produce reproducible evidence and create prioritized repair tasks.

## Test capabilities
Route discovery; navigation; links/buttons; forms and validation; auth flows using synthetic accounts; search/filter; responsive mobile/tablet/desktop; images/assets; downloads; browser console/network errors; accessibility/keyboard; performance; visual regression; configured cross-browser testing; API health; sandbox payment flows.

## Reference toolchain
Playwright for deterministic browser journeys and screenshots; AI-assisted browser exploration for unfamiliar interfaces; Lighthouse for performance/accessibility; OWASP ZAP for explicitly authorized security scope; screenshot comparison for visual regression. Tools are adapters and may be replaced.

## Scope and safety
Only authorized URLs and environments. Require written scope, allowed hosts/routes, test window, rate limits and contact. Use synthetic accounts/data. No real purchases, external customer emails, destructive actions, auth bypass, credential stuffing or security testing outside approved scope. Production checks are read-only/safe journeys unless specific actions are approved.

## Evidence record
run_id, target, environment, scope, test_version, timestamp, browser/device, steps, expected_result, actual_result, screenshot/trace refs, console/network errors, severity, reproducibility, confidence, verifier_status.

## Independent verification
A second evaluator replays critical failures or checks traces to distinguish defect, flaky test, blocked environment and inconclusive outcome. Do not mark inconclusive as pass.

## CI/CD quality gate
After each candidate deployment, rerun critical journeys, compare with last approved release, flag regressions and produce report. Production release remains human-approved. Critical security, data-loss, payment or core journey defects block release.

## Codex handoff
Each confirmed defect becomes a task with exact route, reproduction, evidence, expected behavior, acceptance criteria, regression test and priority. Re-run failed tests after repair.
