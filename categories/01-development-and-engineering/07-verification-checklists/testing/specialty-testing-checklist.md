---
title: "Testing Checklist: Domain and Specialty Testing (TST-SPC)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-architecture-and-strategy.md"
  - "../modules/multi-tenancy.md"
  - "../types/saas.md"
  - "../types/mobile.md"
  - "../types/ai-agents.md"
  - "../types/automation-and-business-systems.md"
---

# Testing Checklist: Domain & Specialty Testing (`TST-SPC`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until marked `status: approved`.

**How to perform:** Activate only the rows matching the project's **Applicability Matrix** (`MULTITENANT`, `Mobile`/`Desktop`, `AI`/`ML`, `Automation`, `Data`, `Cloud/IaC`). Each item links to the owning specialty checklist for detailed pass criteria.

**Source playbooks:** [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2), [`mobile-applications.md`](../../02-service-specialties/mobile-applications.md) (Sec 3–5), [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–5), [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2–5), [`data-engineering-and-analytics.md`](../../02-service-specialties/data-engineering-and-analytics.md) (Sec 2), [`cloud-and-platform-engineering.md`](../../02-service-specialties/cloud-and-platform-engineering.md) (Sec 2).

- [ ] **C:MULTITENANT** `TST-SPC.01` **Tenant Isolation:** Automated negative tests prove Tenant A cannot read, mutate, or export Tenant B data across UI, API, files, search, caches, or background jobs (`MOD-MTN.03`, `SAAS-TEN.08`)
- [ ] **C:BILLING** `TST-SPC.02` **Billing Lifecycle:** Provider test-clock scenarios (trial end, upgrade/downgrade, proration, failed payment, cancellation, webhook replay) verified (`SAAS-TST.03`)
- [ ] **C:MOBILE** `TST-SPC.03` **Mobile Real Devices & Release Build:** Core flows, screen readers, and crash reporting verified on physical iOS/Android devices with signed release builds (`MOB-TST.01`, `MOB-TST.05`–`07`)
- [ ] **C:MOBILE** `TST-SPC.04` **Mobile Install, Upgrade & Permissions:** Fresh install, upgrade from prior version (preserving local DB), uninstall, and denied/revoked permissions tested (`MOB-TST.02`–`03`)
- [ ] **C:MOBILE** `TST-SPC.05` **Mobile Offline, Push & Deep Links:** Flight-mode sync retries, push notifications (foreground/background/closed), and universal/deep links tested (`MOB-TST.04`, `MOB-TST.08`–`09`)
- [ ] **C:AI** `TST-SPC.06` **AI Evals & Non-Determinism:** Versioned eval suite (including RAG retrieval/grounding, tool calls, and repeated runs for non-deterministic outputs) passes agreed thresholds with human sample review (`AIA-EVL.01`–`08`)
- [ ] **C:AI** `TST-SPC.07` **AI Red-Team, Bias & Cost/Latency:** Direct/indirect prompt-injection, secret-exfiltration, runaway-loop, cost/latency load tests, and fairness/bias checks (where `REGULATED` people decisions apply) executed (`AIA-INJ.06`, `AIA-PRV.07`, `AIA-TST.03`–`04`)
- [ ] **C:AUTOMATION** `TST-SPC.08` **Automation Failure-Path & Shadow Mode:** Outage/malformed-data/expired-token/duplicate-event tests pass, and workflow runs alongside the manual process before full cutover (`AUT-TST.03`–`04`, `AUT-TST.07`)
- [ ] **C:DATA** `TST-SPC.09` **Data / ML Pipelines:** Pipeline tests verify freshness, completeness, duplicate prevention, referential integrity, source-to-dashboard reconciliation, and ML leakage/drift checks (`data-engineering-and-analytics.md` Sec 2)
- [ ] **C:CLOUD** `TST-SPC.10` **Cloud & Infrastructure:** IaC validation/plan review, cloud drift detection, container/image scanning, and certificate expiry alerts verified (`cloud-and-platform-engineering.md` Sec 2)
- [ ] **C:DESKTOP** `TST-SPC.11` **Desktop Installers & Auto-Update:** Signed installer, clean install/uninstall, upgrade, and auto-update rollback verified (`desktop-applications.md` Sec 2)
