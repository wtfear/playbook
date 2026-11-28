---
title: "Criteria: Authentication and Authorization Module (MOD-AUTH)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/authentication-and-authorization.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
---

# Criteria: Authentication and Authorization (`MOD-AUTH`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-AUTH.01`–`MOD-AUTH.16`. Not approved agency policy until marked `status: approved`.

---

### MOD-AUTH.01 - Passwords hashed with a vetted, slow algorithm (for example Argon2id, bcrypt, scrypt); never stored or logged in plain text
- **Tag:** C:ACCOUNTS — Prevents offline cracking of user passwords if the database or backups are exposed.
- **Satisfied when:** Password storage uses Argon2id, bcrypt, or scrypt with unique per-user salts, and log/DB inspection confirms plaintext passwords are never persisted or emitted to logs.
- **Evidence:** Auth hashing config/code + DB/log inspection note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Password Storage"). Confidence: `HIGH`.

### MOD-AUTH.02 - Established auth library or provider used, not home-made crypto or session code
- **Tag:** C:ACCOUNTS — Eliminates subtle timing, token-forgery, and session-fixation bugs in custom auth code.
- **Satisfied when:** Authentication, JWT/session signing, and OAuth/OIDC flows use a vetted framework library or managed identity provider rather than custom cryptographic or session primitives.
- **Evidence:** Dependency/architecture review note naming the auth library or provider.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-AUTH.03 - Sessions or tokens expire, and are invalidated on logout and password change; session cookies are Secure, HttpOnly, and SameSite
- **Tag:** C:ACCOUNTS — Limits window of stolen session tokens and prevents cookie theft via XSS or CSRF.
- **Satisfied when:** Session/token TTLs are bounded, logout and password-change invalidate active server sessions/refresh tokens, and auth cookies set `Secure`, `HttpOnly`, and `SameSite=Lax` (or `Strict`).
- **Evidence:** Session config + integration test log verifying logout/password-change revocation and cookie flags.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & OWASP Session Management Cheat Sheet. Confidence: `HIGH`.

### MOD-AUTH.04 - Login protected against brute force (rate limit, lockout, or delay)
- **Tag:** C:ACCOUNTS — Blocks automated credential-stuffing and password-guessing attacks.
- **Satisfied when:** Login and token endpoints enforce per-IP and/or per-account rate limits or progressive backoff returning HTTP `429` after repeated failures.
- **Evidence:** Rate-limit middleware config + automated `429` negative test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & `MOD-API.10`. Confidence: `HIGH`.

### MOD-AUTH.05 - Password reset links are single-use and expiring, and do not reveal whether an account exists
- **Tag:** C:ACCOUNTS — Prevents token replay and account-enumeration attacks via password-reset forms.
- **Satisfied when:** Reset tokens expire after a bounded window, are invalidated immediately upon first use, and reset endpoints return identical generic responses for registered and unregistered emails.
- **Evidence:** Password-reset handler + integration tests for token reuse, expiry, and generic response.
- **Basis:** OWASP Forgot Password Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html`, OWASP, accessed 2026-11-28 — external reference, not policy). Confidence: `HIGH`.

### MOD-AUTH.06 - Roles and permissions defined; least privilege by default
- **Tag:** C:ACCOUNTS — Prevents newly registered users or default service roles from inheriting admin capabilities.
- **Satisfied when:** A documented role/permission matrix defines each role's allowed actions, and new accounts default to the lowest-privilege standard role.
- **Evidence:** Role-permission matrix in repo + RBAC middleware config.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Access Control"). Confidence: `HIGH`.

### MOD-AUTH.07 - Object-level checks: a user cannot open another user's records by changing an ID in the URL
- **Tag:** C:ACCOUNTS — Mitigates Broken Object Level Authorization (`IDOR` / `OWASP API1`).
- **Satisfied when:** Every resource fetch/mutation scopes queries by the authenticated `user_id` (or `tenant_id` + role) and negative tests return `403`/`404` when requesting another user's ID.
- **Evidence:** Authorization helper/query code + cross-user IDOR negative test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Broken Access Control"). Confidence: `HIGH`.

### MOD-AUTH.08 - Admin area separated and protected more strongly; default and test accounts removed before launch
- **Tag:** C:ACCOUNTS — Prevents unauthorized access to privileged admin dashboards via seeded dev credentials.
- **Satisfied when:** Admin routes enforce explicit admin-role checks (and IP/MFA hardening where configured), and pre-launch DB check confirms zero seeded/default test accounts exist in production.
- **Evidence:** Admin route guard + pre-launch production account audit note.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `HIGH`.

### MOD-AUTH.09 - Email verification at sign-up where identity matters
- **Tag:** C:ACCOUNTS — Stops attackers from registering unverified accounts under another person's email address.
- **Satisfied when:** Sign-up sends a time-limited verification token to the user's email and restricts sensitive actions until verification completes (where identity is required by project scope).
- **Evidence:** Verification flow test log or N/A scope note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `MEDIUM`.

### MOD-AUTH.10 - CSRF protection on state-changing requests where cookie-based sessions are used
- **Tag:** C:ACCOUNTS — Blocks cross-site request forgery attacks against authenticated browser sessions.
- **Satisfied when:** Cookie-authenticated state-changing endpoints validate anti-CSRF tokens (or framework double-submit/origin checks) alongside `SameSite` cookies, verified by rejecting forged cross-origin requests.
- **Evidence:** CSRF middleware config + negative cross-origin test output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & OWASP CSRF Cheat Sheet. Confidence: `HIGH`.

### MOD-AUTH.11 - Permission tests: each role can do only what it should, including tampering with IDs
- **Tag:** C:ACCOUNTS — Verifies the full role-by-endpoint authorization matrix automatically in CI.
- **Satisfied when:** Automated test suite exercises allowed and disallowed endpoints across every defined role (including unauthenticated and tampered-ID cases) with 100% pass rate.
- **Evidence:** Role-matrix integration test suite + passing CI log.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-04-quality-attributes.md` (`CORE-TQLT.05`). Confidence: `HIGH`.

### MOD-AUTH.12 - Deleting or exporting a user's data is possible if the law requires it or the client promised it
- **Tag:** C:ACCOUNTS — Enables compliance with GDPR/DPDP data-subject access and erasure requests (`Legal decides scope`).
- **Satisfied when:** Documented endpoint or admin workflow exports a user's personal data in machine-readable format and deletes/anonymizes user records per Legal-approved retention rules.
- **Evidence:** Export/deletion test log + Legal scope confirmation (or N/A note).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, GDPR/DPDP). Confidence: `HIGH`.

### MOD-AUTH.13 - Multi-factor authentication for admin users (strongly recommended)
- **Tag:** O — Protects high-privilege admin accounts against phished or reused passwords.
- **Satisfied when:** Admin accounts require TOTP, WebAuthn/passkey, or provider-enforced MFA at sign-in.
- **Evidence:** Auth provider MFA policy screenshot or config.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-AUTH.14 - Social login or single sign-on
- **Tag:** O — Supports OAuth/OIDC/SAML login where requested by client scope.
- **Satisfied when:** OAuth/OIDC/SAML provider integration validates `state`/`nonce`/signatures and links accounts safely without email-takeover collisions.
- **Evidence:** SSO/OAuth integration test log.
- **Basis:** OWASP OAuth 2.0 Security Cheat Sheet (`https://cheatsheetseries.owasp.org/`, OWASP, accessed 2026-11-28 — external reference, not policy). Confidence: `MEDIUM`.

### MOD-AUTH.15 - Session list and "log out everywhere"
- **Tag:** O — Lets users revoke compromised devices or forgotten sessions independently.
- **Satisfied when:** Users can view active sessions/devices and trigger a revoke-all action that invalidates all active tokens/sessions.
- **Evidence:** Session-revocation integration test or UI check.
- **Basis:** OWASP Session Management Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html`, OWASP, accessed 2026-11-28 — external reference, not policy). Confidence: `MEDIUM`.

### MOD-AUTH.16 - Audit log of sign-ins and permission changes
- **Tag:** O — Provides forensic visibility into account compromises and privilege escalations.
- **Satisfied when:** Sign-in successes/failures, password resets, and role/permission mutations write immutable audit entries with timestamp, actor ID, target ID, and IP/user-agent.
- **Evidence:** Audit log schema + sample audit query output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.
