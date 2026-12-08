---
title: "Backend and APIs"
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

# Backend and APIs

## 1. Purpose & Scope
Build predictable, secure, performant server endpoints and business logic.

## 2. Roles & Handoffs
Backend Developer implements endpoints; Peer Reviewer checks auth and edge cases.

## 3. When It Applies
All projects with custom APIs, server actions, or serverless functions.

## 4. Core Standards & Rules
- Enforce authentication and resource-level authorization on every protected endpoint.
- Validate request params, query, and body against strict schemas.
- Paginate list endpoints with bounded page sizes.

## 5. Practical Steps
1. Implement route handlers with schema validation and structured error responses.
2. Write integration tests covering auth, permissions, and malformed inputs.

## 6. Verification Criteria
- [ ] Protected endpoints return `401`/`403` for unauthenticated/unauthorized callers.
- [ ] List endpoints enforce maximum page limits.

## 7. Evidence & Artifacts
- Integration test results and API contract docs.

## 8. Common Pitfalls & Open Questions
- IDOR bugs where any logged-in user can fetch another user’s record by changing an ID.

## Verification Checkbook (`WEB-BCK` — 16 items)

- [ ] **M** `WEB-BCK.01` Every route and function checks sign-in and permission on the server. *Verify:* call without login and as the wrong user.
- [ ] **M** `WEB-BCK.02` All input validated on the server. *Verify:* bad-input tests.
- [ ] **M** `WEB-BCK.03` Consistent error format and correct status codes, no internals leaked. *Verify:* force errors.
- [ ] **M** `WEB-BCK.04` Lists paginated and bounded. *Verify:* request very large page.
- [ ] **M** `WEB-BCK.05` Timeouts on every call to another system. *Verify:* configuration review.
- [ ] **M** `WEB-BCK.06` Slow work moved to background jobs. *Verify:* job list.
- [ ] **M** `WEB-BCK.07` Configuration from the environment, not hard-coded. *Verify:* search the code.
- [ ] **M** `WEB-BCK.08` Health and readiness checks exist and reflect real dependencies. *Verify:* stop the database and observe.
- [ ] **M** `WEB-BCK.09` Graceful shutdown: in-flight requests finish before stop. *Verify:* deploy test.
- [ ] **M** `WEB-BCK.10` Scheduled jobs cannot overlap or run twice. *Verify:* lock test.
- [ ] **M** `WEB-BCK.11` Rate limits on login, forms, search, and expensive endpoints. *Verify:* burst test.
- [ ] **M** `WEB-BCK.12` CORS limited to what is needed. *Verify:* cross-origin request test.
- [ ] **M** `WEB-BCK.13` Uploaded and generated files kept in object storage or equivalent, not on the server disk. *Verify:* redeploy test.
- [ ] **C:INTEGRATIONS** `WEB-BCK.14` Incoming webhooks verified by signature and safe to receive twice. *Verify:* replay and forged-request test. *(Playbook `BAPI-ASY.05`: reject invalid webhook signatures with HTTP `400` or `403` per RFC 9110 — never `401`.)*
- [ ] **C:PUBLICAPI** `WEB-BCK.15` API documented, versioned, with a change policy. *Verify:* published reference.
- [ ] **O** `WEB-BCK.16` Caching strategy for expensive reads, with invalidation defined. *Verify:* cache test.
