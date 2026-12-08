---
title: "Database Selection"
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

# Database Selection

## 1. Purpose & Scope
Select a reliable, manageable database engine that matches query patterns and team skills.

## 2. Roles & Handoffs
Tech Lead & Backend Developer select engine; Client/Ops confirms managed hosting.

## 3. When It Applies
All projects with persistent application state.

## 4. Core Standards & Rules
- Default to managed relational databases (e.g., PostgreSQL) for transactional/relational data unless requirements dictate otherwise.
- Document database choice and hosting plan in a Decision Record.

## 5. Practical Steps
1. Assess relational integrity, query patterns, and expected volume.
2. Provision separate staging and production database instances.

## 6. Verification Criteria
- [ ] Database engine and managed provider documented in a Decision Record.

## 7. Evidence & Artifacts
- Decision Record and provisioned staging/prod connection inventory.

## 8. Common Pitfalls & Open Questions
- Choosing NoSQL for highly relational e-commerce/billing data.
