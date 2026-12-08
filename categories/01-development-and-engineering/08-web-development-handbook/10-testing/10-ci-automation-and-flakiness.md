---
title: "CI Automation and Flakiness"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# CI Automation and Flakiness

## 1. Purpose & Scope
Ensure developers trust CI rather than reflexively clicking "re-run" on flaky tests.

## 2. Roles & Handoffs
Developers & QA quarantine or fix flaky tests promptly.

## 3. When It Applies
All projects with CI test suites.

## 4. Core Standards & Rules
- Treat flaky tests as bugs—fix or isolate them rather than ignoring failures.
- Avoid arbitrary `sleep()` waits in E2E tests; wait on explicit UI/network states.

## 5. Practical Steps
1. Track failing/flaky tests in CI.
2. Replace timing sleeps with deterministic assertions.

## 6. Verification Criteria
- [ ] CI suite runs reliably without chronic random failures.

## 7. Evidence & Artifacts
- Consistent green CI history on `main`.

## 8. Common Pitfalls & Open Questions
- Ignoring CI completely because E2E fails 30% of the time.
