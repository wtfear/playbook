---
title: "Release Readiness"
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

# Release Readiness

## 1. Purpose & Scope
Ensure nothing critical is forgotten in the rush to launch.

## 2. Roles & Handoffs
Delivery Lead & Tech Lead run go/no-go check; QA & Client sign-off confirmed.

## 3. When It Applies
Every production launch.

## 4. Core Standards & Rules
- Complete the Go-Live Gate (`19-go-live-gate/all-mandatory-items.md`) before cutover.
- Confirm production env vars, third-party live keys, and billing/limits are ready.

## 5. Practical Steps
1. Complete Release Checklist Template.
2. Hold brief go/no-go check with key roles.

## 6. Verification Criteria
- [ ] Release checklist complete and go/no-go decision recorded.

## 7. Evidence & Artifacts
- Completed Release Checklist.

## 8. Common Pitfalls & Open Questions
- Launching with Stripe/email still set to sandbox test keys.
