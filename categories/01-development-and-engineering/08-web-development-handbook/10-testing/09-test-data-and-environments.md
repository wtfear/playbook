---
title: "Test Data and Environments"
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

# Test Data and Environments

## 1. Purpose & Scope
Give QA and developers reliable test data while protecting real customer privacy.

## 2. Roles & Handoffs
Backend Developer maintains seed scripts; QA manages test accounts.

## 3. When It Applies
All dynamic projects.

## 4. Core Standards & Rules
- Never copy unmasked production PII into local or shared dev environments.
- Use synthetic fixtures and sandbox payment/email credentials.

## 5. Practical Steps
1. Create deterministic seed scripts for roles, products, and edge-case states.
2. Verify staging uses sandbox payment/email keys.

## 6. Verification Criteria
- [ ] Seed script works cleanly and staging contains zero real customer PII (unless explicitly sanitized/authorized).

## 7. Evidence & Artifacts
- Seed script in repo and staging env verification.

## 8. Common Pitfalls & Open Questions
- Sending marketing or test emails to real customers from a cloned production DB.
