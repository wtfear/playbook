---
title: "Variant: Redesign or Migration"
document_type: guide
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../02-requirements/10-existing-site-audit.md"
  - "../12-release/02-dns-ssl-and-cutover.md"
---

# Variant: Redesign or Migration

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Overlay Flag:** `MIGRATION` (combine with any primary variant above).
- **Critical Focus:** Pre-build URL/traffic/form/integration audit (`02-requirements/10-existing-site-audit.md`), 1-to-1 `301` redirect map tested before and after launch (`07-implementation/06-seo-implementation.md`), lowered DNS TTL prior to cutover (`12-release/02-dns-ssl-and-cutover.md`), and keeping the previous host live until cutover smoke checks pass.
