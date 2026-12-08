---
title: "Webhooks and Queues"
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

# Webhooks and Queues

## 1. Purpose & Scope
Process background jobs and inbound webhooks reliably without duplicate side effects or silent drops.

## 2. Roles & Handoffs
Backend Developer implements signature verification and job workers; Ops monitors DLQs.

## 3. When It Applies
Apps receiving webhooks or running async background jobs.

## 4. Core Standards & Rules
- Verify webhook cryptographic signatures on raw request bodies; reject invalid signatures with `400`/`403` (RFC 9110).
- Enforce idempotency keys/deduplication on webhook and queue consumers.
- Configure bounded retries and a dead-letter queue (DLQ) for failed jobs.

## 5. Practical Steps
1. Return `2xx` quickly after signature verification and enqueue heavy work.
2. Test replay, out-of-order events, and permanent failure routing to DLQ.

## 6. Verification Criteria
- [ ] Invalid webhook signatures return `400`/`403`.
- [ ] Replaying the same event ID produces no duplicate side effects.

## 7. Evidence & Artifacts
- Automated tests for invalid signature and duplicate event replay.

## 8. Common Pitfalls & Open Questions
- Parsing JSON before verifying HMAC signature, breaking raw-body verification.
