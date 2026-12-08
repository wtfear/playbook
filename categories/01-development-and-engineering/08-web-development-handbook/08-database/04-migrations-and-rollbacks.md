---
title: "Migrations and Rollbacks"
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

# Migrations and Rollbacks

## 1. Purpose & Scope
Deploy schema changes safely without downtime or broken running instances.

## 2. Roles & Handoffs
Backend Developer writes migrations; Tech Lead reviews destructive changes.

## 3. When It Applies
All projects with managed schemas.

## 4. Core Standards & Rules
- All schema changes go through version-controlled migration scripts—never manual ad-hoc prod edits.
- Avoid destructive column drops/renames in a single step on live systems (use expand-and-contract).

## 5. Practical Steps
1. Test migration up and rollback/forward-fix against staging data.
2. Take a pre-migration snapshot/backup before risky production migrations.

## 6. Verification Criteria
- [ ] Every schema change is tracked in versioned migration files and tested in staging.

## 7. Evidence & Artifacts
- Migration files in repo and staging migration run log.

## 8. Common Pitfalls & Open Questions
- Editing production tables directly in a GUI and drifting from repo migrations.
