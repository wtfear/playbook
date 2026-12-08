---
title: "Developer Onboarding"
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

# Developer Onboarding

## 1. Purpose & Scope
Allow any of the 20 agency developers to jump in for code review, bug fixes, or coverage within minutes.

## 2. Roles & Handoffs
Tech Lead writes setup steps; Second Developer tests onboarding from scratch.

## 3. When It Applies
Every project.

## 4. Core Standards & Rules
- Document exact prerequisites, install steps, seed commands, and test commands in `README.md`.
- Provide seed/mock data scripts so devs do not need production dumps locally.

## 5. Practical Steps
1. Write `README.md` setup instructions.
2. Have a teammate who did not set up the repo follow `README.md` and fix gaps.

## 6. Verification Criteria
- [ ] A second developer has successfully run and tested the project locally from `README.md`.

## 7. Evidence & Artifacts
- Verified `README.md` and seed script.

## 8. Common Pitfalls & Open Questions
- Relying on undocumented local database dumps or Slack DMs for env setup.
