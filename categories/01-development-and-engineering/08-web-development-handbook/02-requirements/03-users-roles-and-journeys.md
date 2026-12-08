---
title: "Users, Roles, and Journeys"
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

# Users, Roles, and Journeys

## 1. Purpose & Scope
Clarify who uses the system, what each role can do, and which journeys are mission-critical.

## 2. Roles & Handoffs
Delivery Lead & Designer map journeys; Backend Developer models roles and permissions.

## 3. When It Applies
All projects, especially web apps, e-commerce, and CMS workflows.

## 4. Core Standards & Rules
- Define every user role (e.g., guest, customer, editor, org admin, support) and its boundaries.
- Identify top 3–5 critical journeys that must be covered by E2E/acceptance tests.

## 5. Practical Steps
1. List user types and role matrix.
2. Map key end-to-end journeys including edge cases (password reset, failed payment, empty state).

## 6. Verification Criteria
- [ ] Role-permission matrix and critical user journeys are documented.

## 7. Evidence & Artifacts
- User role matrix and journey diagrams/notes.

## 8. Common Pitfalls & Open Questions
- Forgetting admin/staff moderation or support workflows until UAT.
