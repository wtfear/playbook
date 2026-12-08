---
title: "Payments and Checkout"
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

# Payments and Checkout

## 1. Purpose & Scope
Handle money reliably without storing card data or trusting client-side payment success.

## 2. Roles & Handoffs
Backend Developer integrates PSP webhooks; QA tests sandbox failure/success flows.

## 3. When It Applies
E-commerce stores, SaaS billing, and paid bookings.

## 4. Core Standards & Rules
- Use hosted checkout or tokenized PSP elements (e.g., Stripe) so raw card data never touches agency servers.
- Fulfill orders/subscriptions ONLY on verified server-side webhook or server capture—never on client redirect alone.
- Verify webhook signatures and make handlers idempotent.

## 5. Practical Steps
1. Implement server-side checkout session/intent creation with server-computed totals.
2. Handle webhook events (`succeeded`, `failed`, `refunded`, `disputed`) idempotently.

## 6. Verification Criteria
- [ ] Client-tampered prices are ignored; server calculates totals.
- [ ] Duplicate webhook deliveries do not duplicate orders or entitlements.

## 7. Evidence & Artifacts
- Sandbox test logs for success, decline, 3DS, and duplicate webhook replay.

## 8. Common Pitfalls & Open Questions
- Granting paid access when the user hits `/checkout/success` without verifying payment status.
