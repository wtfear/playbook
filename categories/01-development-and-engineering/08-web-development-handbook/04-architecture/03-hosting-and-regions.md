---
title: "Hosting and Regions"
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

# Hosting and Regions

## 1. Purpose & Scope
Select reliable hosting that matches client budget, region/compliance rules, and post-launch ownership.

## 2. Roles & Handoffs
Tech Lead & DevOps/Infra Lead select hosting; Client approves billing/account ownership.

## 3. When It Applies
All hosted projects.

## 4. Core Standards & Rules
- Prefer managed hosting platforms appropriate for a 20-person agency over self-managed bare servers unless required.
- Align compute and database regions to reduce latency and satisfy data-residency requirements.

## 5. Practical Steps
1. Confirm client account ownership and billing model.
2. Select hosting provider, region, CDN, and backup strategy.

## 6. Verification Criteria
- [ ] Hosting provider, region, and account ownership documented.

## 7. Evidence & Artifacts
- Hosting & infrastructure Decision Record.

## 8. Common Pitfalls & Open Questions
- Hosting app in US-East while the database is in EU-West, causing high latency.
