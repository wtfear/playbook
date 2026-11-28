---
title: "Module: Database and Data (MOD-DB)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/data-databases-and-test-data.md"
  - "../../04-engineering-standards/performance-and-capacity.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../03-delivery-lifecycle/12-retirement-and-client-exit.md"
---

# Module: Database and Data (`MOD-DB`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `DB` flag (or `PII` for data minimization/retention) is active.

## Database and Data

Verifies database engine rationale, schema integrity, monetary precision, UTC timestamps, query indexing, transactions, versioned migrations, least-privilege DB users, backups, synthetic test data, and privacy retention. Prevents data corruption, N+1 outages, production PII leaks, and unrecoverable schema failures.

**Source playbooks:** [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2–5), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 4–5), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`12-retirement-and-client-exit.md`](../../03-delivery-lifecycle/12-retirement-and-client-exit.md) (Sec 4).

- [ ] **C:DB** `MOD-DB.01` Database choice recorded with the reason (relational, document, vector, and so on) - [criteria](../criteria/mod-db.md#mod-db01)
- [ ] **C:DB** `MOD-DB.02` Schema reviewed: keys, relationships, constraints (required, unique, foreign keys), and explicit column data types - [criteria](../criteria/mod-db.md#mod-db02)
- [ ] **C:DB** `MOD-DB.03` Money stored precisely (integer minor units or decimal types, never floating point) - [criteria](../criteria/mod-db.md#mod-db03)
- [ ] **C:DB** `MOD-DB.04` Timestamps stored in UTC; time zones handled at display - [criteria](../criteria/mod-db.md#mod-db04)
- [ ] **C:DB** `MOD-DB.05` Indexes added for real query patterns; slow queries checked, including repeated-query (N+1) problems - [criteria](../criteria/mod-db.md#mod-db05)
- [ ] **C:DB** `MOD-DB.06` Multi-step changes wrapped in transactions - [criteria](../criteria/mod-db.md#mod-db06)
- [ ] **C:DB** `MOD-DB.07` Migrations versioned in the repository; no manual changes to the production schema - [criteria](../criteria/mod-db.md#mod-db07)
- [ ] **C:DB** `MOD-DB.08` Each migration has a rollback plan, rehearsed on a copy before production - [criteria](../criteria/mod-db.md#mod-db08)
- [ ] **C:DB** `MOD-DB.09` Application uses a limited-privilege database user, with separate credentials per environment - [criteria](../criteria/mod-db.md#mod-db09)
- [ ] **C:DB** `MOD-DB.10` Database not reachable from the public internet - [criteria](../criteria/mod-db.md#mod-db10)
- [ ] **C:DB** `MOD-DB.11` Automated backups on, and a restore tested at least once before launch - [criteria](../criteria/mod-db.md#mod-db11)
- [ ] **C:DB** `MOD-DB.12` Test and demo data is synthetic or anonymised, never copied from real customers - [criteria](../criteria/mod-db.md#mod-db12)
- [ ] **C:DB** `MOD-DB.13` Client-owned data can be exported in a usable format - [criteria](../criteria/mod-db.md#mod-db13)
- [ ] **C:DB** `MOD-DB.14` Database schema or entity diagram documented - [criteria](../criteria/mod-db.md#mod-db14)
- [ ] **C:PII** `MOD-DB.15` Personal and sensitive fields identified; only necessary data collected - [criteria](../criteria/mod-db.md#mod-db15)
- [ ] **C:PII** `MOD-DB.16` Retention period and deletion process decided with Legal and the client - [criteria](../criteria/mod-db.md#mod-db16)
- [ ] **O** `MOD-DB.17` Concurrency handling (for example optimistic locking) where simultaneous edits are likely - [criteria](../criteria/mod-db.md#mod-db17)
- [ ] **O** `MOD-DB.18` Soft delete versus hard delete decided per table - [criteria](../criteria/mod-db.md#mod-db18)
- [ ] **O** `MOD-DB.19` Audit trail for sensitive changes - [criteria](../criteria/mod-db.md#mod-db19)
- [ ] **O** `MOD-DB.20` Extra encryption for especially sensitive columns - [criteria](../criteria/mod-db.md#mod-db20)
- [ ] **O** `MOD-DB.21` Connection pooling and query timeouts tuned - [criteria](../criteria/mod-db.md#mod-db21)
