---
title: "Architecture Design Review"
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

# Architecture Design Review

## 1. Purpose & Scope
Catch expensive architectural mistakes in a 30-minute peer review before weeks of build.

## 2. Roles & Handoffs
Tech Lead presents architecture; 1–2 Senior Engineers review.

## 3. When It Applies
All Tier 2 and Tier 3 projects, and high-risk Tier 1 integrations.

## 4. Core Standards & Rules
- Review covers data flow, auth, hosting, failure modes, and cost.
- Keep review lightweight—written doc + short sync, not multi-week architecture boards.

## 5. Practical Steps
1. Share architecture summary and Decision Records 24h before review.
2. Walk through risks, edge cases, and open questions.
3. Record sign-off or follow-up actions.

## 6. Verification Criteria
- [ ] Architecture reviewed by at least one peer engineer not authoring the proposal.

## 7. Evidence & Artifacts
- Reviewed Decision Record / PR approval.

## 8. Common Pitfalls & Open Questions
- Skipping design review because "we are already behind schedule."
