---
title: "Security Baseline"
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

# Security Baseline

## 1. Purpose & Scope
Protect client data, user accounts, and agency reputation with clear, verifiable security defaults.

## 2. Roles & Handoffs
All Developers follow secure coding rules; Peer Reviewer checks security impact; Lead runs pre-release security gate.

## 3. When It Applies
All projects without exception.

## 4. Core Standards & Rules
- Never commit secrets, API keys, or credentials to git.
- Enforce HTTPS/TLS everywhere in production with secure cookie flags.
- Enforce authentication and authorization server-side on every protected route/action.
- Escape/encode output and use parameterized queries to prevent XSS and injection.

## 5. Practical Steps
1. Enable secret scanning and dependency vulnerability alerts in repo setup.
2. Apply Phase 09 security controls during implementation.
3. Complete the Phase 09 pre-release security gate before launch.

## 6. Verification Criteria
- [ ] Zero secrets detected in git history.
- [ ] HTTPS enforced and server-side auth verified on protected endpoints.

## 7. Evidence & Artifacts
- Secret scan and dependency audit output.
- Completed Pre-Release Security Gate.

## 8. Common Pitfalls & Open Questions
- Hiding admin routes only in the frontend UI without server-side authorization.
- Leaving default admin credentials or debug endpoints enabled in production.
