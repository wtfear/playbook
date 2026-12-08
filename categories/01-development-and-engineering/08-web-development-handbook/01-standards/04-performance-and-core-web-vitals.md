---
title: "Performance and Core Web Vitals"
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

# Performance and Core Web Vitals

## 1. Purpose & Scope
Deliver fast user experiences and protect search rankings by keeping Core Web Vitals healthy.

## 2. Roles & Handoffs
Frontend Developer optimizes assets and bundles; Backend Developer optimizes API/DB latency; QA verifies budgets.

## 3. When It Applies
All web properties, especially marketing sites, e-commerce, and content platforms.

## 4. Core Standards & Rules
- Optimize LCP, INP, and CLS using real-user or lab measurements (e.g., Lighthouse, WebPageTest).
- Compress and appropriately size images (modern formats like WebP/AVIF, explicit dimensions).
- Avoid blocking third-party scripts in the critical rendering path.
- **Must:** [Pending Founder Decision] Define agency-wide target thresholds for LCP/INP/CLS per project tier.

## 5. Practical Steps
1. Set performance expectations during planning.
2. Implement lazy loading, code splitting, font subsetting, and caching headers.
3. Measure staging/production-like builds before launch.

## 6. Verification Criteria
- [ ] Lab performance audit completed on key templates with no unaddressed major bottlenecks.
- [ ] Images have explicit width/height or aspect-ratio to prevent layout shift.

## 7. Evidence & Artifacts
- Lighthouse / PageSpeed Insights report on staging.
- Bundle analyzer or network waterfall screenshot.

## 8. Common Pitfalls & Open Questions
- Loading unoptimized 5MB hero images or 10 marketing trackers synchronously.
- Testing performance only on fast developer laptops and fiber connections.
