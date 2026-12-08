---
title: "How to Use This Handbook"
document_type: guide
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./project-profile-and-flags.md"
  - "../16-project-variants/README.md"
  - "../17-templates/project-checklist-copy.md"
  - "../19-go-live-gate/README.md"
---

# How to Use This Handbook

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

## 1. Pick Your Risk Tier and Flags at Kickoff
1. Open [`project-profile-and-flags.md`](./project-profile-and-flags.md) and select **Risk Tier 1, 2, or 3**.
2. Tick only the **Flags** that apply to your build (`CMS`, `SEO`, `PAY`, `SHOP`, `ACCOUNTS`, `DB`, `AI`, etc.).
3. Check [`../16-project-variants/README.md`](../16-project-variants/README.md) for the matching project overlay (e.g., marketing site, e-commerce, SaaS, CMS, or migration).

## 2. Copy the Project Checklist (Never Tick the Master Repo)
- Copy [`../17-templates/project-checklist-copy.md`](../17-templates/project-checklist-copy.md) into the client project's docs or issue tracker.
- Follow phases `02` through `15` as you build. Every topic file uses the same 8-part layout so engineers, QA, and Project Delivery can scan **Must**, **Should**, **Evidence**, and **Boundaries & Handoffs** quickly.

## 3. Clear the Go-Live Gate
- Before production cutover, verify every active `M` and `C:FLAG` item in [`../19-go-live-gate/all-mandatory-items.md`](../19-go-live-gate/all-mandatory-items.md) is `Done` (with an attached Evidence link), `N/A` with a one-line reason, or a written client-accepted exception.
