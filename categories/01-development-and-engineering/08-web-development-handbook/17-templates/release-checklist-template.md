---
title: "Template: Release Checklist"
document_type: template
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
---

# Release Checklist

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Release Tag:** `vX.Y.Z` | **Previous Good Digest/Tag (Rollback):** `________`
- [ ] Staging release & migration dry-run passed
- [ ] Pre-release DB/storage backup verified (`C:DB`)
- [ ] Live keys & webhooks verified; debug/test modes off; `robots.txt` verified
- [ ] Uptime alerts & error tracking active prior to announcement
- [ ] Post-deploy production smoke tests passed; named launch watcher assigned
