---
title: "Backups and Rollback Plan"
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

# Backups and Rollback Plan

## 1. Purpose & Scope
Ensure the team can revert cleanly within minutes if production cutover fails.

## 2. Roles & Handoffs
Tech Lead prepares rollback steps before cutover.

## 3. When It Applies
All production releases and migrations.

## 4. Core Standards & Rules
- Take a fresh database/CMS backup immediately before cutover or schema migration.
- Write down exact rollback steps (code revert, DNS revert, DB restore) before deploying.

## 5. Practical Steps
1. Verify pre-launch backup exists.
2. Document trigger conditions and exact commands for rollback.

## 6. Verification Criteria
- [ ] Pre-launch backup taken and rollback steps documented.

## 7. Evidence & Artifacts
- Backup confirmation and rollback section in Release Checklist.

## 8. Common Pitfalls & Open Questions
- Running an irreversible destructive migration during launch with no backup.
