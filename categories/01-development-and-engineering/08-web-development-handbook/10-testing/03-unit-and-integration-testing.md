---
title: "Unit and Integration Testing"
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

# Unit and Integration Testing

## 1. Purpose & Scope
Prove core calculations, permissions, and API handlers work across valid and invalid inputs.

## 2. Roles & Handoffs
Developers write unit/integration tests alongside features.

## 3. When It Applies
All projects with custom business logic, APIs, or data transforms.

## 4. Core Standards & Rules
- Test pricing/tax math, state transitions, auth/RBAC rules, and webhook verification.
- Use isolated test databases or clean fixtures—never production data.

## 5. Practical Steps
1. Write tests covering happy paths, boundary cases, and unauthorized/invalid inputs.
2. Run suite in CI on every PR.

## 6. Verification Criteria
- [ ] Unit and integration suites pass in CI with zero skipped critical tests.

## 7. Evidence & Artifacts
- CI test runner report.

## 8. Common Pitfalls & Open Questions
- Mocking everything so heavily that tests pass while real SQL queries fail.
