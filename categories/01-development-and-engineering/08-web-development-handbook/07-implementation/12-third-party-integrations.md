---
title: "Third-Party Integrations"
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

# Third-Party Integrations

## 1. Purpose & Scope
Keep external integrations observable, fault-tolerant, and isolated from core user requests.

## 2. Roles & Handoffs
Backend Developer builds adapters; Delivery Lead confirms API quotas and credentials.

## 3. When It Applies
Projects integrating external SaaS APIs.

## 4. Core Standards & Rules
- Set explicit connect/read timeouts on every external request.
- Handle rate limits (`429`) and transient failures gracefully without crashing user flows.

## 5. Practical Steps
1. Review vendor rate limits, auth refresh, and sandbox behavior.
2. Implement adapter with structured error logging and fallback behavior.

## 6. Verification Criteria
- [ ] Integration handles vendor timeout or `5xx` without unhandled crashes.

## 7. Evidence & Artifacts
- Integration test or mocked failure-mode test log.

## 8. Common Pitfalls & Open Questions
- Blocking checkout completion on a slow, non-critical CRM sync.

## Verification Checkbook (`WEB-INT` — 16 items)

- [ ] **C:INTEGRATIONS** `WEB-INT.01` Each service listed with purpose, account owner, cost, limits. *Verify:* register.
- [ ] **C:INTEGRATIONS** `WEB-INT.02` Keys stored as secrets, with the narrowest permissions. *Verify:* settings review.
- [ ] **C:INTEGRATIONS** `WEB-INT.03` Tested in the provider sandbox; known sandbox-versus-production differences noted. *Verify:* test record.
- [ ] **C:INTEGRATIONS** `WEB-INT.04` Rate limits and quotas handled. *Verify:* load test or review.
- [ ] **C:INTEGRATIONS** `WEB-INT.05` Terms and data use checked (Legal decides). *Verify:* Legal note.
- [ ] **C:INTEGRATIONS** `WEB-INT.06` Exit route and renewal dates recorded. *Verify:* register.
- [ ] **C:PAY** `WEB-INT.07` Hosted or tokenised checkout; no card numbers on our servers. *Verify:* network inspection.
- [ ] **C:PAY** `WEB-INT.08` Payment status confirmed by provider webhook, not browser redirect. *Verify:* flow test.
- [ ] **C:PAY** `WEB-INT.09` Duplicate payments and orders prevented. *Verify:* repeat test.
- [ ] **C:PAY** `WEB-INT.10` Failed, cancelled, pending, and refunded payments handled. *Verify:* test scenarios.
- [ ] **C:PAY** `WEB-INT.11` Test scenarios run, then live verified with a real low-value transaction. *Verify:* records.
- [ ] **C:PAY** `WEB-INT.12` Payment pages have no unneeded third-party scripts. *Verify:* script inventory.
- [ ] **C:PAY** `WEB-INT.13` Tax, invoice, and receipt rules identified (Finance and Legal decide). *Verify:* note.
- [ ] **C:SHOP** `WEB-INT.14` Catalogue, stock safe from overselling, cart, shipping, order states, admin order tools. *Verify:* order walkthrough.
- [ ] **C:EMAIL** `WEB-INT.15` Transactional email via a reputable provider with SPF, DKIM, and DMARC verified. *Verify:* record checker.
- [ ] **C:EMAIL** `WEB-INT.16` Bounces handled; unsubscribe and consent where required (Legal decides); no header injection. *Verify:* tests.
