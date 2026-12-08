---
title: "Rate Limiting and Bot Protection"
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

# Rate Limiting and Bot Protection

## 1. Purpose & Scope
Protect auth endpoints, public forms, search, and costly AI/API routes from automated abuse.

## 2. Roles & Handoffs
Backend/Infra Developer configures rate limits and bot checks.

## 3. When It Applies
All public forms, auth flows, and expensive endpoints.

## 4. Core Standards & Rules
- Rate-limit login, signup, password reset, OTP, and public form endpoints.
- Protect expensive/unauthenticated endpoints against automated scraping or cost spikes.

## 5. Practical Steps
1. Configure WAF/edge or middleware rate limiting.
2. Verify `429 Too Many Requests` behavior in staging.

## 6. Verification Criteria
- [ ] Auth and public form endpoints enforce rate limits and return `429` on abuse.

## 7. Evidence & Artifacts
- Rate-limit config and burst-test output.

## 8. Common Pitfalls & Open Questions
- Rate-limiting behind a proxy without trusting the real client IP header properly, blocking all users together.
