---
title: "Variant: Web App or SaaS"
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

# Variant: Web App or SaaS

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Default Tier:** Tier 2 — Standard (`S1`–`S2`) or Tier 3 — Enterprise (`S3` / `REGULATED`).
- **Typical Flags:** `DB`, `ACCOUNTS`, `MULTITENANT`, `PUBLICAPI`, `INTEGRATIONS`, `EMAIL`, `PII`, optional `PAY`, `UPLOADS`, `AI`.
- **Critical Focus:** Server-side RBAC/IDOR & tenant isolation (`08-database/09-multi-tenant-data.md`), backward-compatible DB migrations (`08-database/04-migrations-and-rollbacks.md`), background queues/webhooks (`07-implementation/13-webhooks-and-queues.md`), isolated staging (`06-setup/02-environments-and-parity.md`), and cross-tenant CI tests (`10-testing`).
