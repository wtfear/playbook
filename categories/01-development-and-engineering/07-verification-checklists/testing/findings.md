---
title: "Core Testing Findings Log"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-matrix.md"
  - "./core-testing-checklist.md"
  - "./traceability-map.md"
  - "./flag-registry.md"
---

# Core Testing Findings Log

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Records unmerged-branch status, matrix-vs.-checklist conflicts, GAPs, bundled items, time-sensitive claims, and cross-category dependencies discovered while building the Core Testing family.

---

## 1. Unmerged Checklists & Branch Reconciliation
- **Unmerged branches exist:** `checklist-criteria`, `checklist-system`, `checklist-mobile`, and `checklist-ai-automation` are unmerged branches; `checklist-testing` was branched from `main` per user direction.
- **Matrix vs. Unmerged `checklist-system` Conflicts (to resolve on merge):**
  1. **Integration Testing:** `testing-matrix.md` marks Integration (`1.3`) **`M`** across all deliverables, whereas `CORE-TST.12` on `checklist-system` marks *"Automated unit and integration tests beyond the critical logic"* as **`O`**.
  2. **Backup Restore Test:** `testing-matrix.md` marks Backup Restore **`C:DB`** (mandatory whenever a DB exists, `M` for SaaS/Automation/Cloud), aligning with `MOD-DB.11` (`C:DB`) and `CORE-OPS.03` (`M`), resolving the earlier contradiction where a draft matrix rated restore `O` for Web/Mobile.
  3. **Accessibility:** `testing-matrix.md` marks Accessibility **`M`** for Web/Mobile/SaaS/Desktop and **`C:CUSTOMERFACING`** for AI/Bots, noting **Legal decides** jurisdictional obligations (`CORE-TQLT.03`).
  4. **Contract & API Testing:** `CORE-TLVL.04` places Contract/API testing in Core Testing (`C:PUBLICAPI` / `M` for Backend APIs), overlapping `SAAS-API.09` (`types/saas.md`) and `MOD-API.16` on `checklist-system`.

## 2. GAPs (No Playbook Basis Yet)
- `CORE-TLVL.02` (Component testing), `CORE-TQLT.08` (RTL/localization testing), `CORE-TCHG.06` (mobile/desktop in-place upgrade testing), `CORE-TDES.02` (state-transition testing), and `CORE-TDES.06` (pairwise/property-based/mutation testing) have `GAP: repo is silent` and rely on verified external standards (`ISTQB`, `ISO 25010:2023`, `ISO 29119-4`).

## 3. Bundled Items & Doubtful Tags (Logged, Not Altered)
- `CORE-TSTA.03` bundles dependency CVE scan, secret scan, Git-history secret scan, and SAST into one lean Core item.
- `CORE-TQLT.01` bundles Core Web Vitals, API latency, mobile startup, and load/stress/endurance under agreed per-project budgets.
- `CORE-TDOM.03` (`C:AI`) intentionally summarizes AI evals, RAG grounding, tool permissions, red-teaming, and multi-run stability as a single routing check pointing to the AI specialty checklist.

## 4. Repo Conflicts Observed
- **Quarterly DR Restore Drills:** `data-databases-and-test-data.md` (Sec 5) lists quarterly backup restore drills as evidence, whereas `11-operation-maintenance-and-technical-closure.md` (Sec 5) classifies them as an optional, billable client SOW add-on. `CORE-TQLT.04` requires a pre-launch restore test (`C:DB`) and leaves recurring post-launch DR drills as a per-project SOW decision.

## 5. Time-Sensitive External References
- `CORE-TQLT.01` (`web.dev Core Web Vitals` thresholds: `LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at 75th percentile) and all candidate tool examples (`Vitest`, `Playwright`, `k6`, `Semgrep`, `Trivy`, `Gitleaks`, `OWASP ZAP`, `Testcontainers`) are marked *time-sensitive: verify before adoption*.

## 6. Cross-Category Decision Dependencies
- **Sales (`05-sales`) & Project Delivery (`11-project-delivery-and-client-service`):** commercial effort estimates (`CORE-TSTR.02`), stage gates & UAT windows (`CORE-TSTR.03`, `CORE-TROL.02`), accepted test exclusions (`CORE-TSTR.04`), known-issue waivers (`CORE-TDEF.02`), and DR drill SOW scope (`CORE-TQLT.04`).
- **Legal (`12-legal-security-and-risk-management`):** accessibility legal obligations (`CORE-TQLT.03`), privacy/consent/retention rules (`CORE-TQLT.07`), approved AI coding tools (`CORE-TROL.03`, `ENG-Q06`), and high-risk pen-test requirements (`CORE-TQLT.06`).
- **Finance (`10-finance-and-money-management`):** cloud/AI spend ceilings (`CORE-TQLT.11`, `ENG-Q21`) and staging infrastructure cost tier (`CORE-TDAT.03`).
