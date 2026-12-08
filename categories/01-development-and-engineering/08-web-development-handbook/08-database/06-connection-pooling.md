---
title: "Connection Pooling"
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

# Connection Pooling

## 1. Purpose & Scope
Avoid database crashes caused by spikes in serverless functions or worker processes.

## 2. Roles & Handoffs
Backend/Infra Developer configures pooler and client singleton.

## 3. When It Applies
Serverless, edge, or horizontally scaled apps connecting to relational DBs.

## 4. Core Standards & Rules
- Use managed connection pooling (e.g., PgBouncer/platform pooler) for serverless workloads.
- Reuse DB client instances across warm invocations; set explicit pool size and idle timeouts.

## 5. Practical Steps
1. Configure pooled connection string for runtime and direct connection for migrations.
2. Load-test concurrent requests in staging.

## 6. Verification Criteria
- [ ] Connection pool limits match DB tier max connections.

## 7. Evidence & Artifacts
- Database client config and hosting/pooler settings.

## 8. Common Pitfalls & Open Questions
- Creating a new DB connection pool inside every API request handler.
