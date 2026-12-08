---
title: "Headers, TLS, and Cookies"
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

# Headers, TLS, and Cookies

## 1. Purpose & Scope
Harden browser-side transport and execution boundaries.

## 2. Roles & Handoffs
Backend/Infra Developer configures headers and TLS; QA verifies response headers.

## 3. When It Applies
All web properties.

## 4. Core Standards & Rules
- Enforce HTTPS with automatic HTTP → HTTPS redirect and HSTS where appropriate.
- Set `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `frame-ancestors` / `X-Frame-Options`.
- Set `HttpOnly`, `Secure`, and `SameSite` on session cookies.

## 5. Practical Steps
1. Configure security headers in hosting/middleware.
2. Inspect live staging response headers and TLS certificate.

## 6. Verification Criteria
- [ ] Security headers and TLS verified on staging/production responses.

## 7. Evidence & Artifacts
- `curl -I` / browser DevTools header output.

## 8. Common Pitfalls & Open Questions
- Setting HSTS `preload` before confirming all subdomains support HTTPS.
