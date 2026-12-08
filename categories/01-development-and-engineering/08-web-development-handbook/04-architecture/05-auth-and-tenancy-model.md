---
title: "Auth and Tenancy Model"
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

# Auth and Tenancy Model

## 1. Purpose & Scope
Design authentication, authorization, and multi-tenancy cleanly before writing feature code.

## 2. Roles & Handoffs
Backend/Tech Lead designs auth & tenancy; Security Reviewer verifies isolation.

## 3. When It Applies
Any project with user accounts, admin portals, or multi-tenant SaaS.

## 4. Core Standards & Rules
- Prefer established auth providers or battle-tested libraries over custom crypto/session schemes.
- Define tenant isolation model (row-level scoping, schema, or DB-per-tenant) and enforce it server-side.

## 5. Practical Steps
1. Choose auth mechanism (session cookies, OAuth/OIDC, JWT) and RBAC roles.
2. Define tenant boundary checks on every query and API route.

## 6. Verification Criteria
- [ ] Auth and tenancy model documented and reviewed before implementation.

## 7. Evidence & Artifacts
- Auth & tenancy Decision Record.

## 8. Common Pitfalls & Open Questions
- Forgetting tenant ID filtering on background jobs or file-download endpoints.
