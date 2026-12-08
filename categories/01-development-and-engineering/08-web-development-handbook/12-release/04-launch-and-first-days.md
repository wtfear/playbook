---
title: "Launch and First Days"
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

# Launch and First Days

## 1. Purpose & Scope
Verify live production health and catch real-traffic issues early.

## 2. Roles & Handoffs
Tech Lead & QA run post-launch smoke; Delivery Lead updates client.

## 3. When It Applies
All launches.

## 4. Core Standards & Rules
- Verify `robots.txt`, `sitemap.xml`, and removal of `noindex` immediately after launch.
- Monitor error tracking, logs, analytics, forms, and checkout closely during initial launch window.

## 5. Practical Steps
1. Run production smoke tests on live domain.
2. Confirm error tracker and uptime monitor show green.

## 6. Verification Criteria
- [ ] Production smoke tests pass and search indexing is enabled.

## 7. Evidence & Artifacts
- Post-launch smoke checklist and uptime/error screenshot.

## 8. Common Pitfalls & Open Questions
- Leaving `Disallow: /` in production `robots.txt` for weeks after launch.

## Verification Checkbook (`WEB-LCH` — 10 items)

- [ ] **M** `WEB-LCH.01` Pre-launch gate: every M item and active C item in both parts Done or N/A. *Verify:* completion summary.
- [ ] **M** `WEB-LCH.02` Launch window chosen with the client informed. *Verify:* message.
- [ ] **M** `WEB-LCH.03` A named person watches errors, speed, form delivery, and uptime for the first days. *Verify:* rota.
- [ ] **M** `WEB-LCH.04` 404 logs and error reports reviewed after launch. *Verify:* review notes.
- [ ] **M** `WEB-LCH.05` Analytics goals and conversion events confirmed recording real data. *Verify:* dashboard.
- [ ] **M** `WEB-LCH.06` Real transactions or submissions confirmed end to end in production. *Verify:* records.
- [ ] **M** `WEB-LCH.07` Launch defects triaged within the agreed warranty terms (Project Delivery owns the terms). *Verify:* issue list.
- [ ] **C:SEO** `WEB-LCH.08` Crawl and indexing reports checked; no important pages excluded. *Verify:* search console.
- [ ] **C:MIGRATION** `WEB-LCH.09` Rankings and traffic compared with the old site. *Verify:* report.
- [ ] **O** `WEB-LCH.10` Post-launch review with the client. *Verify:* notes.
