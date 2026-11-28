---
title: "Checklist System Findings Log"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../web-development-checklist.md"
  - "../open-questions.md"
  - "../coverage-gap-register.md"
---

# Checklist System Findings Log

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Records ambiguities, duplicates, tag doubts, bundled checks, missing topics, repo conflicts, GAP items, and cross-category dependencies discovered while building `07-verification-checklists/`. Checklists are not altered to resolve underlying repo gaps.

---

## 1. Duplicate / Overlapping Items Identified During Migration
- `W09.01` (`CORE-SEC.01`) and `W20.05` (`CORE-HST.05`): both check HTTP-to-HTTPS redirect (kept `CORE-HST.05` focused on canonical host + redirect DNS/hosting layer and `CORE-SEC.01` on whole-site HTTPS).
- `W09.07` (`CORE-SEC.07`), `W05.06` (`WEB-FE.06`), and `W21.04` (`CORE-ENV.04`): three-way overlap on keeping secrets out of client code/repos.
- `W09.08` (`CORE-SEC.08`) and `W27.02` (`CORE-MNT.02`): pre-launch dependency CVE scan vs. ongoing scheduled dependency updates.
- `W09.14` (`CORE-SEC.13`) and `W22.07` (`CORE-TST.07`): pre-launch security testing appears in both Security and Testing & QA.
- `W07.11` (`MOD-DB.11`), `W25.03` (`CORE-OPS.03`), and `W27.03` (`CORE-MNT.03`): automated backups and restore testing appear in Database, Monitoring/Operations, and Maintenance.
- `W07.14` (`MOD-DB.13`), `W01.07` (`CORE-REQ.07`), and `W09.13` (`CORE-SEC.12`): personal data minimization/inventory overlaps across Requirements, DB, and Security.
- `W04.11` (`WEB-UX.11`) and `W17.09` (`WEB-SEO.09`): image alt text appears in both Accessibility and Technical SEO.
- `W19.01` (`WEB-PRF.01`), `W19.02` (`WEB-PRF.02`), and `W17.10` (`WEB-SEO.10`): mobile Core Web Vitals measurement appears in both Performance and Technical SEO.

## 2. Doubtful M / C / O Tags (Logged, Not Altered)
- `W09.12` (`CORE-SEC.11`, SSRF): tagged `M`, though conditional on whether the server fetches user-supplied URLs.
- `W09.03` (`CORE-SEC.03`, parameterized DB queries): tagged `M` in Security despite `DB` being a conditional module.
- `W07.16` (`MOD-AUTH.12`, delete/export user data): tagged `C:ACCOUNTS` in seed, though `PII` form-only sites without user logins also have deletion/export obligations under GDPR/DPDP.

## 3. Bundled Items (Multiple Checks in One)
- `W01.05` (`CORE-REQ.05`): bundles 7 NFR domains in one item.
- `W09.05` (`CORE-SEC.05`): bundles 4 distinct HTTP security headers.
- `W09.09` (`CORE-SEC.09`): bundles access restriction with closing unused accounts, ports, and services.
- `W09.10` (`CORE-SEC.10`): bundles default credentials, sample data, debug mode, and test endpoints.
- `W09.16` (`MOD-UPL.01`): bundles upload type/size limits, server-side content checks, private storage, and non-execution.
- `W13.22` (`MOD-PAY.21`): bundles product metadata and structured data.

## 4. Repo Conflicts Observed
- **Quarterly DR Restore Drills:** `04-engineering-standards/data-databases-and-test-data.md` (Section 5, line 61) lists quarterly backup restore drills as evidence, whereas `03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Section 5, line 70) classifies them as an optional, billable client SOW add-on.
- **OWASP Top 10 Edition:** Repo standards cite OWASP Top 10 without specifying the 2025 edition (where SSRF merged into A01:2025 Broken Access Control).
- **Warranty Length:** `open-questions.md` (`ENG-Q04`) leaves 14 vs. 30 days open (owned by Sales/Delivery), while `CORE-MNT` verifies that intake/severity/terms are agreed per contract.

## 5. Vague Words Removed During Migration
- Seed items `W07.02` (*"sensible data types"*), `W10.09` (*"normalised sensibly"*), `W13.03` (*"persists sensibly"*), and `W18.09` (*"appropriate access"* / *"limited access"*) contained subjective phrasing; wording adjustments are tracked in `migration-from-web-v0.md` and will be anchored to objective pass conditions in Stage 2/3 criteria.

## 6. Cross-Category Decision Dependencies
- **Sales (`05-sales`) & Project Delivery (`11-project-delivery-and-client-service`):** scope inclusions/exclusions, change request rules, warranty duration (`ENG-Q04`), ongoing support boundaries, UAT sign-off.
- **Finance (`10-finance-and-money-management`):** running cost estimates, client vs. agency billing custody (`ENG-Q02`), payment reconciliation, currency rounding, tax/GST invoice rules, LLM spend caps (`ENG-Q21`).
- **Legal, Security & Risk (`12-legal-security-and-risk-management`):** privacy laws (GDPR/DPDP), consent rules, retention/deletion terms, third-party DPA/ToS acceptability, AI data-sharing terms (`ENG-Q06`), open-source license approvals, order record retention.
- **Marketing (`06-marketing`):** content supply, local SEO NAP data, tracking/conversion definitions, marketing unsubscribe copy.
- **People (`04-people-and-relationship-management`):** skill gap staffing (`CORE-EST.05`), contractor access lifecycle (`ENG-Q22`).

## 7. Stage 2 Pilot Findings (`CORE-SEC`, `MOD-DB`, `WEB-SEO`, `AIA`)
- **Open Questions Linked in Criteria:** `ENG-Q16` (vector DB choice in `AIA-ARC.04`), `ENG-Q06` (AI data-sharing terms in `MOD-AI`), and `ENG-Q21` (LLM spend caps in `MOD-AI`) remain `[Pending Founder Decision]` in `open-questions.md`; checklists verify that a project-level decision is recorded without imposing an agency default.
- **Cross-File Boundary (`MOD-AI` vs. `AIA`):** `AIA-ARC.03` (HITL approval UX tested) and `AIA-AGT.04` (golden + adversarial eval gate before release) extend `MOD-AI.04` and `MOD-AI.08`/`MOD-AI.12` with AI-specialty verification depth rather than duplicating the general module checks.
- **`WEB-SEO` Cross-Section Overlaps:** `WEB-SEO.04` (heading order) and `WEB-SEO.09` (image alt text) overlap with `WEB-UX` accessibility checks, and `WEB-SEO.10` (Core Web Vitals) delegates performance targets to `WEB-PRF` (`LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at 75th percentile cited as external reference).
- **Pre-existing Repo Frontmatter Note:** `web-development-checklist.md` has pre-existing `name:`/`type:` frontmatter keys instead of `title:`/`document_type:` (reported by `scripts/validate-docs.js`); left untouched under Safety Rule 2.

## 8. SaaS Type Checklist Integration Overlaps (`types/saas.md`) — RESOLVED
All 8 overlap groups were resolved using the **Single-Home Rule** (`7` exact duplicates removed from `types/saas.md` with canonical IDs cited in section intros and zero ID renumbering; `21` stricter SaaS-delta items kept in `types/saas.md` and annotated with `(extends ...)`):
- **`MOD-MTN` vs. `SAAS-TEN` (RESOLVED):** Kept `SAAS-TEN.02` (`extends MOD-MTN.01` — server session/token derivation), `SAAS-TEN.03` (`extends MOD-MTN.01` — queues/background jobs), `SAAS-TEN.07` (`extends MOD-MTN.02` — central DAL/RLS enforcement), and `SAAS-TEN.08` (`extends MOD-MTN.03` — S1 route-level automated leakage tests); cited `MOD-MTN.01`–`03` in Section 2 intro.
- **`MOD-API` vs. `SAAS-API` (RESOLVED):** Removed exact duplicate `SAAS-API.03` (cited `MOD-API.13` in Section 7 intro). Kept stricter deltas `SAAS-API.02` (`extends MOD-API.10` — per-key/per-tenant limits), `SAAS-API.04` (`extends MOD-API.14` — deprecation-notice process before first consumer), and `SAAS-API.07` (`extends MOD-API.04` — filtering + idempotency keys).
- **`MOD-INT` vs. `SAAS-API` / `SAAS-OPS` (RESOLVED):** Removed exact duplicate `SAAS-OPS.09` (cited `CORE-ARC.08` and `MOD-INT.05` in Section 8 intro). Kept stricter deltas `SAAS-API.05` (`extends MOD-INT.02` — customer-owned/revocable credentials) and `SAAS-API.10` (`extends MOD-INT.05` — customer-visible failure remedy + retry-safe sync).
- **`MOD-PAY` vs. `SAAS-BIL` (RESOLVED):** Removed exact duplicates `SAAS-BIL.01` (`MOD-PAY.01`), `SAAS-BIL.06` (`MOD-PAY.10`), and `SAAS-BIL.07` (`MOD-PAY.06`, `MOD-PAY.07`), citing them in Section 4 intro. Kept stricter deltas `SAAS-BIL.02` (`extends MOD-PAY.02, MOD-PAY.03` — subscription state & out-of-order webhooks), `SAAS-BIL.10` (`extends MOD-PAY.09` — pre-launch reconciliation run), and `SAAS-BIL.11` (`extends MOD-PAY.05` — credits, disputes, no-DB admin tools).
- **`MOD-UPL` vs. `SAAS-SEC.04` (RESOLVED):** Kept `SAAS-SEC.04` (`extends MOD-UPL.01` — cross-tenant serving isolation via separate domain/safe headers).
- **`MOD-AI` vs. `SAAS-SEC.05` / `SAAS-ANA.02` (RESOLVED):** Kept `SAAS-SEC.05` (`extends MOD-AI.10` — prompt, cache, and training tenant isolation) and `SAAS-ANA.02` (`extends MOD-AI.02` — per-tenant AI budget limits).
- **`CORE-SEC` vs. `SAAS-SEC` (RESOLVED):** Kept stricter SaaS deltas `SAAS-SEC.02` (`extends CORE-SEC.07` — cross-tenant secret/account separation), `SAAS-SEC.03` (`extends CORE-SEC.07` — rotation procedure exercised), `SAAS-SEC.07` (`extends CORE-SEC.08` — S2 container/infra scanning), `SAAS-SEC.08` (`extends CORE-SEC.13` — internal-network TLS + backups/storage at rest), `SAAS-SEC.10` (`extends CORE-SEC.17` — elevated from `O` to `M·S2`), and `SAAS-SEC.11` (`extends CORE-SEC.20` — S3 enterprise pen-test + closure tracking).
- **`CORE-OPS` / `MOD-DB` vs. `SAAS-OPS` / `SAAS-INC` / `SAAS-DLC` / `SAAS-HND` (RESOLVED):** Removed exact duplicates `SAAS-INC.01` (cited `CORE-OPS.06` in Section 9 intro) and `SAAS-DLC.06` (cited `MOD-DB.12` in Section 5 intro). Kept stricter deltas `SAAS-OPS.03` (`extends CORE-OPS.01, CORE-OPS.02`), `SAAS-OPS.08` (`extends CORE-OPS.03`), `SAAS-INC.05` (`extends CORE-DOC.02`), and `SAAS-HND.05` (`extends CORE-OPS.04`).

## 9. Mobile Type Checklist Integration Overlaps (`types/mobile.md`)
All `143` items in `types/mobile.md` were preserved intact with mobile-specific deltas annotated `(extends ...)` for Stage 3 criteria:
- **`CORE-SEC` vs. `MOB-SEC`:** `MOB-SEC.01` (`extends CORE-SEC.07` — no secrets embedded in client app binary), `MOB-SEC.04` (`extends CORE-SEC.01` — TLS everywhere with zero insecure release exceptions), `MOB-SEC.08` (`extends CORE-SEC.10` — debug/test endpoints stripped from release builds), `MOB-SEC.09` (`extends CORE-SEC.02` — OWASP Mobile guidance vs. OWASP Web Top 10), and `MOB-SEC.17` (`extends CORE-SEC.20` — high-risk mobile security test).
- **`MOD-AUTH` vs. `MOB-SEC.12`:** `MOB-SEC.12` (`extends MOD-AUTH` — server-side session revocation / remote sign-out for lost or stolen devices).
- **`MOD-API` vs. `MOB-API` / `MOB-SEC`:** `MOB-SEC.03` (`extends MOD-API.01` — server-side price/permission enforcement), `MOB-SEC.05` (`extends CORE-OPS.08, MOD-API.09` — no secrets/PII in crash reports or logs), `MOB-API.01` (`extends MOD-API.14` — backward-compatible versioning for older app versions in the wild), `MOB-API.04` (`extends MOD-API.05` — timeouts/retries/idempotency for mobile networks), `MOB-API.05` (`extends MOD-API.04` — mobile payload/pagination/image sizing), and `MOB-API.06` (`extends MOD-API.10` — rate limits against modified/scripted mobile clients).
- **`MOD-PAY` vs. `MOB-IAP.07`:** `MOB-IAP.07` (`extends MOD-PAY.01` — external payment provider allowed per store rules + hosted checkout); `MOB-IAP.01`–`06` cover store-specific IAP validation/restore/refund rules distinct from `MOD-PAY`.
- **`MOD-MSG` vs. `MOB-PSH`:** Distinct messaging channels (`MOD-MSG` covers email/SMS/WhatsApp; `MOB-PSH` covers APNs/FCM push notifications, token lifecycle, lock-screen privacy, and deep-link routing).
- **`CORE-OPS` / `CORE-TST` vs. `MOB-MNT` / `MOB-TST`:** `MOB-MNT.01` (`extends CORE-OPS.01, CORE-OPS.02` — mobile crash reporting & release health alerts), `MOB-MNT.04` (`extends CORE-SEC.08, CORE-OPS.07` — scheduled SDK/dependency updates), and `MOB-TST.01` (`extends CORE-TST` — real-device matrix, install/upgrade/reinstall, permissions, offline, release build testing).

## 10. AI Agents & Automation Checklists Stage 1 Pilot Findings (`types/ai-applications-and-agents.md`, `types/automation-and-business-systems.md`)
- **`AIA-*` Single-Home Merge (RESOLVED on `checklist-unified`):** `types/ai-agents.md` (141 items across 16 sections) and `types/ai-applications-and-agents.md` (15 items across 3 sections) were unified into [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (**143 unique items**) and [`criteria/type-ai-applications-and-agents.md`](./criteria/type-ai-applications-and-agents.md) (**44 criteria entries**, preserving all 34 Stage 1 Pilot entries from `type-ai-agents.md` plus all unique/enriched `AIA-ARC`, `AIA-RAG`, and `AIA-OBS.01` entries), and the duplicate `types/ai-agents.md` and `criteria/type-ai-agents.md` files were removed. Exact item merge mapping from the prior 15-item `ai-applications-and-agents.md`:
  - `AIA-ARC.01` (prompting vs. RAG vs. fine-tuning) -> `AIA-ARC.10` (**M**, unique item preserved)
  - `AIA-ARC.02` (structured output validation) -> merged into `AIA-ARC.04` (**M**)
  - `AIA-ARC.03` (HITL approval for high-impact actions) -> merged into `AIA-TLS.09` (**C:WRITE**) & `AIA-HUM.01` (**M**)
  - `AIA-ARC.04` (vector DB & indexing architecture, `ENG-Q16`) -> `AIA-RAG.13` (**C:RAG**, unique item preserved)
  - `AIA-ARC.05` (tiered model routing) -> merged into `AIA-ARC.09` (**O**)
  - `AIA-RAG.01` (chunking & metadata schema) -> merged into `AIA-RAG.02` (**C:RAG**)
  - `AIA-RAG.02` (embedding pinning & re-indexing) -> merged into `AIA-RAG.03` (**C:RAG**)
  - `AIA-RAG.03` (source citations & provenance) -> merged into `AIA-RAG.07` (**C:RAG**)
  - `AIA-RAG.04` (RAG Triad retrieval quality evaluation) -> merged into `AIA-RAG.04` (**C:RAG**)
  - `AIA-RAG.05` (hybrid search / reranking) -> merged into `AIA-RAG.11` (**O**)
  - `AIA-AGT.01` (max steps, recursion, timeout) -> merged into `AIA-TLS.05` (**C:TOOLS**)
  - `AIA-AGT.02` (tool schema validation, sandbox, scoped credentials) -> merged into `AIA-TLS.01`, `AIA-TLS.02`, `AIA-TLS.13` (**C:TOOLS**)
  - `AIA-AGT.03` (tool action audit log) -> merged into `AIA-TLS.07` (**C:TOOLS**)
  - `AIA-AGT.04` (golden eval + adversarial injection tests) -> merged into `AIA-EVL.01` (**M**) & `AIA-INJ.06` (**C:UNTRUSTED**)
  - `AIA-AGT.05` (tracing spans: prompt versions, context IDs, tokens, latency) -> merged into `AIA-OBS.01` (**M**)
- **`MOD-AI` Replacement Note:** `types/ai-applications-and-agents.md` supersedes `modules/ai-features.md` (`MOD-AI`, migrated from Web Section 28) for AI-centred projects; `MOD-AI.01`–`15` remain cross-referenced where relevant (`AIA-ARC`, `AIA-TLS`, `AIA-INJ`, `AIA-RAG`, `AIA-PRV`, `AIA-REL`, `AIA-EVL`).
- **Flag Registry Notes (`MULTICLIENT` vs. `MULTITENANT`, `REGULATED`):** `REGULATED` is shared between `types/saas.md` (`SAAS-DLC.07`, `SAAS-ENT.05`) and `types/ai-applications-and-agents.md` (`AIA-PRV.07`). `MULTICLIENT` (`AUT-MCL.01`–`06` for agency-hosted multi-client automation workspaces) is kept distinct from `MULTITENANT` (`MOD-MTN` / `AIA-RAG.06` / `AIA-REL.08` for multi-tenant SaaS/AI apps).
- **Stage 1 Pilot GAPs (`AIA-EVL`, `AIA-TLS`, `AIA-INJ`):** Repo is silent on human sample calibration of evals (`AIA-EVL.04`), prompt/eval split hygiene (`AIA-EVL.06`), LLM-as-judge calibration (`AIA-EVL.09`), agent dry-run mode (`AIA-TLS.11`), reversible action undo (`AIA-TLS.14`), and the explicit three-leg exfiltration check (`AIA-INJ.03`).
- **Missing Playbook Standards for Remaining AI/Automation Sections:** Category 01 has no dedicated standard yet for agent memory (`AIA-MEM`) or voice AI / telephony (`AIA-VOI`).
- **Unmerged Branch Note:** `checklist-mobile` (`67546a7`) and `checklist-system` (`907f286`) are unmerged; `checklist-ai-automation` was branched from `checklist-system` per user direction.

## 11. Cross-Branch Consolidation Resolutions (`checklist-unified`)
Consolidated `checklist-system`, `checklist-mobile`, `checklist-ai-automation`, `checklist-testing`, and `checklist-criteria` into `07-verification-checklists/` and resolved all 4 logged cross-branch conflicts:
1. **Integration Testing (`O` vs. `M` — RESOLVED):** `CORE-TLVL.03` in `testing/core-testing-checklist.md` is the canonical **`M`** gate for boundary integration tests (DB, queue, third-party sandboxes), while `CORE-TST.12` in `core.md` remains **`O`** specifically for *extra integration breadth beyond critical logic*.
2. **Backup Restore Test (`C:DB` vs. `M` — RESOLVED):** Canonical rule is **`C:DB`** (`MOD-DB.11` & `CORE-TQLT.04` — mandatory whenever a database exists; `N/A` only for stateless apps with zero persistent DB), aligning `CORE-OPS.03` with `MOD-DB.11`.
3. **Accessibility Legal-Decision Note (RESOLVED):** `CORE-TQLT.03` (`C:WEB`, `M` in `testing-matrix.md` for Web/Mobile/SaaS/Desktop, `C:CUSTOMERFACING` for AI/Bots) and `WEB-UX.07` are aligned: Engineering verifies technical WCAG 2.2 AA compliance, while **Legal decides** jurisdictional legal accessibility obligations per client/region.
4. **`CORE-TST` vs. `CORE-T*` Boundary (RESOLVED):** `testing/core-testing-checklist.md` (`CORE-T*`, 12 parts, 71 items + 71 criteria) is the canonical Core Testing family; `core.md` Section 9 (`CORE-TST.01`–`18`) serves as the compact summary pointer cross-linked to `./testing/core-testing-checklist.md` without duplicating criteria.

## 12. Standalone Backend & APIs Type Checklist Findings (`types/backend-and-apis.md`, `BAPI`)
- **Zero-Duplication Boundary with `MOD-API` (`modules/backend-and-apis.md`):** `MOD-API.01`–`18` remain the base checks for any project with `BACKEND` or `PUBLICAPI`; `types/backend-and-apis.md` (`BAPI-*`, 35 items + 35 1-to-1 criteria in `criteria/type-backend-and-apis.md`) adds standalone API/service depth and explicitly marks `(extends MOD-API.XX)` on 16 items (`BAPI-CNT.01`–`06`, `BAPI-SEC.01`, `BAPI-SEC.04`, `BAPI-ASY.01`, `BAPI-ASY.05`, `BAPI-RT.04`, `BAPI-RES.01`, `BAPI-RES.03`, `BAPI-RES.06`, `BAPI-OPS.01`, `BAPI-OPS.04`).
- **RFC 7807 vs. RFC 9457 Alignment:** `04-engineering-standards/api-and-integration-engineering.md` (Sec 2) still cites RFC 7807 (Problem Details); `BAPI-CNT.05` cites RFC 9457 (which obsoletes RFC 7807 with the same `type`/`title`/`status`/`detail` fields) and logs the reference update for the next standards pass.
- **Open Decisions Deferred to Playbook:** Queue/worker framework selection (Python Celery/RQ/Temporal vs. Node BullMQ/Hatchet) and standard commercial API deprecation window (`30` vs. `90` days) remain open in `02-service-specialties/backend-apis-and-integrations.md` (Sec 8) and are left blank in `types/backend-and-apis.md`'s Project Decisions table.

## 13. Risk-Tier Tailoring, Situational Overlays & Bug Fixes (`checklist-overlays-and-tailoring`)
- **Risk-Tier 1 / 2 / 3 Tailoring (`core.md` + `README.md`):** Added a Risk-Tier Selector (`Tier 1 Lightweight`, `Tier 2 Standard`, `Tier 3 High-Risk`) aligned with `01-engineering-governance/project-risk-and-tailoring.md`, downgrading non-baseline `CORE-*` items to `O` on Tier 1 engagements to eliminate brochure-site checkbox bloat.
- **4 Situational Overlays (`overlays/` + `criteria/overlays.md`):** Added `OVR-HFX` (`hotfix.md`, 13 items), `OVR-PRO` (`prototype.md`, 13 items), `OVR-TKV` (`takeover.md`, 16 items), and `OVR-EXT` (`client-exit.md`, 16 items) with 58 1-to-1 criteria entries.
- **Bug 1 (`CORE-TST` vs. `CORE-T*`):** Replaced duplicate mandatory testing items in `core.md` Section 9 (`CORE-TST`) with a single pointer block to `./testing/core-testing-checklist.md` (`CORE-T*`).
- **Bug 2 (`MOD-API` conditional activation):** Added explicit conditional-activation notice in `modules/backend-and-apis.md` and `README.md` clarifying module `M` tags apply only when the module is activated.
- **Bug 3 (`·S1`/`·S2`/`·S3` notation):** Documented the `tag·stage` suffix convention used by `types/saas.md` in `README.md` Section 3.
- **Bug 4 (`WEB-SEO.10` external benchmark framing):** Explicitly framed `LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` in `criteria/web-seo.md` as external Google Search Central / web.dev reference benchmarks (time-sensitive), not invented agency policy.
