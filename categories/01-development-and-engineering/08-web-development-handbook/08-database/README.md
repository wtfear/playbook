---
title: "08 — Database"
document_type: index
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../00-start-here/README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# 08 — Database

Database selection, schemas, money/dates, migrations, indexing, connection pooling, PII retention, backups, and multi-tenant data.

## Topics in This Section

| Topic | Focus |
| --- | --- |
| [Database Selection](./01-database-selection.md) | Choosing managed relational, document, or key-value stores fit for purpose. |
| [Schema and Constraints](./02-schema-and-constraints.md) | Primary keys, foreign keys, uniqueness, and DB-level invariants. |
| [Money and Dates](./03-money-and-dates.md) | Integer minor units, exact decimals, UTC storage, and timezone display. |
| [Migrations and Rollbacks](./04-migrations-and-rollbacks.md) | Forward-safe, versioned schema changes. |
| [Indexing and Query Performance](./05-indexing-and-query-performance.md) | Preventing slow queries and full table scans. |
| [Connection Pooling](./06-connection-pooling.md) | Preventing connection exhaustion in serverless and container runtimes. |
| [PII and Retention](./07-pii-and-retention.md) | Data minimization, deletion, and anonymization. |
| [Backups and Restore Drills](./08-backups-and-restore-drills.md) | Automated backups and verified recovery. |
| [Multi-Tenant Data](./09-multi-tenant-data.md) | Strict tenant isolation across queries, jobs, and storage. |
