---
title: "Schema and Constraints"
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

# Schema and Constraints

## 1. Purpose & Scope
Protect data integrity at the database layer so application bugs cannot corrupt records.

## 2. Roles & Handoffs
Backend Developer designs schema; Peer Reviewer checks constraints and cascade rules.

## 3. When It Applies
All projects with databases.

## 4. Core Standards & Rules
- Enforce `NOT NULL`, `UNIQUE`, and foreign-key constraints in the database, not only in app code.
- Define explicit `ON DELETE` behavior (restrict, cascade, or set null) for every relation.

## 5. Practical Steps
1. Model core entities and constraints before writing API handlers.
2. Review soft-delete vs hard-delete impact on unique indexes.

## 6. Verification Criteria
- [ ] Core invariants (uniqueness, required fields, foreign keys) enforced at DB level.

## 7. Evidence & Artifacts
- Schema/migration files reviewed in PR.

## 8. Common Pitfalls & Open Questions
- Missing unique index on `email` or `order_number`, leading to duplicate records under race conditions.

## Verification Checkbook (`WEB-DBS` — 19 items)

> **Agency Safeguard (`ENG-Q18` — Multi-Client Staging Isolation):** Never share staging databases or runtimes across different client projects; verify zero shared credentials or live customer data bleed.

- [ ] **C:DB** `WEB-DBS.01` Database choice recorded with reason. *Verify:* decision note.
- [ ] **C:DB** `WEB-DBS.02` Schema reviewed: keys, constraints, data types. *Verify:* schema review.
- [ ] **C:DB** `WEB-DBS.03` Money stored exactly; time stored in UTC. *Verify:* schema check.
- [ ] **C:DB** `WEB-DBS.04` Indexes match real queries; slow-query log reviewed. *Verify:* query plan and log.
- [ ] **C:DB** `WEB-DBS.05` Multi-step changes use transactions; concurrent edits handled where likely. *Verify:* concurrency test.
- [ ] **C:DB** `WEB-DBS.06` Connection pooling and query timeouts set within database limits. *Verify:* configuration and load test.
- [ ] **C:DB** `WEB-DBS.07` Migrations versioned; no manual production schema changes. *Verify:* history review.
- [ ] **C:DB** `WEB-DBS.08` Each migration has a rollback plan rehearsed on a copy. *Verify:* rehearsal record.
- [ ] **C:DB** `WEB-DBS.09` Changes backwards-compatible with the running version (add first, remove later). *Verify:* migration review.
- [ ] **C:DB** `WEB-DBS.10` Limited-privilege database user per environment. *Verify:* privilege list.
- [ ] **C:DB** `WEB-DBS.11` Database not reachable from the public internet. *Verify:* external connection attempt fails.
- [ ] **C:DB** `WEB-DBS.12` Encryption in transit and at rest. *Verify:* provider settings.
- [ ] **C:DB** `WEB-DBS.13` Test and demo data synthetic or anonymised. *Verify:* data source review.
- [ ] **C:DB** `WEB-DBS.14` Client-owned data exportable. *Verify:* run an export.
- [ ] **C:DB** `WEB-DBS.15` Data-migration results verified: counts and sample records match. *Verify:* reconciliation report.
- [ ] **C:BAAS** `WEB-DBS.16` Hosted backend access rules (for example row-level security) enforced for every table, bucket, and function. *Verify:* anonymous and wrong-user requests fail.
- [ ] **C:BAAS** `WEB-DBS.17` Service and admin keys never in the browser. *Verify:* search bundle and public variables.
- [ ] **C:PII** `WEB-DBS.18` Personal fields identified; only needed data collected. *Verify:* data inventory.
- [ ] **C:MULTITENANT** `WEB-DBS.19` Tenant separation enforced and tested. *Verify:* cross-tenant test.
