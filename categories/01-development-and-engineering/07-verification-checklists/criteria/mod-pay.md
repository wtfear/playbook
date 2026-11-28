---
title: "Criteria: Payments and E-Commerce Module (MOD-PAY)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/payments-and-ecommerce.md"
  - "../../02-service-specialties/e-commerce-and-transactional-web.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
---

# Criteria: Payments and E-Commerce (`MOD-PAY`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-PAY.01`–`MOD-PAY.24`. Not approved agency policy until marked `status: approved`.

---

### MOD-PAY.01 - Hosted or tokenised checkout used, so card numbers never touch our servers
- **Tag:** C:PAY — Keeps the application within PCI DSS SAQ-A scope and eliminates raw cardholder data liability.
- **Satisfied when:** Checkout uses a PCI-compliant hosted page or client-side tokenization SDK (e.g., Stripe Elements/Checkout, Razorpay Checkout — candidate examples), and server code/logs never receive or store PAN/CVV fields.
- **Evidence:** Checkout integration code + network/log inspection confirming zero raw card fields hit backend.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2, PCI SAQ-A). Confidence: `HIGH`.

### MOD-PAY.02 - Payment status confirmed by the provider's webhook, not by the browser redirect
- **Tag:** C:PAY — Prevents users from spoofing "paid" order states via client redirect URLs or dropped browser tabs.
- **Satisfied when:** Order/payment state transitions to `paid` strictly inside a cryptographically verified webhook handler (or server-verified payment intent status), never on success-redirect URL alone.
- **Evidence:** Webhook state-machine code + integration test verifying redirect alone does not mark order paid.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3, "Payment Gateways"). Confidence: `HIGH`.

### MOD-PAY.03 - Duplicate payments and orders prevented (idempotency keys; disabling the button is not enough)
- **Tag:** C:PAY — Prevents double-charging customers on network retries or concurrent submissions.
- **Satisfied when:** Payment-intent creation and order placement pass deterministic `Idempotency-Key` values to the payment provider and enforce DB uniqueness constraints on order/payment references.
- **Evidence:** Idempotency key code + duplicate-submission integration test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Idempotency"). Confidence: `HIGH`.

### MOD-PAY.04 - Failed, cancelled, and pending payments handled with clear messages
- **Tag:** C:PAY — Prevents orders from sticking in ambiguous states when cards decline or 3DS times out.
- **Satisfied when:** UI and state machine handle `failed`, `cancelled`, and `pending`/`requires_action` payment states with explicit user-facing recovery paths and zero orphan paid records.
- **Evidence:** Sandbox test matrix covering decline, cancel, and pending/3DS flows.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.05 - Refund and partial refund flow defined and tested
- **Tag:** C:PAY — Ensures refunds reconcile accurately with the payment provider and order ledger.
- **Satisfied when:** Full and partial refund operations call the provider API, handle refund webhooks idempotently, and update order/ledger status cleanly in sandbox tests.
- **Evidence:** Refund integration test log + webhook handling verification.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.06 - Test-mode scenarios run before going live (success, decline, extra authentication, timeout)
- **Tag:** C:PAY — Verifies end-to-end payment edge cases in provider sandbox before real money moves.
- **Satisfied when:** Recorded sandbox QA run covers successful charge, card decline, 3DS/OTP challenge, and webhook delay/timeout scenarios with zero unhandled errors.
- **Evidence:** Dated sandbox QA test report attached to release gate.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 5). Confidence: `HIGH`.

### MOD-PAY.07 - Live keys switched on and verified with a real low-value transaction at launch
- **Tag:** C:PAY — Catches misconfigured live webhooks, currency settings, or account restrictions immediately at cutover.
- **Satisfied when:** Production env uses live provider keys + live webhook signing secret, and a real low-value launch transaction (followed by refund/void) confirms webhook delivery and settlement.
- **Evidence:** Launch live-transaction + refund confirmation screenshot/receipt.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.08 - Amounts and currency handled precisely and shown consistently
- **Tag:** C:PAY — Prevents floating-point rounding drift and currency-unit (`100` vs `1.00`) mismatches.
- **Satisfied when:** Monetary values are stored and calculated in integer minor units or fixed-point `DECIMAL` (`MOD-DB.03`) with explicit ISO 4217 currency codes across DB, API, provider calls, and UI.
- **Evidence:** Schema/API payload check + currency arithmetic unit test pass.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/criteria/mod-db.md` (`MOD-DB.03`). Confidence: `HIGH`.

### MOD-PAY.09 - Settlement and reconciliation approach agreed with the client and Finance
- **Tag:** C:PAY — Ensures Finance and the client can match bank payouts against orders, fees, and refunds.
- **Satisfied when:** Written handover/Finance note records settlement schedule, payout reporting source, and how order IDs map to payment-provider transaction IDs.
- **Evidence:** Written Finance/client reconciliation alignment note.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 7, Finance handoff). Confidence: `HIGH`.

### MOD-PAY.10 - Tax, invoice, and receipt requirements identified (Finance and Legal decide; for example GST invoices for Indian clients)
- **Tag:** C:PAY — Ensures tax calculation, invoice numbering, and receipts comply with client jurisdiction rules.
- **Satisfied when:** Finance/Legal-approved tax and invoice fields (e.g., tax IDs, sequential invoice numbers, itemized receipts) are documented and verified in generated invoices/receipts.
- **Evidence:** Finance/Legal requirement sign-off + sample generated invoice/receipt.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 7, Finance & Legal boundary). Confidence: `HIGH`.

### MOD-PAY.11 - Catalogue model covers variants, pricing, media, and stock
- **Tag:** C:SHOP — Prevents schema rework when products have SKUs, options, or inventory tracking.
- **Satisfied when:** Product schema supports SKUs/variants, unit price, media assets, and stock availability flags/counts matching client catalogue rules.
- **Evidence:** Catalogue schema/migration + admin/API verification.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.12 - Inventory updates safe against overselling at the same moment
- **Tag:** C:SHOP — Prevents two concurrent buyers from purchasing the last unit in stock.
- **Satisfied when:** Stock decrement uses atomic DB conditional updates (`WHERE stock >= qty`), row locks, or transactional reservation, verified by a concurrent checkout test.
- **Evidence:** Stock-decrement query/migration + concurrency test output.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2–3). Confidence: `HIGH`.

### MOD-PAY.13 - Cart persists across sessions and recalculates totals server-side when prices change
- **Tag:** C:SHOP — Blocks client-side price tampering and keeps cart totals accurate if catalogue prices or promos change.
- **Satisfied when:** Checkout ignores client-submitted prices/totals, recalculates line items, discounts, tax, and shipping strictly on the server from current DB prices, and persists cart state across sessions.
- **Evidence:** Server-side total calculation code + price-tamper negative integration test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & `e-commerce-and-transactional-web.md`. Confidence: `HIGH`.

### MOD-PAY.14 - Shipping, tax, and discount rules implemented from client-approved rules
- **Tag:** C:SHOP — Ensures checkout math matches commercial rules for promo stacking, tax nexus, and shipping tiers.
- **Satisfied when:** Automated unit/integration tests verify shipping tiers, tax rates, and coupon/discount edge cases against client-signed rules.
- **Evidence:** Client rule sign-off + pricing/discount test suite log.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.15 - Order lifecycle states defined (placed, paid, packed, shipped, delivered, cancelled, refunded)
- **Tag:** C:SHOP — Prevents invalid state transitions (such as shipping an unpaid order or refunding twice).
- **Satisfied when:** Order state machine enumerates valid states and allowed transitions, rejecting invalid transitions in server code and tests.
- **Evidence:** Order state-machine definition + invalid-transition test log.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.16 - Order confirmation and status messages sent and tested
- **Tag:** C:SHOP — Ensures customers receive accurate receipts and fulfillment updates.
- **Satisfied when:** Order placed, shipped, cancelled, and refunded triggers dispatch transactional messages asynchronously (`MOD-MSG`) with verified templates and order details in staging.
- **Evidence:** Staging email/message delivery log + template review.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3). Confidence: `HIGH`.

### MOD-PAY.17 - Admin can view, search, and manage orders without database access
- **Tag:** C:SHOP — Lets client operations teams fulfill, cancel, and refund orders safely via UI.
- **Satisfied when:** Authenticated admin dashboard supports order search, status updates, and refund actions without requiring direct DB queries.
- **Evidence:** Admin order-management UI walkthrough / QA sign-off.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.18 - Guest versus account checkout decided
- **Tag:** C:SHOP — Aligns checkout UX and order-lookup access control with client requirements.
- **Satisfied when:** Project scope records whether guest checkout is enabled and ensures guest order-lookup links use unguessable signed/expiring tokens rather than sequential IDs.
- **Evidence:** Scope decision note + guest order-lookup authorization test.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.19 - Fraud and abuse basics considered (rate limits, address checks, provider fraud tools)
- **Tag:** C:SHOP — Reduces card-testing bot attacks and fraudulent checkout abuse.
- **Satisfied when:** Checkout and promo-code endpoints enforce rate limits, bot/CAPTCHA or velocity checks where enabled, and provider AVS/CVC/fraud rules.
- **Evidence:** Rate-limit config + provider fraud-settings screenshot.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2) & `MOD-API.10`. Confidence: `HIGH`.

### MOD-PAY.20 - Order records kept as long as the law requires (Legal and Finance decide)
- **Tag:** C:SHOP — Prevents accidental deletion of financial/tax records required by statutory retention laws.
- **Satisfied when:** User-deletion workflows preserve anonymized/statutory order and invoice ledger rows for the Legal/Finance-approved retention period (`MOD-DB.17`).
- **Evidence:** Legal/Finance retention note + account-deletion preservation test.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/criteria/mod-db.md` (`MOD-DB.17`). Confidence: `HIGH`.

### MOD-PAY.21 - Product pages carry unique metadata and structured data (see `WEB-SEO`)
- **Tag:** C:SHOP — Enables rich product search results (price, availability) and prevents duplicate-meta SEO penalties.
- **Satisfied when:** Product templates render unique title/description, canonical URL, and `Product` Schema.org JSON-LD (`WEB-SEO.13`) validated without errors.
- **Evidence:** Rich Results / Schema validator output on sample product URL.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/criteria/web-seo.md` (`WEB-SEO.13`). Confidence: `HIGH`.

### MOD-PAY.22 - Abandoned-cart messages (needs consent rules from Legal)
- **Tag:** O — Recovers lost checkouts only where marketing consent rules allow.
- **Satisfied when:** Abandoned-cart reminders trigger only for users meeting Legal-approved opt-in/consent criteria with a working unsubscribe link.
- **Evidence:** Legal consent sign-off + staging trigger test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `MEDIUM`.

### MOD-PAY.23 - Search, filtering, and sorting tuned for the catalogue size
- **Tag:** O — Keeps product discovery fast and accurate as SKU count grows.
- **Satisfied when:** Catalogue search/filter queries use indexed fields or a dedicated search index and enforce pagination caps (`MOD-API.04`).
- **Evidence:** Query/index review or search benchmark log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.

### MOD-PAY.24 - Reviews, wishlists, recommendations
- **Tag:** O — Adds conversion features when included in client SOW.
- **Satisfied when:** User-generated reviews sanitize HTML/XSS, enforce verified-purchase or moderation rules if configured, and scope wishlist/recommendation queries per user.
- **Evidence:** Feature QA checklist + XSS/AuthZ test log.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2). Confidence: `MEDIUM`.
