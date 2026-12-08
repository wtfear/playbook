---
title: "E-Commerce Catalogue and Orders"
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

# E-Commerce Catalogue and Orders

## 1. Purpose & Scope
Ensure product pricing, inventory, taxes, and order state transitions remain consistent.

## 2. Roles & Handoffs
Backend/Full-stack Developer implements catalogue & order state machine; Client verifies tax/shipping rules.

## 3. When It Applies
E-commerce builds.

## 4. Core Standards & Rules
- Store money in integer minor units (cents) or exact decimals—never floating-point.
- Validate stock availability and re-calculate tax/shipping server-side before capture.

## 5. Practical Steps
1. Model SKUs, variants, inventory locks/checks, and order states.
2. Test guest checkout, promo codes, out-of-stock, and refund states.

## 6. Verification Criteria
- [ ] Order totals, tax, and shipping match server calculations across cart and checkout.
- [ ] Out-of-stock items cannot be oversold.

## 7. Evidence & Artifacts
- E2E checkout & order-state test results.

## 8. Common Pitfalls & Open Questions
- Rounding drift from using JavaScript floats for currency math.
