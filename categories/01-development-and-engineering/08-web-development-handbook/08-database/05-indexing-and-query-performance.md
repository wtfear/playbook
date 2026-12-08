---
title: "Indexing and Query Performance"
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

# Indexing and Query Performance

## 1. Purpose & Scope
Keep read/write latency fast as data grows after launch.

## 2. Roles & Handoffs
Backend Developer adds indexes and inspects query plans; Peer Reviewer checks N+1 patterns.

## 3. When It Applies
All database-backed applications.

## 4. Core Standards & Rules
- Index foreign keys and frequent filter/sort columns.
- Eliminate N+1 queries on list views and verify `EXPLAIN` plans on heavy queries.

## 5. Practical Steps
1. Review common queries and add composite indexes matching filter + sort order.
2. Test with realistic seeded row counts in staging.

## 6. Verification Criteria
- [ ] Primary list/search endpoints avoid N+1 queries and full scans on large tables.

## 7. Evidence & Artifacts
- Index definitions in migrations and query-plan/profiling check.

## 8. Common Pitfalls & Open Questions
- Testing only with 5 seeded rows in dev and hitting timeouts at 50,000 rows in prod.
