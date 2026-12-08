---
title: "Third-Party Boundaries"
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

# Third-Party Boundaries

## 1. Purpose & Scope
Isolate external vendors behind clean wrappers so vendor failures or swaps do not break the core app.

## 2. Roles & Handoffs
Tech Lead & Backend Developer design adapter boundaries; Delivery Lead confirms vendor contracts.

## 3. When It Applies
Projects integrating payments, CRM, email, search, AI, or headless CMS.

## 4. Core Standards & Rules
- Wrap third-party SDKs behind internal service/adapter interfaces.
- Verify pricing tiers, rate limits, and sandbox availability before committing.

## 5. Practical Steps
1. List all external services and their failure modes.
2. Implement clean adapter modules with timeouts and error mapping.

## 6. Verification Criteria
- [ ] External integrations are wrapped behind dedicated adapter/service modules.

## 7. Evidence & Artifacts
- Codebase structure / integration inventory.

## 8. Common Pitfalls & Open Questions
- Scattering raw vendor SDK calls across 30 UI components.
