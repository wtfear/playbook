---
title: "Criteria: Core Monitoring, Backup and Operations (CORE-OPS)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/observability-and-operational-readiness.md"
  - "../../04-engineering-standards/backup-recovery-and-incident-engineering.md"
  - "../../03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md"
---

# Criteria: Core Monitoring, Backup and Operations (`CORE-OPS`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-OPS.01`–`CORE-OPS.12` (Mandatory items apply on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-OPS.01 - Uptime monitoring with alerts that reach a real person
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents silent outages where a site is down for hours before a client reports it.
- **Satisfied when:** External uptime monitor probes primary health/landing URLs and routes failure alerts to an active team channel/responder (verified by a test alert).
- **Evidence:** Uptime monitor config + test-alert delivery screenshot.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.02 - Error tracking or log access to diagnose issues
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Gives responders stack traces and structured request logs during incidents.
- **Satisfied when:** Application exceptions and structured server logs flow to an accessible error tracker / log store with working search/filtering.
- **Evidence:** Error-tracker/log-viewer screenshot showing staging/prod test event.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.03 - Backups automated, stored separately from the live system, and restore proven by a test
- **Tag:** M *(Tier 2–3; `C:DB` / `O` on stateless Tier 1)* — Proves backups are actually recoverable rather than corrupt or empty (`MOD-DB.11`, `CORE-TQLT.04`).
- **Satisfied when:** Automated scheduled backups replicate off-instance/off-account and a documented restore test into a non-prod target passes (`N/A` only for stateless static sites with zero persistent DB/CMS).
- **Evidence:** Backup schedule config + dated non-prod restore-test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2) & `MOD-DB.11`. Confidence: `HIGH`.

### CORE-OPS.04 - Written steps to rebuild the system from scratch
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Enables full recovery if a server, region, or PaaS account is lost.
- **Satisfied when:** `RUNBOOK.md` (or IaC + `README`) documents provisioning infra, restoring DB/storage backups, setting env vars, and deploying from clean Git checkout.
- **Evidence:** Rebuild section in `RUNBOOK.md` reviewed by a peer engineer.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2, "RUNBOOK"). Confidence: `HIGH`.

### CORE-OPS.05 - Domain, SSL, hosting, and plugin renewal dates tracked with reminders
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents surprise expirations of domains, TLS certs, or paid SaaS/CMS licenses.
- **Satisfied when:** Renewal dates, account owners, and automated reminder triggers are recorded in the handover/operations register.
- **Evidence:** Renewal tracking table with reminder owner.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.06 - Alert recipients and escalation contacts written down
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures any responder on the 20-member team knows who owns primary triage and client escalation.
- **Satisfied when:** `RUNBOOK.md` lists primary technical responder, backup/Technical Lead, Project Delivery contact, and client emergency contact.
- **Evidence:** Escalation contact table in `RUNBOOK.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.07 - Security-update process defined for the platform and dependencies
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Keeps frameworks, CMS plugins, and OS/container runtimes patched after launch.
- **Satisfied when:** Handover/maintenance plan documents how CVE alerts are triaged and who applies routine vs. urgent security patches (client vs. contracted retainer).
- **Evidence:** Security-patching cadence/ownership note in `RUNBOOK.md` or retainer scope.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.08 - Log retention and access limits defined; logs hold no secrets
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Bounds PII/log storage risk and blocks credential exposure in log archives.
- **Satisfied when:** Log retention window is configured per Legal/project rules, access is restricted to authorized team members, and log redaction strips secrets/tokens/passwords.
- **Evidence:** Log retention config + redaction verification on sample log output.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.09 - Performance and cloud-cost monitoring with alerts
- **Tag:** O — Surfaces latency regressions and runaway cloud/API spend before monthly invoices arrive.
- **Satisfied when:** Cloud billing budget alerts and latency/CPU dashboards notify the team on threshold breaches.
- **Evidence:** Billing alert rule screenshot + performance dashboard link.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.

### CORE-OPS.10 - Status page for clients
- **Tag:** O — Reduces duplicate support pings during known vendor or infra incidents.
- **Satisfied when:** Public or client-accessible status page reflects live service/component health and incident updates.
- **Evidence:** Status page URL/config.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-OPS.11 - Automated checks of key journeys in production
- **Tag:** O — Catches broken login, form submission, or checkout flows in live production beyond simple HTTP `200` pings.
- **Satisfied when:** Synthetic browser/API monitor runs scheduled read/smoke checks on key production journeys and alerts on failure (`CORE-TPRD.02`).
- **Evidence:** Synthetic monitor config + passing run history.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-11-testing-in-production-and-operation.md` (`CORE-TPRD.02`). Confidence: `HIGH`.

### CORE-OPS.12 - Disaster-recovery rehearsal (billable SOW add-on when contracted)
- **Tag:** O *(only when explicitly contracted as a billable SOW add-on)* — Validates full-region or full-stack recovery under simulated outage without creating an unfunded agency mandate.
- **Satisfied when:** If contracted in SOW, a scheduled DR rehearsal executes full-system failover/rebuild to an isolated target and records actual RTO/RPO against client targets.
- **Evidence:** Dated DR rehearsal report (or N/A when not contracted).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 2–5) & `backup-recovery-and-incident-engineering.md`. Confidence: `HIGH`.
