---
title: "Criteria: Part 11 — Testing in Production and Operation (CORE-TPRD)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../03-delivery-lifecycle/09-release-readiness-and-deployment.md"
  - "../../../04-engineering-standards/backup-recovery-and-incident-engineering.md"
  - "../../../04-engineering-standards/observability-and-operational-readiness.md"
---

# Criteria: Part 11 — Testing in Production and Operation (`CORE-TPRD`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TPRD.01`–`CORE-TPRD.04`. Not approved agency policy until marked `status: approved`.

---

### CORE-TPRD.01 - Post-deploy smoke checks and live verification run immediately after production cutover
- **Tag:** M — Catches live DNS, TLS, routing, or production-secret failures within minutes of release.
- **Why required:** Staging cannot catch live DNS/CDN cutover errors or production-only API key typos; immediate post-deploy smoke checks limit user impact (`09-release-readiness-and-deployment.md` Sec 2).
- **Satisfied when:** Immediately after production deploy, a named engineer (or automated post-deploy job) verifies HTTP `200` on critical routes, auth/form/checkout smoke flows, and zero spike in error logs, recording pass status in the release note.
- **Evidence:** Monitoring/alert configuration or staging telemetry/log screenshot.
- **Reference values:** Google SRE Release Engineering (`https://sre.google/`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Named release watcher and post-launch watch window (Development with Project Delivery).
- **N/A when:** Never N/A for production launches.
- **See also:** Connects to `CORE-TCHG.01` and `03-delivery-lifecycle/09-release-readiness-and-deployment.md`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `REPO`.

### CORE-TPRD.02 - Rollback procedure rehearsed and feasible within the agreed release window
- **Tag:** M — Ensures the team can recover cleanly from a bad release without improvising under outage pressure.
- **Why required:** An untested rollback plan often fails due to destructive schema changes or missing previous build artifacts (`09-release-readiness-and-deployment.md` Sec 2).
- **Satisfied when:** The release runbook specifies exact rollback steps (previous artifact/tag redeploy + backward-compatible DB handling per `CORE-TCHG.05`) and has been rehearsed on staging prior to launch.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2); `ci-cd-and-release-engineering.md` (Sec 3).
- **Decide per project:** Target rollback time window and release-window schedule (Development with Project Delivery).
- **N/A when:** Never N/A for production services.
- **See also:** Connects to `CORE-TCHG.05`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2); `ci-cd-and-release-engineering.md`. Confidence: `REPO`.

### CORE-TPRD.03 - Monitoring alerts verified to fire to a real responder via controlled synthetic test
- **Tag:** M — Proves production alerting actually works end to end before real users hit an outage.
- **Why required:** Alert integrations frequently break silently due to expired tokens, wrong channel IDs, or muted notifications (`observability-and-operational-readiness.md` Sec 2).
- **Satisfied when:** Triggering a controlled synthetic error/downtime test confirms the alert arrives in the active responder channel (Slack/PagerDuty/email) and is acknowledged by a team member.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `04-engineering-standards/observability-and-operational-readiness.md` (Sec 2).
- **Decide per project:** Responder rotation/channel and escalation path (Project Delivery and Sales, `ENG-Q08`).
- **N/A when:** Purely local offline tools with zero hosted runtime or monitoring.
- **See also:** Connects to `CORE-TQLT.10`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `REPO`.

### CORE-TPRD.04 - Canary/shadow releases, feature flags, synthetic monitors, and scheduled dependency failure drills configured
- **Tag:** O — Reduces blast radius of risky releases and surfaces silent production degradation early (`Google SRE`).
- **Why worth doing:** Progressive delivery (canaries/feature flags) and synthetic journey monitors catch live-traffic issues that pre-production tests cannot simulate (`https://sre.google/`).
- **Do it when:** High-traffic SaaS, critical APIs, or ongoing retainer systems with availability commitments.
- **Satisfied when:** Risky features deploy behind feature flags or canary percentages with automated error-rate monitoring, synthetic uptime checks run on key journeys, and failure/restore drills execute per contract.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **See also:** `CORE-TQLT.04` (restore test) and `03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 5, billable DR drills).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2); Google SRE (`https://sre.google/`). Confidence: `REPO`.
