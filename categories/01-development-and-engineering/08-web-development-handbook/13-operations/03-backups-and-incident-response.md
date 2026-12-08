---
title: "Backups and Incident Response"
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

# Backups and Incident Response

## 1. Purpose & Scope
Keep a 20-person team calm and coordinated when production breaks.

## 2. Roles & Handoffs
Incident Lead coordinates fix; Delivery Lead communicates with client.

## 3. When It Applies
All live projects under agency care.

## 4. Core Standards & Rules
- Do not invent SLAs; follow client-contracted response expectations or `[Pending Founder Decision]` defaults.
- Stabilize service first, communicate honestly with client, then run blameless root-cause review.

## 5. Practical Steps
1. Assess severity, roll back or mitigate, and update client.
2. Write brief incident summary and preventive action items.

## 6. Verification Criteria
- [ ] Incident contact path and backup restore procedure documented.

## 7. Evidence & Artifacts
- Incident runbook / post-incident note.

## 8. Common Pitfalls & Open Questions
- Three engineers making uncoordinated live fixes simultaneously.

## Verification Checkbook (`WEB-OPS` — 11 items)

- [ ] **M** `WEB-OPS.01` Severity levels and first-response steps written down. *Verify:* document.
- [ ] **M** `WEB-OPS.02` Who is alerted, when, and what is covered after launch stated (People, Sales, and Project Delivery decide). *Verify:* agreed note.
- [ ] **M** `WEB-OPS.03` Runbooks for outage, bad release, leaked secret, database restore, certificate expiry, and attack. *Verify:* documents.
- [ ] **M** `WEB-OPS.04` Client communication route during incidents. *Verify:* template and contact list.
- [ ] **M** `WEB-OPS.05` Serious incidents reviewed afterwards with fixes tracked. *Verify:* review records.
- [ ] **M** `WEB-OPS.06` Vulnerability handling: reports received, triaged, fixed within the per-project rule. *Verify:* process note.
- [ ] **M** `WEB-OPS.07` Budget alerts and quotas on cloud and third-party usage. *Verify:* alert settings.
- [ ] **M** `WEB-OPS.08` Renewals tracked: domain, certificate, hosting, plugins, plans. *Verify:* calendar.
- [ ] **M** `WEB-OPS.09` Operations checks that rely on one person identified, with a plan to remove the dependency. *Verify:* list.
- [ ] **O** `WEB-OPS.10` Status page and incident history. *Verify:* page.
- [ ] **O** `WEB-OPS.11` Scheduled operations review. *Verify:* review notes.
