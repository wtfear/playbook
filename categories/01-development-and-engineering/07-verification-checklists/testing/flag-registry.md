---
title: "Core Testing Flag Registry"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-matrix.md"
  - "./core-testing-checklist.md"
  - "./findings.md"
---

# Core Testing Flag Registry

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Registers all flags used in [`./testing-matrix.md`](./testing-matrix.md) and [`./core-testing-checklist.md`](./core-testing-checklist.md). No global flag registry exists on `main`; when `checklist-system` (`07-verification-checklists/`) is reconciled, these align with its global registry.

| Flag | Meaning | Testing Items / Matrix Rows Activated | Cross-Checklist Notes |
| :--- | :--- | :--- | :--- |
| `DB` | Project has a database | `CORE-TQLT.04` (mandatory restore), `CORE-TCHG.05` (migration rehearsal) | Shared with `MOD-DB` on `checklist-system` |
| `PUBLICAPI` | Exposes public or partner APIs | `CORE-TLVL.04` (contract/API), `CORE-TCHG.07` (backward compat) | Shared with `MOD-API` on `checklist-system` |
| `INTEGRATIONS` | Uses external third-party APIs | `CORE-TLVL.03` (sandboxes), `CORE-TDOM.01` | Shared with `MOD-INT` on `checklist-system` |
| `PAY` | Online payments / transactions | `CORE-TDOM.01`, `CORE-TDES.03` (concurrency/idempotency) | Shared with `MOD-PAY` on `checklist-system` |
| `ACCOUNTS` | User login, sessions, or roles | `CORE-TQLT.05` (role-by-role AuthZ matrix) | Shared with `MOD-AUTH` on `checklist-system` |
| `PII` | Collects or stores personal data | `CORE-TQLT.07` (consent/export/deletion/PII-free logs) | Shared cross-checklist flag |
| `MULTILANG` | Multiple languages, regions, or RTL | `CORE-TQLT.08` (localization & RTL) | Shared with `MOD-I18N` on `checklist-system` |
| `MULTITENANT` | Multi-customer shared system | `CORE-TDOM.02` (cross-tenant isolation tests) | Shared with `MOD-MTN` on `checklist-system` |
| `WEB` | Web UI deliverable | `CORE-TQLT.02` (compatibility), `CORE-TQLT.03` (accessibility) | Aligns with `types/web.md` |
| `MOBILE` | Mobile app deliverable | `CORE-TCHG.06` (in-place upgrade), `CORE-TCHG.07` | Aligns with `types/mobile.md` |
| `SAAS` | Multi-tenant SaaS product | Matrix SaaS column | Aligns with `types/saas.md` |
| `AI` | AI / LLM features or agents | `CORE-TQLT.11` (cost/safety), `CORE-TDOM.03` (evals/red-team) | Shared with `MOD-AI` / `types/ai-applications-and-agents.md` |
| `ML` | Custom ML model deployment | `CORE-TDOM.05` (leakage/drift/fairness) | Core-testing / Data-ML specific |
| `AUTOMATION` | Workflow / business automation | `CORE-TDOM.04` (failure paths/shadow mode) | Aligns with `types/automation-and-business-systems.md` |
| `DATA` | Data pipeline / warehouse / BI | `CORE-TDOM.05` (freshness/completeness/reconciliation) | Aligns with `data-engineering-and-analytics.md` |
| `CLOUD` | Custom cloud / IaC / containers | `CORE-TSTA.05` (IaC/container scan), `CORE-TDOM.06` (drift/certs) | Aligns with `cloud-and-platform-engineering.md` |
| `DESKTOP` | Desktop application deliverable | `CORE-TDOM.07` (packaging/signing/auto-update) | Aligns with `desktop-applications.md` |
| `REGULATED` | Regulated domain (health/finance/etc.) | Matrix Safety/DAST/Pen-test triggers | Shared with `types/saas.md` / `types/ai-applications-and-agents.md` |
| `MIGRATION` | Replaces or migrates live system | Matrix Migration column, parity & redirect checks | Shared cross-checklist flag |
| `TAKEOVER` | Existing/legacy codebase takeover | `CORE-TDES.05` (characterisation tests) | Engagement-pattern trigger |
| `PROTOTYPE` | Prototype / MVP / POC | Matrix Prototype column (`CORE-TSTR.04` exclusions) | Engagement-pattern trigger |
