---
title: "Engineering & Delivery Glossary"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./tags-and-status-legend.md"
---

# Engineering & Delivery Glossary

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **ADR (Architecture Decision Record):** Short versioned note recording a technical choice, alternatives considered, and trade-offs.
- **CWV (Core Web Vitals):** Google's user-experience metrics (`LCP`, `INP`, `CLS`) used as external reference benchmarks.
- **DLQ (Dead-Letter Queue):** Queue holding failed background jobs after exhausting bounded retries for inspection/replay.
- **DSAR (Data Subject Access / Deletion Request):** User request to export or erase personal data under privacy laws (GDPR, DPDP, etc.).
- **Idempotency Key:** Client/job-supplied unique key preventing duplicate side effects when a mutation or webhook retries.
- **IDOR / BOLA:** Broken Object Level Authorization where changing an ID in a request accesses another user's or tenant's data.
- **PCI SAQ-A:** Reduced PCI compliance scope achieved by using hosted/tokenized checkout so raw card data never hits our servers.
- **RFC 9110 / RFC 9457:** HTTP semantics (returning `400`/`403` on invalid webhook signatures, never `401`) and Problem Details error format.
- **WCAG 2.2 Level AA:** W3C accessibility standard used as our baseline engineering verification target (Legal/client confirm jurisdictional scope).
