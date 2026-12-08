---
title: "Variant: Brochure or Marketing Site"
document_type: guide
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../00-start-here/project-profile-and-flags.md"
  - "../19-go-live-gate/all-mandatory-items.md"
---

# Variant: Brochure or Marketing Site

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Default Tier:** Tier 1 — Lightweight.
- **Typical Flags:** `SEO`, `PII` (if contact/newsletter forms or analytics exist), optional `CMS`.
- **Active Baseline:** Security (`09-security`), Validation on forms (`07-implementation/02-forms-and-validation.md`), Accessibility (`01-standards/03-accessibility-wcag.md`), Technical SEO (`07-implementation/06-seo-implementation.md`), Analytics & Consent (`07-implementation/07-analytics-and-consent.md`), Performance (`07-implementation/15-performance-optimization.md`), Release (`12-release`).
- **Skipped Without Paperwork:** Heavy estimation/architecture ADRs, DB pooling/migrations (if static), multi-tenancy, and full load-testing pyramids.
