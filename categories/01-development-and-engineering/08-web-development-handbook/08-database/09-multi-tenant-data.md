---
title: "Multi-Tenant Data"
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

# Multi-Tenant Data

## 1. Purpose & Scope
Prevent cross-tenant data leaks in B2B SaaS and multi-org applications.

## 2. Roles & Handoffs
Backend Developer enforces tenant scoping; Security Reviewer verifies isolation tests.

## 3. When It Applies
Multi-tenant SaaS and multi-organization portals.

## 4. Core Standards & Rules
- Derive `tenant_id` from authenticated server session/membership—never trust client-supplied `tenant_id` alone.
- Enforce tenant scoping on every query, cache key, background job, and file path (or use DB Row-Level Security).

## 5. Practical Steps
1. Implement centralized tenant context / RLS policies.
2. Write negative integration tests proving Tenant A cannot read/write Tenant B records.

## 6. Verification Criteria
- [ ] Cross-tenant access tests fail with `403`/`404` across APIs and file downloads.

## 7. Evidence & Artifacts
- Automated tenant-isolation test suite results.

## 8. Common Pitfalls & Open Questions
- Forgetting `WHERE tenant_id = ?` on a single admin export or search endpoint.
