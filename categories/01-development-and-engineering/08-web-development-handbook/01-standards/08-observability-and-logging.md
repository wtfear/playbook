---
title: "Observability and Logging"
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

# Observability and Logging

## 1. Purpose & Scope
Make production issues visible and diagnosable quickly without leaking sensitive data.

## 2. Roles & Handoffs
Developer adds structured logging and error-tracking SDK; Operations/Lead configures alerts.

## 3. When It Applies
All dynamic web apps, APIs, e-commerce, and hosted platforms.

## 4. Core Standards & Rules
- Never log passwords, tokens, API keys, payment card data, or raw PII.
- Use structured logs with request/correlation IDs for server-side errors.
- Route unhandled exceptions and 5xx spikes to an error-tracking tool.

## 5. Practical Steps
1. Configure centralized logging and error tracking during project setup.
2. Verify log redaction for sensitive fields.
3. Confirm alert routing reaches the right on-call or support channel.

## 6. Verification Criteria
- [ ] Test exception appears in error tracker with stack trace and environment tag.
- [ ] Logs contain no unredacted secrets or PII.

## 7. Evidence & Artifacts
- Screenshot/link of test error event in error-tracking tool.
- Log redaction review in PR.

## 8. Common Pitfalls & Open Questions
- Logging full request bodies including `Authorization` headers or passwords.
- Alert fatigue from noisy 404s paging engineers.
