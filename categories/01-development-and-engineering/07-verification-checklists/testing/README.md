---
title: "Core Testing Checklist Family — Design Note and Index"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../../README.md"
  - "./testing-reference.md"
  - "../../../../research/rn-01-software-testing-standards.md"
  - "../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
---

# Core Testing Checklist Family (`CORE-T*`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Design note and index for the **Testing** part of the Core checklist family. Nothing here is approved agency policy until marked `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist family only verifies it.** Grounded in [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md), [`08-verification-and-client-acceptance.md`](../../03-delivery-lifecycle/08-verification-and-client-acceptance.md), and [`rn-01-software-testing-standards.md`](../../../../research/rn-01-software-testing-standards.md).

---

## 1. Design Note (Stage 1)

### Folder Placement & Repository Context
- **Base Branch:** `checklist-testing` is branched from `main` (`4849c6d`) per user direction. Unmerged checklist branches (`checklist-criteria`, `checklist-system`, `checklist-mobile`, `checklist-ai-automation`) exist separately and were not modified.
- **Placement Choice:** Because `07-verification-checklists/` does not exist on `main`, the Core Testing family is placed at `categories/01-development-and-engineering/core-testing-checklist/` (matching the naming style of `web-development-checklist-criteria/` / category-root checklists on `main`).
- **Merge Integration Note:** `CORE-T*` is designed to merge cleanly under `07-verification-checklists/` (replacing or extending `CORE-TST` without duplicating checks) when `checklist-system` and `checklist-testing` are merged into `main`.

### Final File List (Planned Across Stages 1–4)
1. `categories/01-development-and-engineering/core-testing-checklist/README.md` — Design note, area codes, and index *(Stage 1)*.
2. [`testing-reference.md`](./testing-reference.md) — **Deliverable A:** Categorized Test-Type Reference covering all 12 parts *(Stage 1)*.
3. [`../../../../research/rn-01-software-testing-standards.md`](../../../../research/rn-01-software-testing-standards.md) — Verified primary testing standards research note *(Stage 1)*.
4. [`testing-matrix.md`](./testing-matrix.md) — **Deliverable B:** Project-Type × Engagement-Pattern Testing Matrix + "How to choose the tests for a project" *(Stage 2)*.
5. [`core-testing-checklist.md`](./core-testing-checklist.md) — **Deliverable C:** Core Testing Checklist across all 12 parts + Minimum Test Set proposal *(Stage 2)*.
6. [`criteria/README.md`](./criteria/README.md) — **Deliverable D:** Verification criteria files across all 12 parts (`71` entries).
7. [`traceability-map.md`](./traceability-map.md), [`findings.md`](./findings.md), [`flag-registry.md`](./flag-registry.md) — **Deliverable E:** Traceability, findings/conflicts log, and flag registry.

### Area Codes (`LAYER = CORE`, `AREA` starts with `T`)
| Part | Area Code | Scope |
| :--- | :--- | :--- |
| Part 1 | `CORE-TSTR` | Strategy, Risk & Minimum Test Set |
| Part 2 | `CORE-TSTA` | Static Testing (Reviews & Static Analysis) |
| Part 3 | `CORE-TLVL` | Test Levels (Unit, Component, Integration, Contract/API, System, E2E, Acceptance) |
| Part 4 | `CORE-TQLT` | Quality Attributes (ISO/IEC 25010:2023 + Privacy, Observability, Cost) |
| Part 5 | `CORE-TCHG` | Change-Related Testing (Smoke, Sanity, Confirmation, Regression, Upgrades, Migrations) |
| Part 6 | `CORE-TDOM` | Domain Modules (API, Web, Mobile, Data, ML, AI, Automation, Cloud, Payments/Msg, Multi-tenancy, Desktop, Bots) |
| Part 7 | `CORE-TDES` | Test Design Techniques (ISO/IEC/IEEE 29119-4 + Concurrency, Time, Idempotency, Legacy Characterization) |
| Part 8 | `CORE-TDAT` | Test Data & Environments |
| Part 9 | `CORE-TAUT` | Automation & Build Pipeline |
| Part 10 | `CORE-TDEF` | Defects, Measures & Exit Criteria |
| Part 11 | `CORE-TPRD` | Testing in Production & Operation |
| Part 12 | `CORE-TROL` | Roles & Independence in a Small Agency |

### Proposed Adjustments to the Coverage Map
- **No topics removed.** Every topic across Parts 1–12 is retained.
- **Explicit additions highlighted:**
  - *Part 4 (`CORE-TQLT`):* Added explicit **API/Data Interoperability** under Compatibility and **ISO/IEC 25010:2023** updated characteristic names (*Interaction Capability* replacing *Usability*, *Flexibility* replacing *Portability*, plus *Safety* as the 9th characteristic).
  - *Part 8 (`CORE-TDAT`):* Added **Synthetic Data Generation & Seed Versioning** alongside resettable fixtures.
  - *Part 12 (`CORE-TROL`):* Scoped **Two-Person Independence** to our 20-member agency across squads while retaining the **Single-Developer Micro-Engagement Fallback** (`code-quality-and-review.md`).
