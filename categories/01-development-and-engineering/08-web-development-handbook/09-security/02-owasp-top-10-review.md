---
title: "OWASP Top 10 Review"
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

# OWASP Top 10 Review

## 1. Purpose & Scope
Verify codebases against industry-standard web vulnerability classes.

## 2. Roles & Handoffs
Developers write defensive code; Reviewer/QA runs OWASP check before release.

## 3. When It Applies
All dynamic web apps, APIs, and CMS platforms.

## 4. Core Standards & Rules
- Check access control, cryptographic/session hygiene, injection, insecure design, misconfiguration, and SSRF.
- Never leave debug modes, stack traces, or default credentials active in staging/production.

## 5. Practical Steps
1. Review auth, input handling, error responses, and admin surfaces against OWASP Top 10.
2. Log and remediate any high/critical findings prior to release.

## 6. Verification Criteria
- [ ] OWASP Top 10 review completed with zero unresolved critical/high findings.

## 7. Evidence & Artifacts
- Completed OWASP review checklist in PR or release notes.

## 8. Common Pitfalls & Open Questions
- Assuming a modern framework automatically prevents broken access control (IDOR).

## Verification Checkbook (`WEB-SEC` — 21 items)

> **Reference Standard:** Checks in this section align with the **OWASP Top 10:2025** edition as an external baseline (not an invented agency SLA).

- [ ] **M** `WEB-SEC.01` Whole site on HTTPS; HTTP redirects; HSTS enabled. *Verify:* header check. *(Reference: OWASP Top 10:2025 edition.)*
- [ ] **M** `WEB-SEC.02` Reviewed against the OWASP Top 10 (2025 edition) with a note per category. *Verify:* review table.
- [ ] **M** `WEB-SEC.03` Queries parameterised; no string-built SQL. *Verify:* code search.
- [ ] **M** `WEB-SEC.04` Output encoded against cross-site scripting; user HTML sanitised if allowed. *Verify:* injection test.
- [ ] **M** `WEB-SEC.05` Security headers set: content security policy where feasible, content-type, framing, referrer. *Verify:* header scan.
- [ ] **M** `WEB-SEC.06` Cookies Secure, HttpOnly where possible, with SameSite. *Verify:* cookie inspection.
- [ ] **C:ACCOUNTS** `WEB-SEC.07` CSRF protection on state-changing requests with cookie sessions. *Verify:* forged-request test.
- [ ] **M** `WEB-SEC.08` Server fetches of user-supplied URLs restricted (SSRF). *Verify:* internal-address test.
- [ ] **M** `WEB-SEC.09` Redirect targets from input limited to approved destinations. *Verify:* open-redirect test.
- [ ] **M** `WEB-SEC.10` File names and paths from users cannot escape their folder. *Verify:* traversal test.
- [ ] **M** `WEB-SEC.11` Host header and template inputs not trusted. *Verify:* code review.
- [ ] **M** `WEB-SEC.12` Error messages and stack traces hidden. *Verify:* force errors.
- [ ] **M** `WEB-SEC.13` Debug mode, test endpoints, default credentials, sample data removed from production. *Verify:* production scan.
- [ ] **M** `WEB-SEC.14` Personal data minimised, protected in transit and at rest. *Verify:* data flow review.
- [ ] **M** `WEB-SEC.15` Basic security testing before launch: authentication, forms, access control, headers. *Verify:* test report.
- [ ] **C:UPLOADS** `WEB-SEC.16` Uploads limited by type and size, checked server-side, stored privately, never executed. *Verify:* hostile file test.
- [ ] **C:AIGEN** `WEB-SEC.17` Builder and platform default settings reviewed for security and privacy. *Verify:* settings review.
- [ ] **O** `WEB-SEC.18` Subresource integrity on third-party scripts. *Verify:* tag check.
- [ ] **O** `WEB-SEC.19` Threat-model session. *Verify:* notes.
- [ ] **O** `WEB-SEC.20` Independent penetration test for high-risk projects. *Verify:* report and closure.
- [ ] **O** `WEB-SEC.21` Vulnerability reporting contact (security.txt). *Verify:* file present.
