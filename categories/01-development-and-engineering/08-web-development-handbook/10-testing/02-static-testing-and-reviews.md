---
title: "Static Testing and Reviews"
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

# Static Testing and Reviews

## 1. Purpose & Scope
Catch syntax, type, dead-code, and style issues automatically before runtime.

## 2. Roles & Handoffs
Developers run locally; CI enforces on every PR.

## 3. When It Applies
All repositories.

## 4. Core Standards & Rules
- Linting, formatting, and static typechecking must pass with zero errors in CI.
- Fix root causes instead of suppressing rules with blanket `ignore` comments.

## 5. Practical Steps
1. Run static checks in pre-commit or CI.
2. Review warnings alongside PR diff.

## 6. Verification Criteria
- [ ] CI static analysis passes cleanly on `main`.

## 7. Evidence & Artifacts
- Green CI lint/typecheck job.

## 8. Common Pitfalls & Open Questions
- Accumulating `@ts-ignore` / `eslint-disable` across core business logic.
