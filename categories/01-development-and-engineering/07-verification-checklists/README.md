---
title: "07. Verification Checklists (Three-Layer System)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../web-development-checklist.md"
  - "./core.md"
  - "./migration-from-web-v0.md"
  - "./traceability-map.md"
  - "./findings.md"
---

# 07. Verification Checklists

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** This verification-checklist system and all `M` / `C` / `O` tag assignments are **proposals** for founder review. Nothing here is approved agency policy until marked `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

---

## 1. Stage 1 Design Note

- **Folder Choice:** Placed in `categories/01-development-and-engineering/07-verification-checklists/` rather than directly in the category root. The legacy seed (`web-development-checklist.md`) lived un-foldered at the category root; placing the layered system in `07-` aligns with `01-engineering-governance` through `06-engineering-improvement`.
- **Three-Layer Split:**
  1. **Core (`core.md`):** 15 universal engineering areas required on every project (`CORE-REQ`, `CORE-EST`, `CORE-ARC`, `CORE-SEC`, `CORE-VAL`, `CORE-REL`, `CORE-HST`, `CORE-ENV`, `CORE-TST`, `CORE-UAT`, `CORE-RLS`, `CORE-OPS`, `CORE-DOC`, `CORE-MNT`, `CORE-AID`).
  2. **Modules (`modules/`):** 10 feature-activated modules (`MOD-API`, `MOD-DB`, `MOD-AUTH`, `MOD-INT`, `MOD-PAY`, `MOD-MSG`, `MOD-UPL`, `MOD-MTN`, `MOD-AI`, `MOD-I18N`).
  3. **Types (`types/`):** One type checklist per service specialty in `02-service-specialties/`. Stage 1 creates `types/web.md` (`WEB-*`); Stage 2 adds `ai-applications-and-agents.md` (`AIA-*`); Stage 3 adds the remaining 6 specialties (`AUT`, `MOB`, `DAT`, `CLD`, `DSK`, `API`).
- **Adjustments to Proposed Split (Justified):**
  - **CMS (`W16.01`–`W16.13`) kept in `types/web.md` (`WEB-CMS`)** rather than creating an 11th module, because CMS editorial workflows in the seed checklist are tied to web publishing; if headless CMS for mobile-only apps becomes common, `WEB-CMS` can be promoted to `MOD-CMS` without renumbering existing IDs.
  - **Cross-cutting conditional items redistributed out of Core/Web into their owning Modules:** `W03.12`/`W26.13` (`PUBLICAPI`) moved to `MOD-API`; `W03.13`/`W07.17`/`W22.15` (`MULTITENANT`) moved to `MOD-MTN`; `W09.15`/`W22.13`/`W07.16` (`ACCOUNTS`) moved to `MOD-AUTH`; `W09.16` (`UPLOADS`) moved to `MOD-UPL`; `W22.11` (`EMAIL`) moved to `MOD-MSG`; `W22.12` (`PAY`) moved to `MOD-PAY`; `W25.12` (`INTEGRATIONS`) moved to `MOD-INT`; `W26.14` (`DB`) moved to `MOD-DB`; `W24.11` (`SEO`) moved to `types/web.md` (`WEB-SEO`). This eliminates duplicate checks across files.
- **No-Duplication Rule:** Each item lives in exactly one file. Other files cross-reference its ID rather than repeating it.

---

## 2. Manual Assembly Workflow (No Generator Script)

To assemble a project's verification checklist by hand:
1. Create a project checklist folder in the project's docs or tracker.
2. Check if a **Situational Overlay** ([`overlays/README.md`](./overlays/README.md)) applies (`HOTFIX`, `PROTOTYPE`, `TAKEOVER`, `CLIENT-EXIT`); if `HOTFIX`, `PROTOTYPE`, or `CLIENT-EXIT` applies, use that overlay instead of the full `core.md` gate.
3. Otherwise, select the **Risk Tier** (`Tier 1 Lightweight`, `Tier 2 Standard`, or `Tier 3 High-Risk`) at the top of [`core.md`](./core.md) and copy [`core.md`](./core.md) into the project.
4. Review the **Flag Registry** below and copy only the **Module** files (`modules/*.md`) whose flags apply to the project. *(Note: `M` tags inside a module file apply **only when that module is activated**, never on pure static sites.)*
5. Copy the applicable **Type** file(s) (`types/*.md`) matching the deliverables (e.g., `web.md` + `ai-applications-and-agents.md` for an AI-enabled web app).
6. For every active item in the copied files, record **Status** (`Done` / `N/A` with reason / `Open`) and attach **Evidence** (PR link, test output, screenshot, or sign-off note). Do not tick the master copies in this repository.

---

## 3. ID Scheme & Tag Meanings

- **ID Format:** `{LAYER}-{AREA}.{NN}` (for example `CORE-SEC.03`, `MOD-DB.05`, `WEB-SEO.04`, `OVR-HFX.01`). IDs are never reused or renumbered.
- **Layer Codes:** `CORE` (Universal), `MOD` (Feature Modules), `OVR` (Situational Overlays), `WEB` (Web), `SAAS` (SaaS), `MOB` (Mobile), `BAPI` (Backend & APIs), `AUT` (Automation & Business Systems), `AIA` (AI Applications & Agents), `DAT` (Data Engineering & Analytics), `CLD` (Cloud & Platform), `DSK` (Desktop).

| Tag | Meaning |
| :--- | :--- |
| **M** | Mandatory (or mandatory *when the owning module/overlay is activated*). Must be Done, or marked `N/A` with a one-line reason. |
| **C:FLAG** | Conditional. Mandatory when that flag applies to the project; otherwise skip it. |
| **O** | Optional or recommended. Do it when the project warrants it; skipping needs no justification. |
| **`·S1` / `·S2` / `·S3`** | Stage-scoped suffix used in `types/saas.md` (`S1` MVP/launch, `S2` growth/scale, `S3` enterprise/compliance), e.g., `M·S2` or `C:BILLING·S1`. |

---

## 4. Flag Registry (Global, Non-Colliding)

| Flag | Meaning | Primary Module / Section Activated |
| :--- | :--- | :--- |
| `PUBLICAPI` | Exposes an API to external consumers (mobile app, partners) | [`modules/backend-and-apis.md`](./modules/backend-and-apis.md) |
| `BACKEND` | Has custom server-side backend endpoints or business logic | [`modules/backend-and-apis.md`](./modules/backend-and-apis.md) |
| `DB` | Has its own database | [`modules/database-and-data.md`](./modules/database-and-data.md) |
| `ACCOUNTS` | User accounts or any login, including an admin login | [`modules/authentication-and-authorization.md`](./modules/authentication-and-authorization.md) |
| `INTEGRATIONS` | Uses third-party APIs or services beyond basic analytics | [`modules/third-party-integrations.md`](./modules/third-party-integrations.md) |
| `PAY` | Takes online payments | [`modules/payments-and-ecommerce.md`](./modules/payments-and-ecommerce.md) |
| `SHOP` | Sells products (catalogue, cart, orders) | [`modules/payments-and-ecommerce.md`](./modules/payments-and-ecommerce.md) |
| `EMAIL` | Sends email, SMS, or WhatsApp messages | [`modules/email-sms-and-messaging.md`](./modules/email-sms-and-messaging.md) |
| `UPLOADS` | Users or admins upload files | [`modules/file-uploads.md`](./modules/file-uploads.md) |
| `MULTITENANT` | Serves several customers or organisations from one system | [`modules/multi-tenancy.md`](./modules/multi-tenancy.md) |
| `AI` | Has AI features (chatbot, RAG, agents) | [`modules/ai-features.md`](./modules/ai-features.md) |
| `MULTILANG` | Several languages, regions, or currencies | [`modules/languages-and-regions.md`](./modules/languages-and-regions.md) & `WEB-SEO` |
| `PII` | Collects or stores personal data (forms, accounts, orders, analytics IDs) | `CORE-REQ`, `MOD-DB`, `WEB-ANL`, `CORE-MNT` |
| `MIGRATION` | Replaces or migrates an existing live site or system | `CORE-REQ`, `CORE-HST`, `CORE-TST`, `CORE-RLS`, `WEB-SEO` |
| `CMS` | Client edits content through a CMS | [`types/web.md`](./types/web.md) (`WEB-CMS`) |
| `SEO` | Search visibility matters (public site) | [`types/web.md`](./types/web.md) (`WEB-SEO`) |
| `TENANCY-SHARED` | SaaS customers share DB/app, separated by tenant ID (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-TEN`) |
| `TENANCY-ISOLATED` | Each SaaS customer has a separate DB or deployment (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-TEN`) |
| `RUN-AGENCY` | Agency operates the live SaaS after launch (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-INC`, `SAAS-HND`) |
| `RUN-CLIENT` | Client or client team operates the SaaS after handover (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-INC`, `SAAS-HND`) |
| `BILLING` | Self-serve SaaS subscriptions through a billing provider (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-BIL`) |
| `METERED` | SaaS charges depend on measured usage (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-BIL`) |
| `TRIAL` | SaaS free trial or free tier (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-PLN`) |
| `SSO` | Enterprise single sign-on (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-ONB`, `SAAS-ADM`) |
| `REGULATED` | Handles health, financial, children's, or government-identity data (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-DLC`, `SAAS-ENT`) |
| `RESIDENCY` | Customers require a choice of data location (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-DLC`) |
| `IMPERSONATION` | Support/admin staff can view or act inside customer accounts (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-ADM`) |
| `WHITELABEL` | Customers use custom domains or their own branding (`types/saas.md`) | [`types/saas.md`](./types/saas.md) (`SAAS-TEN`) |
| `IOS` | Platform choice: app ships on iOS (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-PLT`, `MOB-REL`, `MOB-STO`) |
| `ANDROID` | Platform choice: app ships on Android (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-PLT`, `MOB-REL`, `MOB-STO`) |
| `CROSSPLATFORM` | Shared codebase for iOS and Android (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-PLT.09`) |
| `OFFLINE` | Mobile app must work offline or partially offline (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-OFF`) |
| `PUSH` | Mobile app sends push notifications (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-PSH`, `MOB-TST.08`) |
| `IAP` | Mobile app sells digital goods or subscriptions via store IAP (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-IAP`) |
| `EXTPAY` | Mobile app takes external payments for physical goods/services (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-IAP.07`) & `MOD-PAY` |
| `SENSITIVE-PERMS` | Mobile app uses camera, mic, location, contacts, photos, or health (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-PRV.07`) |
| `PRIVATE-DIST` | Mobile app distributed privately rather than public app stores (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-STO`) |
| `WEBVIEW` | Mobile app embeds web content (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-SEC.11`) |
| `DEEPLINKS` | Mobile app opens from deep links or inter-app requests (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-SEC.10`, `MOB-TST.09`) |
| `MINORS` | Mobile app may be used by children (`types/mobile.md`) | [`types/mobile.md`](./types/mobile.md) (`MOB-PRV.09`) |
| `TOOLS` | AI system can call tools or APIs (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-EVL.07`, `AIA-TLS`) |
| `WRITE` | AI system can change data, send messages, or spend money (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-TLS.09`–`12`, `AIA-TST.06`) |
| `RAG` | Answers draw on stored documents or a knowledge base (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-RAG`, `AIA-EVL.08`) |
| `UNTRUSTED` | AI reads content outsiders can write (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-INJ.01`–`07`) |
| `AUTONOMOUS` | AI runs without a person watching each step (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-HUM.05`) |
| `MULTIAGENT` | Several AI agents cooperate (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-MAG`) |
| `MEMORY` | AI remembers information between sessions (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-MEM`) |
| `VOICE` | AI speaks or listens on calls/voice assistants (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-VOI`, `AIA-PRV.08`) |
| `CUSTOMERFACING` | End customers talk to the AI directly (`types/ai-applications-and-agents.md`) | [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-PRV.05`–`06`) |
| `LOWCODE` | Built in a low-code or no-code automation platform (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-DES.01`) |
| `CUSTOMCODE` | Automation built as custom scripts or services (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-TST.09`) |
| `SCHEDULED` | Automation runs on a schedule (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-REL.10`) |
| `EVENTDRIVEN` | Automation runs on incoming event or webhook (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-REL.11`) |
| `APPROVAL` | Automation includes human approval steps (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-DES.03`, `AUT-REC.05`) |
| `MESSAGING` | Automation sends email, WhatsApp, SMS, or chat externally (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-MSG`) |
| `FINANCIAL` | Automation touches money, invoices, orders, or accounting (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-REC.05`–`09`) |
| `RECORDS` | Automation creates or changes records in CRM/ERP/DB (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-REC.01`–`04`) |
| `DOCUMENTS` | Automation reads documents, forms, or emails (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-DAT`) |
| `AISTEP` | Automation includes steps that use a language model (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-AIS`) & `AIA` |
| `SELFHOSTED` | Automation platform runs on agency-managed servers (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-MON.08`, `AUT-SEC.07`–`08`) |
| `MULTICLIENT` | Agency hosts automations for several clients on one platform (`types/automation-and-business-systems.md`) | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-MCL`) |
| `WEB` | Web UI deliverable (Testing Matrix & Core Testing) | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TQLT.02`–`03`) & [`types/web.md`](./types/web.md) |
| `MOBILE` | Mobile app deliverable (Testing Matrix & Core Testing) | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TCHG.06`–`07`) & [`types/mobile.md`](./types/mobile.md) |
| `SAAS` | Multi-tenant SaaS product (Testing Matrix) | [`testing/testing-matrix.md`](./testing/testing-matrix.md) & [`types/saas.md`](./types/saas.md) |
| `ML` | Custom machine-learning model deployment | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TDOM.05`) |
| `AUTOMATION` | Workflow / business automation deliverable | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TDOM.04`) & [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) |
| `DATA` | Data pipeline / warehouse / BI analytics | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TDOM.05`) |
| `CLOUD` | Custom cloud infrastructure / IaC / containers | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TSTA.05`, `CORE-TDOM.06`) |
| `DESKTOP` | Desktop application deliverable | [`testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TDOM.07`) |
| `TAKEOVER` | Engagement pattern: existing/legacy codebase takeover | [`overlays/takeover.md`](./overlays/takeover.md) (`OVR-TKV`) & `CORE-TDES.05` |
| `PROTOTYPE` | Engagement pattern: prototype / MVP / POC | [`overlays/prototype.md`](./overlays/prototype.md) (`OVR-PRO`), [`testing/testing-matrix.md`](./testing/testing-matrix.md), & `CORE-TSTR.04` |
| `HOTFIX` | Engagement pattern: emergency P0/P1 production hotfix | [`overlays/hotfix.md`](./overlays/hotfix.md) (`OVR-HFX`) |
| `CLIENT-EXIT` | Lifecycle Stage 12: retirement and client offboarding | [`overlays/client-exit.md`](./overlays/client-exit.md) (`OVR-EXT`) |
| `GRAPHQL` | Service exposes a GraphQL API (`types/backend-and-apis.md`) | [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-SEC.05`) |
| `GRPC` | Service exposes gRPC endpoints (`types/backend-and-apis.md`) | [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-SEC.06`) |
| `REALTIME` | Service uses WebSockets or Server-Sent Events (`types/backend-and-apis.md`) | [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-RT.01`–`05`) |
| `QUEUES` | Service uses async message queues or background workers (`types/backend-and-apis.md`) | [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-ASY.01`–`02`) |
| `WEBHOOKS-OUT` | Service delivers outgoing webhooks to consumer URLs (`types/backend-and-apis.md`) | [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-ASY.04`) |
| `S2S-AUTH` | Service authenticates service-to-service or machine callers (`types/backend-and-apis.md`) | [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-SEC.02`–`03`) |

---

## 5. File Inventory (Stage 1)

### Core & Governance Files
- [`core.md`](./core.md) — Universal Core checklist (15 areas)
- [`testing/README.md`](./testing/README.md) — **Core Testing Checklist Family (`CORE-T*`, 12 parts, 71 items):** [`testing-reference.md`](./testing/testing-reference.md), [`testing-matrix.md`](./testing/testing-matrix.md), [`core-testing-checklist.md`](./testing/core-testing-checklist.md), and [`testing/criteria/README.md`](./testing/criteria/README.md)
- [`migration-from-web-v0.md`](./migration-from-web-v0.md) — Complete mapping from legacy `W{section}.{item}` IDs to `{LAYER}-{AREA}.{NN}`
- [`traceability-map.md`](./traceability-map.md) — Playbook file/heading to checklist ID mapping (skeleton in Stage 1)
- [`findings.md`](./findings.md) — Ambiguities, overlaps, tag doubts, repo conflicts, and GAPs

### Modules (`modules/`)
- [`modules/backend-and-apis.md`](./modules/backend-and-apis.md) (`MOD-API`)
- [`modules/database-and-data.md`](./modules/database-and-data.md) (`MOD-DB`)
- [`modules/authentication-and-authorization.md`](./modules/authentication-and-authorization.md) (`MOD-AUTH`)
- [`modules/third-party-integrations.md`](./modules/third-party-integrations.md) (`MOD-INT`)
- [`modules/payments-and-ecommerce.md`](./modules/payments-and-ecommerce.md) (`MOD-PAY`)
- [`modules/email-sms-and-messaging.md`](./modules/email-sms-and-messaging.md) (`MOD-MSG`)
- [`modules/file-uploads.md`](./modules/file-uploads.md) (`MOD-UPL`)
- [`modules/multi-tenancy.md`](./modules/multi-tenancy.md) (`MOD-MTN`)
- [`modules/ai-features.md`](./modules/ai-features.md) (`MOD-AI`)
- [`modules/languages-and-regions.md`](./modules/languages-and-regions.md) (`MOD-I18N`)

### Situational Overlays (`overlays/`)
- [`overlays/README.md`](./overlays/README.md) — Overlay scoping & override rules (`OVR-*`, `58` items total)
- [`overlays/hotfix.md`](./overlays/hotfix.md) (`OVR-HFX`, 13 items) — Emergency production hotfix fast-track
- [`overlays/prototype.md`](./overlays/prototype.md) (`OVR-PRO`, 13 items) — Time-boxed prototype / PoC safety floor
- [`overlays/takeover.md`](./overlays/takeover.md) (`OVR-TKV`, 16 items) — Legacy/undocumented codebase takeover gate
- [`overlays/client-exit.md`](./overlays/client-exit.md) (`OVR-EXT`, 16 items) — Stage 12 retirement & client offboarding

### Types (`types/`)
- [`types/web.md`](./types/web.md) (`WEB`) — Web Applications & Websites
- [`types/saas.md`](./types/saas.md) (`SAAS`) — SaaS Products (multi-tenancy, subscriptions, operations, enterprise readiness)
- [`types/mobile.md`](./types/mobile.md) (`MOB`) — Mobile Applications (iOS, Android, cross-platform)
- [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA`) — AI Applications and Agents (unified 16-section, 143-item checklist; criteria in [`criteria/type-ai-applications-and-agents.md`](./criteria/type-ai-applications-and-agents.md))
- [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT`) — Automation and Business Systems (14-section checklist; criteria pending Stages 2–3)
- [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI`) — Backend and APIs (6-section, 35-item standalone API/backend checklist; 1-to-1 criteria in [`criteria/type-backend-and-apis.md`](./criteria/type-backend-and-apis.md))
- `data-engineering-and-analytics.md` (`DAT`), `cloud-and-platform-engineering.md` (`CLD`), `desktop-applications.md` (`DSK`) — *Pending Stage 3*

### Criteria (`criteria/`)
- [`criteria/README.md`](./criteria/README.md) — Criteria index (Stage 2 Pilot complete: [`core-sec.md`](./criteria/core-sec.md), [`mod-db.md`](./criteria/mod-db.md), [`web-seo.md`](./criteria/web-seo.md), [`type-ai-applications-and-agents.md`](./criteria/type-ai-applications-and-agents.md); remaining criteria pending Stage 3)
