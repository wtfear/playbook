---
title: "Regression and Change Testing"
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

# Regression and Change Testing

## 1. Purpose & Scope
Prevent late UAT bug fixes from introducing regressions right before launch.

## 2. Roles & Handoffs
Developer verifies fix + related paths; QA runs regression smoke pass.

## 3. When It Applies
All releases and hotfixes.

## 4. Core Standards & Rules
- Every bug fix includes a regression test where practical.
- Re-run critical smoke journeys after final pre-release merges.

## 5. Practical Steps
1. Add test reproducing the reported bug.
2. Execute smoke suite on release candidate.

## 6. Verification Criteria
- [ ] Release candidate passes smoke/regression suite after final code change.

## 7. Evidence & Artifacts
- CI run on final release commit.

## 8. Common Pitfalls & Open Questions
- Making a "tiny CSS tweak" before launch and accidentally breaking mobile checkout.
