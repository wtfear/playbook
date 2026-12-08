---
title: "Pre-Release Security Gate"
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

# Pre-Release Security Gate

## 1. Purpose & Scope
Provide a single clear sign-off gate confirming all baseline security controls are active in production.

## 2. Roles & Handoffs
Tech Lead & Peer/Security Reviewer sign off; Delivery Lead blocks launch on critical gaps.

## 3. When It Applies
Every production launch and major release.

## 4. Core Standards & Rules
- No production launch with known critical/high security vulnerabilities or exposed secrets.
- Confirm production env vars, TLS, headers, auth, rate limits, and webhook secrets are active.

## 5. Practical Steps
1. Review Phase 09 checks and CI scan results.
2. Verify production config (separate from staging keys) and sign off.

## 6. Verification Criteria
- [ ] All mandatory pre-release security checks pass and are signed off.

## 7. Evidence & Artifacts
- Completed security gate checklist in release record.

## 8. Common Pitfalls & Open Questions
- Leaving staging test accounts or bypass flags enabled in production.
