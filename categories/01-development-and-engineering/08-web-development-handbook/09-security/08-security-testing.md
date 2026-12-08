---
title: "Security Testing"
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

# Security Testing

## 1. Purpose & Scope
Verify security controls empirically before release rather than assuming code is safe.

## 2. Roles & Handoffs
Developers run automated scans in CI; QA/Security Reviewer runs targeted manual checks.

## 3. When It Applies
All projects (depth scaled by Risk Tier 1/2/3).

## 4. Core Standards & Rules
- Run dependency vulnerability audit, secret scan, and static checks in CI.
- Run manual negative security tests on auth, RBAC, IDOR, uploads, and webhooks for Tier 2/3.

## 5. Practical Steps
1. Run automated dependency + secret + SAST scans.
2. Execute targeted manual abuse tests on critical endpoints.

## 6. Verification Criteria
- [ ] No unresolved critical/high vulnerabilities in dependencies or scans.
- [ ] Manual auth/IDOR/webhook negative tests pass.

## 7. Evidence & Artifacts
- CI security scan outputs and manual test log.

## 8. Common Pitfalls & Open Questions
- Ignoring dependency alerts because "it is only a dev dependency" without verifying exposure.
