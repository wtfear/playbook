---
title: "Module: Payments and E-Commerce (MOD-PAY)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../02-service-specialties/e-commerce-and-transactional-web.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
---

# Module: Payments and E-Commerce (`MOD-PAY`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `PAY` or `SHOP` flag is active.

## Payments and E-Commerce

Verifies PCI scope reduction (hosted/tokenized checkout), webhook-confirmed payment state, idempotency, refunds, live-key cutover verification, inventory concurrency, order lifecycle, and Finance/Legal tax and retention rules. Prevents double charges, overselling, client-side price tampering, and compliance violations.

**Source playbooks:** [`e-commerce-and-transactional-web.md`](../../02-service-specialties/e-commerce-and-transactional-web.md) (Sec 2–5, Sec 7), [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 3).

- [ ] **C:PAY** `MOD-PAY.01` Hosted or tokenised checkout used, so card numbers never touch our servers - [criteria](../criteria/mod-pay.md#mod-pay01)
- [ ] **C:PAY** `MOD-PAY.02` Payment status confirmed by the provider's webhook, not by the browser redirect - [criteria](../criteria/mod-pay.md#mod-pay02)
- [ ] **C:PAY** `MOD-PAY.03` Duplicate payments and orders prevented (idempotency keys; disabling the button is not enough) - [criteria](../criteria/mod-pay.md#mod-pay03)
- [ ] **C:PAY** `MOD-PAY.04` Failed, cancelled, and pending payments handled with clear messages - [criteria](../criteria/mod-pay.md#mod-pay04)
- [ ] **C:PAY** `MOD-PAY.05` Refund and partial refund flow defined and tested - [criteria](../criteria/mod-pay.md#mod-pay05)
- [ ] **C:PAY** `MOD-PAY.06` Test-mode scenarios run before going live (success, decline, extra authentication, timeout) - [criteria](../criteria/mod-pay.md#mod-pay06)
- [ ] **C:PAY** `MOD-PAY.07` Live keys switched on and verified with a real low-value transaction at launch - [criteria](../criteria/mod-pay.md#mod-pay07)
- [ ] **C:PAY** `MOD-PAY.08` Amounts and currency handled precisely and shown consistently - [criteria](../criteria/mod-pay.md#mod-pay08)
- [ ] **C:PAY** `MOD-PAY.09` Settlement and reconciliation approach agreed with the client and Finance - [criteria](../criteria/mod-pay.md#mod-pay09)
- [ ] **C:PAY** `MOD-PAY.10` Tax, invoice, and receipt requirements identified (Finance and Legal decide; for example GST invoices for Indian clients) - [criteria](../criteria/mod-pay.md#mod-pay10)
- [ ] **C:SHOP** `MOD-PAY.11` Catalogue model covers variants, pricing, media, and stock - [criteria](../criteria/mod-pay.md#mod-pay11)
- [ ] **C:SHOP** `MOD-PAY.12` Inventory updates safe against overselling at the same moment - [criteria](../criteria/mod-pay.md#mod-pay12)
- [ ] **C:SHOP** `MOD-PAY.13` Cart persists across sessions and recalculates totals server-side when prices change - [criteria](../criteria/mod-pay.md#mod-pay13)
- [ ] **C:SHOP** `MOD-PAY.14` Shipping, tax, and discount rules implemented from client-approved rules - [criteria](../criteria/mod-pay.md#mod-pay14)
- [ ] **C:SHOP** `MOD-PAY.15` Order lifecycle states defined (placed, paid, packed, shipped, delivered, cancelled, refunded) - [criteria](../criteria/mod-pay.md#mod-pay15)
- [ ] **C:SHOP** `MOD-PAY.16` Order confirmation and status messages sent and tested - [criteria](../criteria/mod-pay.md#mod-pay16)
- [ ] **C:SHOP** `MOD-PAY.17` Admin can view, search, and manage orders without database access - [criteria](../criteria/mod-pay.md#mod-pay17)
- [ ] **C:SHOP** `MOD-PAY.18` Guest versus account checkout decided - [criteria](../criteria/mod-pay.md#mod-pay18)
- [ ] **C:SHOP** `MOD-PAY.19` Fraud and abuse basics considered (rate limits, address checks, provider fraud tools) - [criteria](../criteria/mod-pay.md#mod-pay19)
- [ ] **C:SHOP** `MOD-PAY.20` Order records kept as long as the law requires (Legal and Finance decide) - [criteria](../criteria/mod-pay.md#mod-pay20)
- [ ] **C:SHOP** `MOD-PAY.21` Product pages carry unique metadata and structured data (see `WEB-SEO`) - [criteria](../criteria/mod-pay.md#mod-pay21)
- [ ] **O** `MOD-PAY.22` Abandoned-cart messages (needs consent rules from Legal) - [criteria](../criteria/mod-pay.md#mod-pay22)
- [ ] **O** `MOD-PAY.23` Search, filtering, and sorting tuned for the catalogue size - [criteria](../criteria/mod-pay.md#mod-pay23)
- [ ] **O** `MOD-PAY.24` Reviews, wishlists, recommendations - [criteria](../criteria/mod-pay.md#mod-pay24)
