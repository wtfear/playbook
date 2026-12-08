---
title: "Template: Project Test Plan"
document_type: template
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
---

# Project Test Plan

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Risk Tier:** `Tier 1 / Tier 2 / Tier 3` | **Active Flags:** `________`
- **Minimum Test Set:** Static checks (`lint`/`type`/`secret`), Unit, Boundary Integration, E2E critical journeys, Accessibility (WCAG 2.2 AA reference), Security (`OWASP`).
- **Browser & Device Matrix:** `________`
- **Test Data Policy:** Synthetic/anonymized data only; zero production PII.
- **Staging QA & Peer Review Owners:** `________`
- **Exit Criteria:** `0` Sev-1/Sev-2 open defects; known low-severity items accepted in writing by client.
