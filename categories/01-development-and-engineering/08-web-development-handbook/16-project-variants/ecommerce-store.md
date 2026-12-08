---
title: "Variant: E-Commerce Store"
document_type: guide
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../00-start-here/project-profile-and-flags.md"
  - "../19-go-live-gate/all-mandatory-items.md"
---

# Variant: E-Commerce Store

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Default Tier:** Tier 2 — Standard (Tier 3 if high-volume or custom PCI/fraud obligations).
- **Typical Flags:** `SHOP`, `PAY`, `DB`, `ACCOUNTS`, `EMAIL`, `SEO`, `PII`, `UPLOADS`, optional `MULTILANG`.
- **Critical Focus:** PCI SAQ-A hosted/tokenized checkout (`07-implementation/08-payments-and-checkout.md`), webhook-confirmed order state, idempotency keys, atomic inventory decrements (`08-database/03-money-and-dates.md`), live-key launch transaction check, and Finance/Legal tax & invoice sign-offs.
