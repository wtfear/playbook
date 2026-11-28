---
title: "Criteria: Part 6 — Domain Modules (CORE-TDOM)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../02-service-specialties/README.md"
  - "../../../02-service-specialties/ai-applications-and-agents.md"
  - "../../../02-service-specialties/automation-and-business-systems.md"
  - "../../../02-service-specialties/data-engineering-and-analytics.md"
  - "../../../02-service-specialties/cloud-and-platform-engineering.md"
  - "../../../02-service-specialties/desktop-applications.md"
---

# Criteria: Part 6 — Domain Modules (`CORE-TDOM`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TDOM.01`–`CORE-TDOM.07`. Not approved agency policy until marked `status: approved`.

---

### CORE-TDOM.01 - Payment and messaging sandboxes tested end to end, with sandbox-vs.-production differences and duplicate-event prevention verified
- **Tag:** C:PAY — Prevents double charges, missed webhook confirmations, and accidental live customer messages.
- **Why required:** Payment and messaging sandboxes often differ from production in webhook timing, rate limits, and template rules; untested duplicate-webhook handling causes double fulfillment (`e-commerce-and-transactional-web.md` Sec 2).
- **Satisfied when:** Test-mode scenarios (success, decline, timeout, duplicate webhook replay, template/opt-out check) pass in provider sandboxes, sandbox-vs.-prod differences are noted (`CORE-TDAT.04`), and live cutover is verified with a low-value/approved test.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2 & 5).
- **Decide per project:** Supported payment methods, refund rules, and messaging opt-out/template approvals (Finance, Legal, and Client).
- **N/A when:** `PAY` and `MESSAGING`/`INTEGRATIONS` payment/messaging flags are off.
- **See also:** Connects to `CORE-TDES.03` (idempotency).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/e-commerce-and-transactional-web.md` (Sec 2 & 5); `messaging-bots-and-conversational-agents.md`. Confidence: `REPO`.

### CORE-TDOM.02 - Cross-tenant negative tests verify isolation across API, database, files, search, caches, and background jobs
- **Tag:** C:MULTITENANT — Prevents catastrophic cross-customer data leaks in shared multi-tenant systems.
- **Why required:** Missing a single `tenant_id` filter on a search index, cache key, file path, or background worker lets Tenant A read or mutate Tenant B's data (`data-databases-and-test-data.md` Sec 2).
- **Satisfied when:** Automated negative tests seed two tenants (`Tenant A`, `Tenant B`) and assert `403`/`404`/empty results when Tenant A queries, exports, searches, or runs jobs targeting Tenant B's IDs.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Tenant Isolation").
- **Decide per project:** Tenancy isolation architecture (shared RLS, schema-per-tenant, DB-per-tenant) (Development with Client).
- **N/A when:** `MULTITENANT` flag is off (single-tenant dedicated deployment).
- **See also:** Connects to `CORE-TQLT.05` (AuthZ matrix).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2). Confidence: `REPO`.

### CORE-TDOM.03 - AI golden evals, RAG retrieval grounding, tool permissions, prompt-injection red-teaming, and multi-run consistency tested
- **Tag:** C:AI — Ensures probabilistic AI/LLM systems meet agreed quality, safety, and prompt-injection defenses before launch.
- **Why required:** Single happy-path demos hide hallucinations, retrieval misses, excessive tool agency (`OWASP LLM06`), and indirect prompt injection (`OWASP LLM01`) (`llmops-and-model-governance.md` Sec 2).
- **Satisfied when:** Versioned golden evaluation suite (including repeated runs for non-deterministic stability, RAG retrieval/faithfulness if `RAG`, tool schema/approval checks if `TOOLS`, and direct/indirect prompt-injection attack tests) passes agreed thresholds with human sample review.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** OWASP LLM Top 10:2025 (`LLM01`, `LLM06`) (`https://owasp.org/www-project-top-10-for-large-language-model-applications/`, OWASP, accessed 2026-11-28); NIST AI RMF 1.0 (`MEASURE 2.5`) (`https://www.nist.gov/itl/ai-risk-management-framework`, NIST, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Acceptable quality thresholds, fairness checks if people-affecting, and HITL action list (Client and Legal).
- **N/A when:** `AI` (and `AISTEP`/`BOTS` AI) flags are off.
- **See also:** Connects to `CORE-TQLT.11` (AI cost/safety).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/ai-applications-and-agents.md` (Sec 2–5); `llmops-and-model-governance.md`; `rag-and-retrieval-systems.md`. Confidence: `REPO`.

### CORE-TDOM.04 - Automation failure paths, idempotency, schedules/time zones, and shadow-mode comparison tested
- **Tag:** C:AUTOMATION — Prevents silent workflow failures, duplicate record creation, and DST/schedule misfires.
- **Why required:** Unattended automations fail silently on expired OAuth tokens, rate limits, or duplicate webhooks unless failure paths and shadow-mode runs are verified (`automation-and-business-systems.md` Sec 2–5).
- **Satisfied when:** Deliberate failure tests (outage, bad payload, expired token, 429 rate limit, duplicate event) route cleanly to error/DLQ alerts, schedule/DST behavior is verified, and shadow-mode outputs match manual baseline before full cutover.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `02-service-specialties/automation-and-business-systems.md` (Sec 2–5).
- **Decide per project:** Shadow-mode duration and manual fallback procedure (Client and Project Delivery).
- **N/A when:** `AUTOMATION` flag is off.
- **See also:** Connects to `CORE-TDES.03` (idempotency/DST).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/automation-and-business-systems.md` (Sec 2–5). Confidence: `REPO`.

### CORE-TDOM.05 - Data/ML pipelines tested for freshness, completeness, duplicates, referential integrity, reconciliation, leakage, and drift
- **Tag:** C:DATA — Prevents silent stale dashboards, duplicate warehouse rows, and leaked/drifted ML predictions.
- **Why required:** Data pipelines rarely crash loudly when upstream schemas shift or joins duplicate rows; automated data-quality assertions and reconciliation catch silent corruption (`data-engineering-and-analytics.md` Sec 2).
- **Satisfied when:** Pipeline tests assert freshness SLAs, non-null/uniqueness/referential integrity, source-to-warehouse row/sum reconciliation, and (if `ML`) train/eval leakage prevention and drift monitoring.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** `02-service-specialties/data-engineering-and-analytics.md` (Sec 2 & 5).
- **Decide per project:** Freshness windows, reconciliation tolerances, and ML drift thresholds (Client with Development).
- **N/A when:** `DATA` and `ML` flags are off.
- **See also:** `02-service-specialties/data-engineering-and-analytics.md`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/data-engineering-and-analytics.md` (Sec 2 & 5). Confidence: `REPO`.

### CORE-TDOM.06 - Infrastructure code tested for drift detection, cloud configuration security, and certificate expiry monitoring
- **Tag:** C:CLOUD — Prevents manual console drift, exposed cloud storage/ports, and expired TLS certificates from causing outages.
- **Why required:** Out-of-band console edits cause `terraform apply` surprises, while unmonitored TLS/domain expirations break production traffic (`cloud-and-platform-engineering.md` Sec 2).
- **Satisfied when:** IaC plan/validation runs cleanly in CI with drift detection enabled, cloud posture checks pass (`CORE-TSTA.05`), and TLS/domain expiry alerts are active.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** `02-service-specialties/cloud-and-platform-engineering.md` (Sec 2).
- **Decide per project:** IaC state backend and drift-check cadence (Development).
- **N/A when:** `CLOUD` flag is off (fully managed PaaS with zero custom cloud infrastructure).
- **See also:** Connects to `CORE-TSTA.05`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/cloud-and-platform-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TDOM.07 - Desktop packaging, code signing, clean install, and auto-update rollback verified
- **Tag:** C:DESKTOP — Prevents OS Gatekeeper/SmartScreen blocks and broken auto-updates on client workstations.
- **Why required:** Unsigned desktop installers trigger OS security blocks, and broken auto-updaters leave users stuck on unpatchable binaries (`desktop-applications.md` Sec 2).
- **Satisfied when:** Signed installers (`Windows`/`macOS`/`Linux` as scoped) pass clean install, uninstall, in-place upgrade, and auto-update + rollback tests on target OS VMs.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `02-service-specialties/desktop-applications.md` (Sec 2 & 5).
- **Decide per project:** Target desktop OS matrix and signing certificate ownership (Development with Client).
- **N/A when:** `DESKTOP` flag is off.
- **See also:** Connects to `CORE-TCHG.06`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/desktop-applications.md` (Sec 2 & 5). Confidence: `REPO`.
