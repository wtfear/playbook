---
title: "Criteria: Core Maintenance, Warranty and Technical Closure (CORE-MNT)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../overlays/client-exit.md"
  - "../../03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md"
  - "../../03-delivery-lifecycle/12-retirement-and-client-exit.md"
  - "../../05-engagement-patterns/ongoing-maintenance.md"
---

# Criteria: Core Maintenance, Warranty and Technical Closure (`CORE-MNT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-MNT.01`–`CORE-MNT.10` (Mandatory items apply on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-MNT.01 - Bug-fix intake and severity levels agreed for the warranty or support period (terms owned by Project Delivery and Sales)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents scope creep and ambiguous escalation during warranty or retainer periods (`ENG-Q04`, `ENG-Q08`).
- **Satisfied when:** Project Delivery/Sales-owned warranty or retainer terms specify intake channel, severity definitions, and defect-vs.-change-request boundary without inventing uncontracted SLAs.
- **Evidence:** Signed SOW/retainer support terms linked in handover/maintenance doc.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q04`, `ENG-Q08`) & `05-engagement-patterns/ongoing-maintenance.md` (Sec 2). Confidence: `HIGH`.

### CORE-MNT.02 - Security and dependency updates scheduled on a defined cadence
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents unpatched CVEs and runtime EOL drift on maintained systems.
- **Satisfied when:** Maintenance schedule assigns a recurring cadence (and named retainer owner) for dependency/CVE patching and runtime upgrades.
- **Evidence:** Scheduled maintenance calendar/ticket + Dependabot/Renovate setup.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 2). Confidence: `HIGH`.

### CORE-MNT.03 - Backups and restores verified on an agreed schedule
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures backups remain recoverable as schemas and data grow over time.
- **Satisfied when:** Recurring maintenance schedule records periodic backup-status checks and scheduled non-prod restore drills per contracted scope (`CORE-OPS.03`).
- **Evidence:** Dated periodic restore verification log.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 2). Confidence: `HIGH`.

### CORE-MNT.04 - Renewals tracked (domain, SSL, hosting, plugins, API plans)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents unexpected service interruptions from lapsed licenses or expired domains.
- **Satisfied when:** Active maintenance register tracks upcoming domain, cert, hosting, plugin, and API plan renewals with assigned client/Delivery owner.
- **Evidence:** Updated renewal tracker entry.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 2). Confidence: `HIGH`.

### CORE-MNT.05 - Monitoring reviewed on a defined cadence
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Catches slow-burn disk growth, rising error rates, or cost creep before outages hit.
- **Satisfied when:** Maintenance cadence includes periodic review of error logs, uptime metrics, and cloud spend alerts.
- **Evidence:** Periodic monitoring-review note or health-check ticket.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/ongoing-maintenance.md` (Sec 2). Confidence: `HIGH`.

### CORE-MNT.06 - When the engagement ends: agency access to client systems revoked, shared credentials rotated, final backup delivered
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Enforces clean offboarding (`OVR-EXT.08`–`09`): revokes ONLY agency access without unilateral deletion of client KMS keys or cloud assets.
- **Satisfied when:** At engagement end, ONLY agency IAM/repo/VPN/token access is revoked, shared credentials are rotated, a final checksummed backup is delivered, and zero unilateral deletion of client-owned KMS keys or cloud assets occurs (use `overlays/client-exit.md`).
- **Evidence:** Scoped IAM/repo revocation log + checksummed final backup receipt (`OVR-EXT`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4.2–4.3). Confidence: `HIGH`.

### CORE-MNT.07 - Client data returned or deleted as the agreement says, with deletion confirmed in writing (Legal decides the terms)
- **Tag:** C:PII — Ensures statutory and contractual data disposal compliance at engagement exit.
- **Satisfied when:** Agency-hosted temporary staging/backup copies are exported/sanitized per Legal-approved terms (`12-retirement-and-client-exit.md` Sec 4), and any client-account purge is executed/authorized in writing by the client's infra owner with written confirmation archived.
- **Evidence:** Legal-approved data-disposition confirmation + provider deletion log.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4) & Legal boundary. Confidence: `HIGH`.

### CORE-MNT.08 - Periodic health report to the client (uptime, updates applied, issues)
- **Tag:** O — Demonstrates ongoing retainer value and operational transparency to the client.
- **Satisfied when:** Retainer summary report shares uptime stats, applied security/dependency patches, and resolved/open issues with the client.
- **Evidence:** Sent monthly/quarterly health report link.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/ongoing-maintenance.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-MNT.09 - Technical debt reviewed at set intervals
- **Tag:** O — Keeps maintained codebases from degrading into unpatchable legacy systems.
- **Satisfied when:** Periodic tech-debt review updates prioritized backlog items for dependency upgrades, refactors, or test coverage improvements.
- **Evidence:** Updated tech-debt backlog/review notes.
- **Basis:** `categories/01-development-and-engineering/06-engineering-improvement/README.md`. Confidence: `HIGH`.

### CORE-MNT.10 - Post-project review: what to reuse and what to improve
- **Tag:** O — Feeds delivery lessons and reusable modules back into the 20-member agency's playbook and starter kits.
- **Satisfied when:** Blameless post-project retrospective records estimation accuracy, incident lessons, and reusable components/templates.
- **Evidence:** Retrospective summary note in `06-engineering-improvement` / project archive.
- **Basis:** `categories/01-development-and-engineering/06-engineering-improvement/README.md`. Confidence: `HIGH`.
