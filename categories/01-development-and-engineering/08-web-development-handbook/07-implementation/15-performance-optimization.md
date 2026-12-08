---
title: "Performance Optimization"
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

# Performance Optimization

## 1. Purpose & Scope
Eliminate avoidable latency across frontend bundles, media, caching headers, and backend queries.

## 2. Roles & Handoffs
Frontend & Backend Developers profile and tune; QA verifies staging benchmarks.

## 3. When It Applies
All projects before launch, especially content/e-commerce/SaaS.

## 4. Core Standards & Rules
- Set appropriate `Cache-Control` headers for static assets, HTML, and API responses.
- Lazy-load below-the-fold media and heavy non-critical scripts.
- Eliminate N+1 database queries on list and detail endpoints.

## 5. Practical Steps
1. Profile bundle size, network waterfall, and slow queries in staging.
2. Apply targeted optimizations and re-measure.

## 6. Verification Criteria
- [ ] Static assets served with compression and long-lived immutable caching where hashed.
- [ ] No N+1 query regressions on primary endpoints.

## 7. Evidence & Artifacts
- Lighthouse / profiling report before and after optimization.

## 8. Common Pitfalls & Open Questions
- Caching personalized or authenticated HTML responses on a shared CDN.

## Verification Checkbook (`WEB-PRF` — 12 items)

- [ ] **M** `WEB-PRF.01` Key pages measured on a mid-range phone over a normal network. *Verify:* page speed report.
- [ ] **M** `WEB-PRF.02` Core Web Vitals measured; reference "good" values at the 75th percentile are LCP up to 2500 ms, INP up to 200 ms, CLS up to 0.1 (web.dev; reference, not policy; verify before adoption). *Verify:* field data once available, lab data before.
- [ ] **M** `WEB-PRF.03` Images and media compressed, sized, modern formats. *Verify:* speed report.
- [ ] **M** `WEB-PRF.04` Text compression and caching headers on. *Verify:* header check.
- [ ] **M** `WEB-PRF.05` Render-blocking and third-party scripts reduced. *Verify:* speed report.
- [ ] **M** `WEB-PRF.06` Slow queries and calls fixed. *Verify:* query log.
- [ ] **M** `WEB-PRF.07` Load test at the agreed expected load and peak, with results recorded and the first bottleneck named. *Verify:* test report.
- [ ] **M** `WEB-PRF.08` Capacity headroom and scaling limits documented (servers, database connections, queues, third-party quotas). *Verify:* capacity note.
- [ ] **C:HIGHTRAFFIC** `WEB-PRF.09` Stress or spike test beyond expected peak; behaviour when overloaded is controlled. *Verify:* test report.
- [ ] **C:SHOP** `WEB-PRF.10` Catalogue and search pages tested with realistic data volume. *Verify:* test report.
- [ ] **O** `WEB-PRF.11` Performance budget enforced in the pipeline. *Verify:* pipeline gate.
- [ ] **O** `WEB-PRF.12` Real-user performance monitoring. *Verify:* dashboard.
