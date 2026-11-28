---
title: "Module: Authentication and Authorization (MOD-AUTH)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
---

# Module: Authentication and Authorization (`MOD-AUTH`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `ACCOUNTS` flag is active.

## Authentication and Authorization

Verifies password hashing, vetted auth libraries, session/cookie expiration, brute-force defenses, CSRF protection, role-based least privilege, object-level (IDOR) checks, admin hardening, and user data export/deletion. Prevents account takeovers, privilege escalation, and cross-user data exposure.

**Source playbooks:** [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2 & 4), [`validation-across-lifecycle.md`](../../04-engineering-standards/validation-across-lifecycle.md) (Sec 2).

- [ ] **C:ACCOUNTS** `MOD-AUTH.01` Passwords hashed with a vetted, slow algorithm (for example Argon2id, bcrypt, scrypt); never stored or logged in plain text - [criteria](../criteria/mod-auth.md#mod-auth01)
- [ ] **C:ACCOUNTS** `MOD-AUTH.02` Established auth library or provider used, not home-made crypto or session code - [criteria](../criteria/mod-auth.md#mod-auth02)
- [ ] **C:ACCOUNTS** `MOD-AUTH.03` Sessions or tokens expire, and are invalidated on logout and password change; session cookies are Secure, HttpOnly, and SameSite - [criteria](../criteria/mod-auth.md#mod-auth03)
- [ ] **C:ACCOUNTS** `MOD-AUTH.04` Login protected against brute force (rate limit, lockout, or delay) - [criteria](../criteria/mod-auth.md#mod-auth04)
- [ ] **C:ACCOUNTS** `MOD-AUTH.05` Password reset links are single-use and expiring, and do not reveal whether an account exists - [criteria](../criteria/mod-auth.md#mod-auth05)
- [ ] **C:ACCOUNTS** `MOD-AUTH.06` Roles and permissions defined; least privilege by default - [criteria](../criteria/mod-auth.md#mod-auth06)
- [ ] **C:ACCOUNTS** `MOD-AUTH.07` Object-level checks: a user cannot open another user's records by changing an ID in the URL - [criteria](../criteria/mod-auth.md#mod-auth07)
- [ ] **C:ACCOUNTS** `MOD-AUTH.08` Admin area separated and protected more strongly; default and test accounts removed before launch - [criteria](../criteria/mod-auth.md#mod-auth08)
- [ ] **C:ACCOUNTS** `MOD-AUTH.09` Email verification at sign-up where identity matters - [criteria](../criteria/mod-auth.md#mod-auth09)
- [ ] **C:ACCOUNTS** `MOD-AUTH.10` CSRF protection on state-changing requests where cookie-based sessions are used - [criteria](../criteria/mod-auth.md#mod-auth10)
- [ ] **C:ACCOUNTS** `MOD-AUTH.11` Permission tests: each role can do only what it should, including tampering with IDs - [criteria](../criteria/mod-auth.md#mod-auth11)
- [ ] **C:ACCOUNTS** `MOD-AUTH.12` Deleting or exporting a user's data is possible if the law requires it or the client promised it - [criteria](../criteria/mod-auth.md#mod-auth12)
- [ ] **O** `MOD-AUTH.13` Multi-factor authentication for admin users (strongly recommended) - [criteria](../criteria/mod-auth.md#mod-auth13)
- [ ] **O** `MOD-AUTH.14` Social login or single sign-on - [criteria](../criteria/mod-auth.md#mod-auth14)
- [ ] **O** `MOD-AUTH.15` Session list and "log out everywhere" - [criteria](../criteria/mod-auth.md#mod-auth15)
- [ ] **O** `MOD-AUTH.16` Audit log of sign-ins and permission changes - [criteria](../criteria/mod-auth.md#mod-auth16)
