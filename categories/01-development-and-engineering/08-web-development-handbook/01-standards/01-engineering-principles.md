---
title: "Engineering Principles"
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

# Engineering Principles

## 1. Purpose & Scope
Establish shared engineering judgment across a 20-person agency so teams ship reliable web work without enterprise ceremony.

## 2. Roles & Handoffs
Engineering Lead / Tech Lead sets technical direction; peer developers uphold standards in PRs; Delivery Lead aligns scope.

## 3. When It Applies
Every client project, internal tool, and maintenance engagement.

## 4. Core Standards & Rules
- Prefer simple, boring, well-documented solutions over bespoke abstractions.
- Never invent or assume unstated client SLAs, budgets, or compliance mandates.
- Keep business logic testable and decoupled from framework boilerplate where practical.
- **Must:** [Pending Founder Decision] Adopt a formal agency-wide baseline for minimum supported browser and runtime versions.

## 5. Practical Steps
1. Confirm project risk tier and constraints during discovery.
2. Document any deliberate deviations from agency defaults in a Decision Record.
3. Enforce baseline principles during peer code review.

## 6. Verification Criteria
- [ ] Project uses a documented stack and rendering model matching its requirements.
- [ ] Any exceptions to agency defaults are recorded in a Decision Record.

## 7. Evidence & Artifacts
- Decision Record(s) in project repository or handbook.
- Peer-reviewed Pull Request history.

## 8. Common Pitfalls & Open Questions
- Over-engineering small brochure sites with distributed-system patterns.
- Open question: Which core principles should be non-negotiable Musts across all tiers?
