---
title: "Existing Site Audit"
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

# Existing Site Audit

## 1. Purpose & Scope
Capture URLs, SEO equity, integrations, and hidden debt before touching an existing site.

## 2. Roles & Handoffs
Tech Lead audits codebase/infra; SEO/Delivery audits URLs, analytics, and forms.

## 3. When It Applies
Redesigns, platform migrations, and existing-project takeovers.

## 4. Core Standards & Rules
- Export full URL inventory, top organic landing pages, and existing redirects before redesign.
- Audit active integrations, webhooks, cron jobs, and DNS records.

## 5. Practical Steps
1. Crawl existing site and export analytics/Search Console top pages.
2. Inventory hosting, DNS records, SSL, CMS plugins, and third-party scripts.
3. Produce redirect map and risk list.

## 6. Verification Criteria
- [ ] Legacy URL inventory and DNS/integration audit completed.

## 7. Evidence & Artifacts
- Crawl export, DNS snapshot, and redirect map.

## 8. Common Pitfalls & Open Questions
- Losing years of SEO traffic because legacy URLs were not redirected.
