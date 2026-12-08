---
title: "Technical SEO"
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

# Technical SEO

## 1. Purpose & Scope
Ensure search engines can discover, crawl, index, and understand client sites accurately.

## 2. Roles & Handoffs
Developer implements metadata, sitemaps, and redirects; Marketing/SEO Specialist or Delivery Lead verifies copy and indexing rules.

## 3. When It Applies
Public marketing sites, CMS platforms, e-commerce stores, and redesigns.

## 4. Core Standards & Rules
- Every indexable page has unique `<title>`, meta description, and canonical URL.
- Staging/preview environments must block indexing (`noindex` / `robots.txt` / auth gate).
- Production `robots.txt` and XML `sitemap.xml` are accurate and accessible.

## 5. Practical Steps
1. Define URL structure, canonical rules, and redirect map early.
2. Verify Open Graph, structured data (JSON-LD where applicable), and heading hierarchy.
3. Check `noindex` removal and redirect behavior at go-live.

## 6. Verification Criteria
- [ ] Staging blocks search indexing; production allows indexing of intended pages.
- [ ] XML sitemap returns HTTP 200 and lists canonical URLs.

## 7. Evidence & Artifacts
- Curl/header check of `robots.txt`, `sitemap.xml`, and `X-Robots-Tag`.
- Crawl report (e.g., Screaming Frog or equivalent) on staging/prod.

## 8. Common Pitfalls & Open Questions
- Accidentally deploying `noindex` from staging to production.
- Launching a redesign without 301 redirects for legacy URLs.
