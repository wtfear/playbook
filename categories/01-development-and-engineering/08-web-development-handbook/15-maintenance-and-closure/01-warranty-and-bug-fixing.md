---
title: "Warranty and Bug Fixing"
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

# Warranty and Bug Fixing

## 1. Purpose & Scope
Handle post-launch bugs fairly and transparently within agreed contract terms.

## 2. Roles & Handoffs
Delivery Lead triages reports; Engineers fix verified regressions.

## 3. When It Applies
Projects with a post-launch warranty window.

## 4. Core Standards & Rules
- Do not invent warranty durations; follow the signed SOW/contract or mark `[Pending Founder Decision]`.
- Apply normal PR review and staging verification even for warranty fixes.

## 5. Practical Steps
1. Verify bug against original agreed scope.
2. Fix, test on staging, deploy, and confirm with client.

## 6. Verification Criteria
- [ ] Warranty scope and end date documented; fixes follow standard review.

## 7. Evidence & Artifacts
- Warranty bug log and release PRs.

## 8. Common Pitfalls & Open Questions
- Treating every new feature request during warranty as a free bug fix.
