---
title: "Forms and Validation"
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

# Forms and Validation

## 1. Purpose & Scope
Ensure forms are easy to complete, accessible, and safe from invalid or abusive submissions.

## 2. Roles & Handoffs
Frontend Developer builds accessible form UX; Backend Developer enforces server validation.

## 3. When It Applies
All projects with contact forms, lead forms, auth, or checkout.

## 4. Core Standards & Rules
- Always validate and sanitize form inputs on the server, even when client validation exists.
- Associate `<label>` elements, inline error messages, and `aria-describedby` cleanly.
- Prevent accidental double submissions (disable/loading state + idempotency where needed).

## 5. Practical Steps
1. Define shared validation schema.
2. Implement spam protection (e.g., honeypot/rate limit/Turnstile) and clear confirmation states.

## 6. Verification Criteria
- [ ] Invalid payloads are rejected server-side with clear field errors.
- [ ] Form submission works via keyboard and shows loading/success/error feedback.

## 7. Evidence & Artifacts
- Automated/manual test log for valid, invalid, and duplicate submissions.

## 8. Common Pitfalls & Open Questions
- Validating only in React/browser JS and trusting raw `POST` requests.

## Verification Checkbook (`WEB-VAL` — 8 items)

- [ ] **M** `WEB-VAL.01` Every input channel listed: forms, parameters, headers, cookies, uploads, API bodies, webhooks, imports. *Verify:* inventory.
- [ ] **M** `WEB-VAL.02` Server-side validation of type, length, format, allowed values, using allow-lists where possible. *Verify:* bad-input tests.
- [ ] **M** `WEB-VAL.03` Client checks treated as convenience only. *Verify:* bypass test.
- [ ] **M** `WEB-VAL.04` Failure messages clear and free of internals. *Verify:* error review.
- [ ] **M** `WEB-VAL.05` Spam and abuse controls on public forms. *Verify:* automated submission test.
- [ ] **M** `WEB-VAL.06` User values never inserted into SQL, commands, paths, or markup unescaped. *Verify:* code search.
- [ ] **M** `WEB-VAL.07` Forms deliver to a monitored inbox or system. *Verify:* real test submission.
- [ ] **O** `WEB-VAL.08` Shared validation rules on front and back end. *Verify:* code review.
