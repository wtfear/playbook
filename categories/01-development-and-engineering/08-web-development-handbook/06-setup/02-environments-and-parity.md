---
title: "Environments and Parity"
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

# Environments and Parity

## 1. Purpose & Scope
Ensure bugs are caught in staging before production and test data never leaks into live databases.

## 2. Roles & Handoffs
Tech Lead / DevOps configures environments; Developers verify parity.

## 3. When It Applies
All projects.

## 4. Core Standards & Rules
- Separate production from staging/preview databases, storage buckets, and payment keys.
- Keep OS/runtime/Node/DB versions pinned across local, CI, staging, and production.

## 5. Practical Steps
1. Pin runtime versions (e.g., `.nvmrc`, `engines`, `.python-version`, or container image).
2. Provision isolated staging environment and verify it mirrors production config.

## 6. Verification Criteria
- [ ] Staging and production use separate databases and API keys.
- [ ] Runtime versions are pinned in repo.

## 7. Evidence & Artifacts
- Pinned runtime config file and environment inventory.

## 8. Common Pitfalls & Open Questions
- Pointing staging at the production database or Stripe live keys.
