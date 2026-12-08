---
title: "Authentication and Authorization"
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

# Authentication and Authorization

## 1. Purpose & Scope
Protect user accounts and admin functions against takeover and privilege escalation.

## 2. Roles & Handoffs
Backend Developer implements auth; Security Reviewer verifies session and RBAC controls.

## 3. When It Applies
All apps with login, portals, or admin dashboards.

## 4. Core Standards & Rules
- Hash passwords with strong adaptive algorithms (e.g., Argon2id/bcrypt) or delegate to vetted IdP.
- Use `HttpOnly`, `Secure`, `SameSite` cookies for sessions; rotate session on login/privilege change.
- Rate-limit login, password reset, and OTP endpoints.

## 5. Practical Steps
1. Implement login, logout, password reset, and email verification flows.
2. Verify RBAC checks on both API routes and server-rendered pages.

## 6. Verification Criteria
- [ ] Session cookies use `HttpOnly`, `Secure`, and `SameSite` flags.
- [ ] Privilege escalation attempts are blocked server-side.

## 7. Evidence & Artifacts
- Auth integration tests and cookie/header inspection.

## 8. Common Pitfalls & Open Questions
- Leaking whether an email exists during password reset or returning predictable reset tokens.

## Verification Checkbook (`WEB-ATH` — 12 items)

- [ ] **C:ACCOUNTS** `WEB-ATH.01` Established auth library or provider used. *Verify:* code review.
- [ ] **C:ACCOUNTS** `WEB-ATH.02` Passwords hashed with a vetted slow algorithm. *Verify:* code or provider review.
- [ ] **C:ACCOUNTS** `WEB-ATH.03` Password rules favour length and screen for known-breached passwords. *Verify:* settings.
- [ ] **C:ACCOUNTS** `WEB-ATH.04` Sessions expire and end on logout and password change. *Verify:* session test.
- [ ] **C:ACCOUNTS** `WEB-ATH.05` Session credentials not readable by page scripts. *Verify:* storage inspection.
- [ ] **C:ACCOUNTS** `WEB-ATH.06` Brute-force protection on sign-in. *Verify:* repeated attempts test.
- [ ] **C:ACCOUNTS** `WEB-ATH.07` Reset links single-use, expiring, and non-revealing. *Verify:* flow test.
- [ ] **C:ACCOUNTS** `WEB-ATH.08` Roles defined; least privilege. *Verify:* role matrix.
- [ ] **C:ACCOUNTS** `WEB-ATH.09` Object-level checks: changing an ID shows another user's data? It must not. *Verify:* tamper test.
- [ ] **C:ACCOUNTS** `WEB-ATH.10` Admin area separated and protected; default and test accounts removed. *Verify:* account list.
- [ ] **O** `WEB-ATH.11` Multi-factor authentication for admins and, where fitting, users. *Verify:* setting enabled.
- [ ] **O** `WEB-ATH.12` Audit log of sign-ins and permission changes. *Verify:* log sample.
