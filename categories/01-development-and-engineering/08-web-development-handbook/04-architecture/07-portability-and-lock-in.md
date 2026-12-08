---
title: "Portability and Lock-In"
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

# Portability and Lock-In

## 1. Purpose & Scope
Ensure clients retain ownership and practical portability of their code, data, and domain.

## 2. Roles & Handoffs
Tech Lead evaluates lock-in trade-offs; Delivery Lead aligns with client expectations.

## 3. When It Applies
All client projects, especially SaaS and CMS builds.

## 4. Core Standards & Rules
- Use standard exportable formats for content and database backups.
- Document any proprietary platform lock-in trade-offs explicitly.

## 5. Practical Steps
1. Identify platform-specific features (proprietary auth, proprietary DB, proprietary edge runtime).
2. Ensure data export/backup paths are tested.

## 6. Verification Criteria
- [ ] Lock-in trade-offs and data-export strategy are documented.

## 7. Evidence & Artifacts
- Architecture notes / Decision Record.

## 8. Common Pitfalls & Open Questions
- Building a client’s core business into a closed vendor workflow with no data export.
