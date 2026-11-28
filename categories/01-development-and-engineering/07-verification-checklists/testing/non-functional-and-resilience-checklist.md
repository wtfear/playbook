---
title: "Testing Checklist: Non-Functional, Security, Resilience and Production Testing (TST-NFR)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-architecture-and-strategy.md"
  - "../core.md"
  - "../../04-engineering-standards/performance-and-capacity.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../04-engineering-standards/backup-recovery-and-incident-engineering.md"
  - "../../04-engineering-standards/observability-and-operational-readiness.md"
---

# Testing Checklist: Non-Functional, Security, Resilience & Production (`TST-NFR`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until marked `status: approved`.

**How to perform:**
- **Security (Split by Technique):** Run CVE/secret/SAST scans in CI, test role-by-role authorization matrices and privacy flows (export/deletion/consent/PII-free logs) on staging, and run DAST/pen-testing for high-risk systems.
- **Performance, Resilience & Upgrades:** Run load/stress/spike/endurance tests against staging, rehearse DB migrations/rollbacks and dependency upgrades, and execute a documented `C:DB` backup restore test.
- **Production & Observability:** Verify canary/feature-flag rollouts safely and trigger a controlled synthetic failure to prove monitoring alerts reach a real responder.

**Source playbooks:** [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`backup-recovery-and-incident-engineering.md`](../../04-engineering-standards/backup-recovery-and-incident-engineering.md) (Sec 2), [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2).

- [ ] **M** `TST-NFR.01` **Security (CVE, Secrets & SAST):** Dependency/container CVE scan, secret scan (including Git history), and SAST pass with zero unwaived Critical/High findings (`CORE-SEC.08`, `CORE-ENV.05`)
- [ ] **M** `TST-NFR.02` **Security (Authorization Matrix):** Role-by-role and object-level negative tests confirm unauthenticated and unauthorized roles receive `401`/`403` (`MOD-AUTH`, `CORE-SEC.14`)
- [ ] **M** `TST-NFR.03` **Security (Config & Headers):** HTTPS redirects, security headers, cookie flags, and stack-trace suppression verified on staging/production (`CORE-SEC.01`, `.05`, `.06`, `.11`)
- [ ] **C:PII** `TST-NFR.04` **Privacy Verification:** Consent gating, user data export, account/record deletion, and PII-free logs/crash reports verified end to end (`WEB-ANL`, `MOD-DB.15`–`16`)
- [ ] **C:DB** `TST-NFR.05` **Backup Restore Test (Mandatory for DB):** Automated backup restored to an isolated instance and data integrity verified in a documented restore test (`CORE-OPS.03`, `MOD-DB.11`)
- [ ] **C:DB** `TST-NFR.06` **Migration & Rollback Rehearsal:** Forward schema migration and rollback rehearsed on production-sized anonymised data (`CORE-RLS.03`, `MOD-DB.08`, `SAAS-TST.04`)
- [ ] **M** `TST-NFR.07` **Observability Alert Test:** Controlled test error / synthetic failure proves error tracking, logs, and alerts reach the named responder channel (`CORE-OPS.01`–`02`)
- [ ] **C:INTEGRATIONS** `TST-NFR.08` **Dependency Failure & Upgrade Testing:** Third-party timeouts/rate-limits/outages simulated (`MOD-INT.05`), and major framework/dependency upgrades regression-tested
- [ ] **O** `TST-NFR.09` **Performance (Load, Stress, Spike, Endurance):** Staging load/endurance test verifies latency, throughput, memory stability, and cost against agreed targets (`CORE-TST.14`, `SAAS-OPS.06`)
- [ ] **O** `TST-NFR.10` **DAST & Independent Penetration Test:** Dynamic scan / independent penetration test completed for high-risk, enterprise, or regulated systems (`CORE-SEC.20`, `SAAS-SEC.11`)
- [ ] **O** `TST-NFR.11` **Safe Production Testing & Rollback Drill:** Canary/feature-flag rollout, synthetic production monitors, and release rollback rehearsed (`CORE-RLS.04`, `SAAS-OPS.11`–`12`)
- [ ] **C:MIGRATION** `TST-NFR.12` **Legacy Migration Parity:** Record counts, content parity, and 301 redirect chains verified against the legacy system (`CORE-TST.11`, `WEB-SEO.17`)
