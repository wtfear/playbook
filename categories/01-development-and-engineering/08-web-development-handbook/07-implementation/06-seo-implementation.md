---
title: "SEO Implementation"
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

# SEO Implementation

## 1. Purpose & Scope
Translate technical SEO standards into verified code and routing rules.

## 2. Roles & Handoffs
Frontend/Full-stack Developer implements tags and sitemaps; QA/SEO verifies output.

## 3. When It Applies
All public websites and e-commerce stores.

## 4. Core Standards & Rules
- Render dynamic `<title>`, meta description, canonical `<link>`, and Open Graph tags server-side.
- Implement `301`/`308` redirects for legacy URLs on migrations.
- Ensure staging uses `noindex` and production does not.

## 5. Practical Steps
1. Wire metadata helpers per page template.
2. Generate `sitemap.xml` and `robots.txt` dynamically or at build time.

## 6. Verification Criteria
- [ ] HTML source of key pages contains expected `<title>`, canonical, and OG tags.
- [ ] Redirect map tested with zero redirect chains/loops.

## 7. Evidence & Artifacts
- Curl/view-source verification and redirect test output.

## 8. Common Pitfalls & Open Questions
- Duplicate content across `/page` and `/page/` without canonicalization.

## Verification Checkbook (`WEB-SEO` — 18 items)

- [ ] **M** `WEB-SEO.01` Staging blocked from search; production confirmed not blocked at release. *Verify:* headers and robots check on both.
- [ ] **C:SEO** `WEB-SEO.02` Unique title and meta description per page. *Verify:* crawl export.
- [ ] **C:SEO** `WEB-SEO.03` Main content visible to crawlers without client scripts. *Verify:* inspect rendered and raw HTML.
- [ ] **C:SEO** `WEB-SEO.04` One main heading and logical heading order. *Verify:* crawl export.
- [ ] **C:SEO** `WEB-SEO.05` Canonical URLs and one preferred host, HTTPS only. *Verify:* request each variant.
- [ ] **C:SEO** `WEB-SEO.06` Consistent trailing-slash and case rules; no redirect chains. *Verify:* crawl for chains.
- [ ] **C:SEO** `WEB-SEO.07` XML sitemap generated, linked in robots.txt, submitted. *Verify:* search console report.
- [ ] **C:SEO** `WEB-SEO.08` robots.txt reviewed; needed resources not blocked. *Verify:* fetch and test.
- [ ] **C:SEO** `WEB-SEO.09` Missing pages return 404 or 410, not "soft 404". *Verify:* status codes.
- [ ] **C:SEO** `WEB-SEO.10` Social share tags and image per page. *Verify:* share preview tool.
- [ ] **C:SEO** `WEB-SEO.11` Structured data where it fits, validated. *Verify:* rich-result test.
- [ ] **C:SEO** `WEB-SEO.12` Internal links and breadcrumbs reach pages in a few clicks. *Verify:* crawl depth.
- [ ] **C:SEO** `WEB-SEO.13` Duplicate content from parameters, filters, and pagination handled. *Verify:* crawl.
- [ ] **C:SEO** `WEB-SEO.14` Search console accounts connected and owned by the client. *Verify:* access screenshot.
- [ ] **C:MIGRATION** `WEB-SEO.15` Redirect map from every old URL, tested before and after launch. *Verify:* automated URL test.
- [ ] **C:MIGRATION** `WEB-SEO.16` Rankings and traffic compared with the old site after launch. *Verify:* report.
- [ ] **C:MULTILANG** `WEB-SEO.17` Language URLs and hreflang set. *Verify:* validator.
- [ ] **O** `WEB-SEO.18` Decision recorded on whether AI crawlers may use the content (Marketing and client decide). *Verify:* robots rules match the decision.
