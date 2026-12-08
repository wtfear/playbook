---
title: "Reliability and Resilience"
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

# Reliability and Resilience

## 1. Purpose & Scope
Ensure applications handle external failures, traffic spikes, and bad inputs gracefully without silent data loss.

## 2. Roles & Handoffs
Backend/Full-stack Developer implements timeouts, retries, and fallbacks; DevOps/Lead verifies backups and health checks.

## 3. When It Applies
All web applications, APIs, e-commerce sites, and third-party integrations.

## 4. Core Standards & Rules
- Every outbound HTTP/API call has an explicit timeout.
- Retries use bounded backoff and apply only to idempotent operations.
- Critical user flows display clear fallback or error states when dependencies fail.

## 5. Practical Steps
1. Identify external dependencies and single points of failure during architecture.
2. Add timeouts, circuit-breaking/fallbacks, and health-check endpoints.
3. Test failure modes (e.g., third-party API down or slow) in staging.

## 6. Verification Criteria
- [ ] Outbound integrations specify explicit timeouts and error handling.
- [ ] Health-check endpoint verifies app and critical dependency readiness.

## 7. Evidence & Artifacts
- Code review / config showing timeout values.
- Staging failure-mode test log.

## 8. Common Pitfalls & Open Questions
- Unbounded retries causing cascading failures or duplicate charges.
- Swallowing errors silently and returning HTTP 200.

## Verification Checkbook (`WEB-ERR` — 9 items)

- [ ] **M** `WEB-ERR.01` Errors logged with context and no secrets. *Verify:* log sample.
- [ ] **M** `WEB-ERR.02` Form submissions fail safely; user sees what happened. *Verify:* fault test.
- [ ] **M** `WEB-ERR.03` Defined behaviour when an outside service is down. *Verify:* switch off in staging.
- [ ] **M** `WEB-ERR.04` Retries wait between attempts and stop at a limit. *Verify:* configuration.
- [ ] **M** `WEB-ERR.05` Repeatable operations (payments, webhooks, emails) are safe to repeat. *Verify:* repeat test.
- [ ] **M** `WEB-ERR.06` Background jobs have failure handling and visibility. *Verify:* failed-job test.
- [ ] **M** `WEB-ERR.07` Unexpected conditions handled safely rather than crashing or failing open. *Verify:* fault injection.
- [ ] **O** `WEB-ERR.08` Maintenance-mode page. *Verify:* switch on.
- [ ] **O** `WEB-ERR.09` Fallbacks or circuit breakers for key dependencies. *Verify:* fault test.
