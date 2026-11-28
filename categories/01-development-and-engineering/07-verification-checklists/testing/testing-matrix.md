---
title: "Project-Type and Engagement-Pattern Testing Matrix"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-reference.md"
  - "./core-testing-checklist.md"
  - "../../01-engineering-governance/project-risk-and-tailoring.md"
  - "../../05-engagement-patterns/README.md"
---

# Project-Type & Engagement-Pattern Testing Matrix

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All cell tags (`M`, `C:FLAG`, `O`, `N/A`) are **proposals** for founder review. Nothing here is approved agency policy until marked `status: approved`.

---

## 1. How to Choose the Tests for a Project

Follow these 5 steps for every new project or engagement on our 20-member team:
1. **Identify the Project Type column(s):** Pick every deliverable column that applies (e.g., a SaaS product with a mobile companion app uses both **SaaS** and **Mobile**). Where two columns disagree on the same row, the stricter tag wins (`M` > `C:FLAG` > `O` > `N/A`).
2. **Apply the Engagement Pattern modifier:** Read the **Engagement Pattern** column (`Prototype / MVP`, `Takeover / Rescue`, `Migration`, `Maintenance`, `Emergency Fix`, `Client Exit`). For a **Prototype / MVP**, any `M` item may be deferred only if documented in writing with client risk acceptance (`CORE-TSTR.04`); for **Takeover / Rescue**, add characterization tests (`CORE-TDES.06`).
3. **Evaluate `C:FLAG` triggers:** Check the active project flags (`DB`, `PUBLICAPI`, `INTEGRATIONS`, `PAY`, `ACCOUNTS`, `PII`, `MULTILANG`, `MULTITENANT`, `AI`, `REGULATED`, `MIGRATION`, etc.). Any `C:FLAG` cell whose flag is active becomes mandatory (`M`) for this project; inactive flags are skipped.
4. **Tailor depth by Risk Tier:** Use [`project-risk-and-tailoring.md`](../../01-engineering-governance/project-risk-and-tailoring.md) to set depth (e.g., whether `O` items like Penetration Testing or Property-Based Testing are promoted to `M` for regulated/high-risk systems).
5. **Assign Independent Reviewers:** Across our 20-member team, assign peer code review and exploratory/pre-release QA to a squad member other than the primary author (using the solo-engineer fallback only for rare single-developer micro-engagements).

---

## 2. Project-Type Matrix (11 Deliverables)

**Cross-links:** Detailed definitions in [`testing-reference.md`](./testing-reference.md) | Verifiable checklist items in [`core-testing-checklist.md`](./core-testing-checklist.md) (`CORE-TSTR`, `CORE-TSTA`, `CORE-TLVL`, `CORE-TQLT`, `CORE-TCHG`, `CORE-TDOM`, `CORE-TDES`, `CORE-TDAT`, `CORE-TAUT`, `CORE-TDEF`, `CORE-TPRD`, `CORE-TROL`) | Pilot criteria in [`criteria/README.md`](./criteria/README.md).

Legend: `M` = Mandatory (unless documented `N/A`) | `C:FLAG` = Mandatory when flag active | `O` = Optional | `N/A (<reason>)` = Not applicable. **Zero blank cells.**

| Test Type / Area (Ref) | Web | Mobile | SaaS | AI Agents | Automation | Backend & APIs | Data & Analytics | ML Deploy | Cloud & Platform | Desktop | Chatbots & Bots |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Test Strategy & Risk Plan** (`1.1`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Static: Req/Design/Code Review** (`2.1`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Static: Lint, Types, SAST, Secrets, CVE** (`2.2`) | `M` | `M` | `M` | `M` | `C:CUSTOMCODE` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Static: IaC / Container Scan** (`2.3`) | `C:CLOUD` | `N/A (client binary)` | `C:CLOUD` | `C:CLOUD` | `C:SELFHOSTED` | `C:CLOUD` | `C:CLOUD` | `C:CLOUD` | `M` | `N/A (client binary)` | `C:CLOUD` |
| **Level: Unit (Critical Logic)** (`1.1`) | `M` | `M` | `M` | `M` | `C:CUSTOMCODE` | `M` | `M` | `M` | `C:CUSTOMCODE` | `M` | `M` |
| **Level: Component** (`1.2`) | `O` | `O` | `M` | `O` | `N/A (workflow nodes)` | `O` | `O` | `O` | `N/A (infra modules)` | `O` | `O` |
| **Level: Integration & Sandboxes** (`1.3`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Level: Contract & API** (`1.4`) | `C:PUBLICAPI` | `C:PUBLICAPI` | `C:PUBLICAPI` | `C:TOOLS` | `C:EVENTDRIVEN` | `M` | `C:PUBLICAPI` | `C:PUBLICAPI` | `O` | `N/A (local app)` | `C:INTEGRATIONS` |
| **Level: System & E2E Journeys** (`1.5–1.6`) | `M` | `M` | `M` | `M` | `M` | `O` | `O` | `O` | `O` | `M` | `M` |
| **Level: Client UAT & Ops OAT** (`1.7`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Quality: Functional Correctness** (`2.1`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Quality: Performance (Load/CWV/Startup)** (`2.2`) | `M` | `M` | `M` | `M` | `C:FINANCIAL` | `M` | `M` | `M` | `M` | `M` | `O` |
| **Quality: Compatibility (Browser/Device/OS)** (`2.3`) | `M` | `M` | `M` | `C:WEB` | `N/A (headless)` | `N/A (headless)` | `N/A (headless)` | `N/A (headless)` | `N/A (headless)` | `M` | `C:WEB` |
| **Quality: Usability & Accessibility** (`2.4`) | `M` | `M` | `M` | `C:CUSTOMERFACING` | `N/A (headless)` | `N/A (headless)` | `O` | `N/A (headless)` | `N/A (headless)` | `M` | `C:CUSTOMERFACING` |
| **Quality: Reliability & Backup Restore** (`2.5`) | `C:DB` | `C:DB` | `M` | `C:DB` | `M` | `C:DB` | `C:DB` | `C:DB` | `M` | `C:DB` | `C:DB` |
| **Quality: AuthZ Matrix (Role-by-Role)** (`2.6`) | `C:ACCOUNTS` | `C:ACCOUNTS` | `M` | `C:ACCOUNTS` | `C:MULTICLIENT` | `M` | `C:ACCOUNTS` | `C:ACCOUNTS` | `M` | `C:ACCOUNTS` | `C:ACCOUNTS` |
| **Quality: DAST / Independent Pen Test** (`2.6`) | `O` | `O` | `C:REGULATED` | `O` | `O` | `O` | `O` | `O` | `C:REGULATED` | `O` | `O` |
| **Quality: Maintainability (Testability)** (`2.7`) | `M` | `M` | `M` | `M` | `C:CUSTOMCODE` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Quality: Portability & Config Parity** (`2.8`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Quality: Localization & RTL** (`2.9`) | `C:MULTILANG` | `C:MULTILANG` | `C:MULTILANG` | `C:MULTILANG` | `C:SCHEDULED` | `C:MULTILANG` | `O` | `N/A (model IO)` | `N/A (infra)` | `C:MULTILANG` | `C:MULTILANG` |
| **Quality: Privacy (Export/Del/Consent)** (`2.10`) | `C:PII` | `C:PII` | `M` | `C:PII` | `C:PII` | `C:PII` | `C:PII` | `C:PII` | `C:PII` | `C:PII` | `C:PII` |
| **Quality: Observability (Alerts Fire)** (`2.11`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `O` | `M` |
| **Quality: Cost / Spend Caps** (`2.12`) | `C:CLOUD` | `C:AI` | `M` | `M` | `C:AISTEP` | `C:CLOUD` | `C:CLOUD` | `M` | `M` | `N/A (local)` | `C:AI` |
| **Quality: Safety / Fail-Safes** (`2.13`) | `C:REGULATED` | `C:REGULATED` | `C:REGULATED` | `M` | `C:FINANCIAL` | `C:REGULATED` | `C:REGULATED` | `M` | `C:REGULATED` | `C:REGULATED` | `M` |
| **Change: Smoke, Confirmation, Regression** (`3.1–3.4`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Change: Sanity & Upgrade Testing** (`3.2, 3.5–3.6`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| **Change: Migration Rehearsal & Rollback** (`3.7`) | `C:DB` | `C:DB` | `M` | `C:DB` | `C:RECORDS` | `C:DB` | `C:DB` | `C:DB` | `M` | `C:DB` | `C:DB` |
| **Change: Backward Compatibility** (`3.8`) | `C:PUBLICAPI` | `M` | `M` | `C:PUBLICAPI` | `C:EVENTDRIVEN` | `M` | `C:PUBLICAPI` | `C:PUBLICAPI` | `M` | `M` | `C:INTEGRATIONS` |
| **Technique: EP, BVA, State, Decision Tables** (`4.1`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `O` | `M` | `M` |
| **Technique: Exploratory Charters** (`4.2`) | `M` | `M` | `M` | `M` | `O` | `O` | `O` | `O` | `O` | `M` | `M` |
| **Technique: Property-Based / Mutation** (`4.3`) | `O` | `O` | `O` | `O` | `O` | `O` | `O` | `O` | `N/A (infra)` | `O` | `O` |
| **Technique: Concurrency, Time, Idempotency** (`4.4`) | `C:PAY` | `C:OFFLINE` | `M` | `C:TOOLS` | `M` | `M` | `M` | `O` | `O` | `C:OFFLINE` | `C:INTEGRATIONS` |
| **Technique: Legacy Characterisation** (`4.5`) | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` | `C:TAKEOVER` |
| **Domain: Tenant Isolation** (`5`) | `C:MULTITENANT` | `C:MULTITENANT` | `M` | `C:MULTITENANT` | `C:MULTICLIENT` | `C:MULTITENANT` | `C:MULTITENANT` | `C:MULTITENANT` | `C:MULTITENANT` | `N/A (single user)` | `C:MULTITENANT` |
| **Domain: AI Evals, RAG, Injection, Bias** (`5`) | `C:AI` | `C:AI` | `C:AI` | `M` | `C:AISTEP` | `C:AI` | `N/A (BI SQL)` | `M` | `N/A (infra)` | `C:AI` | `M` |
| **Domain: Automation Failure & Shadow** (`5`) | `N/A (not workflow)` | `N/A (not workflow)` | `C:INTEGRATIONS` | `C:WRITE` | `M` | `C:INTEGRATIONS` | `M` | `O` | `O` | `N/A (local app)` | `C:WRITE` |
| **Domain: Data Pipelines & ML Drift** (`5`) | `N/A (no pipeline)` | `N/A (no pipeline)` | `C:DATA` | `C:RAG` | `C:RECORDS` | `C:DATA` | `M` | `M` | `N/A (infra)` | `N/A (no pipeline)` | `N/A (no pipeline)` |
| **Process: Data, Pipeline, Defects, Prod, Roles** (`6.2–6.6`) | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |

---

## 3. Engagement-Pattern Modifier Matrix (6 Patterns)

| Test Area / Emphasis | Prototype / MVP | Takeover / Rescue | Migration | Maintenance | Emergency Fix | Client Exit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Strategy & Known Exclusions** | `M` (document skipped checks) | `M` (audit baseline) | `M` (parity scope) | `M` (retainer scope) | `M` (hotfix scope) | `M` (exit verification) |
| **Static Scans & Secrets** | `M` | `M` | `M` | `M` | `M` | `M` (history scan) |
| **Legacy Characterisation Tests** | `N/A (greenfield)` | `M` | `M` | `O` | `O` | `N/A (handover)` |
| **Confirmation & Sanity Testing** | `M` | `M` | `M` | `M` | `M` | `N/A (no code fix)` |
| **Full Regression Suite** | `O` (smoke only) | `M` | `M` | `M` | `M` (post-merge) | `N/A (no feature change)` |
| **Data / Content Parity & Redirects** | `N/A (greenfield)` | `O` | `M` | `N/A (no migration)` | `N/A (hotfix)` | `M` (export integrity) |
| **Backup Restore & Exit Access Audit** | `O` | `M` | `M` | `M` | `O` | `M` (revoke & confirm) |
| **Client UAT Sign-Off** | `M` (demo sign-off) | `M` | `M` | `C:FEATURE` | `M` (incident confirm) | `M` (exit sign-off) |
