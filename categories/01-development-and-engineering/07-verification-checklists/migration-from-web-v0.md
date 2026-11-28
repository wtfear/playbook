---
title: "Migration Table from Legacy web-development-checklist.md (v0)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../web-development-checklist.md"
  - "./core.md"
  - "./types/web.md"
---

# Migration Table from Legacy `web-development-checklist.md` (v0)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Maps all `423` legacy items (`W01.01`–`W29.06`) from [`../web-development-checklist.md`](../web-development-checklist.md) into the three-layer system (`core.md`, `modules/*.md`, `types/web.md`). Zero legacy items were dropped.

## Summary
- **Total Legacy Items:** `423` (`W01.01`–`W29.06`)
- **Moved:** `409`
- **Reworded (to remove vague words or update cross-references):** `12` (`W05.03`, `W07.02`, `W10.09`, `W13.13`, `W13.21`, `W17.10`, `W18.09`, `W22.07`, `W24.11`, `W25.13`, `W27.02`, `W27.03`, `W27.05` — 13 total including `W24.11`)
- **Merged (redundant cross-references):** `2` (`W22.12` -> `MOD-PAY.06`; `W26.13` -> `MOD-API.13`)
- **Removed:** `0`
- **New Optional Items Added:** `2` (`MOD-UPL.02`, `MOD-UPL.03` in `modules/file-uploads.md`)

---

## Complete Mapping Table (423 Legacy Items)

| Legacy ID | Legacy Tag | New ID | New File | Migration Note |
| :---: | :---: | :---: | :--- | :--- |
| `W01.01` | `M` | `CORE-REQ.01` | `core.md` | moved |
| `W01.02` | `M` | `CORE-REQ.02` | `core.md` | moved |
| `W01.03` | `M` | `CORE-REQ.03` | `core.md` | moved |
| `W01.04` | `M` | `CORE-REQ.04` | `core.md` | moved |
| `W01.05` | `M` | `CORE-REQ.05` | `core.md` | moved |
| `W01.06` | `M` | `CORE-REQ.06` | `core.md` | moved |
| `W01.07` | `M` | `CORE-REQ.07` | `core.md` | moved |
| `W01.08` | `M` | `CORE-REQ.08` | `core.md` | moved |
| `W01.09` | `M` | `CORE-REQ.09` | `core.md` | moved |
| `W01.10` | `M` | `CORE-REQ.10` | `core.md` | moved |
| `W01.11` | `M` | `CORE-REQ.11` | `core.md` | moved |
| `W01.12` | `M` | `CORE-REQ.12` | `core.md` | moved |
| `W01.13` | `M` | `CORE-REQ.13` | `core.md` | moved |
| `W01.14` | `M` | `CORE-REQ.14` | `core.md` | moved |
| `W01.15` | `M` | `CORE-REQ.15` | `core.md` | moved |
| `W01.16` | `M` | `CORE-REQ.16` | `core.md` | moved |
| `W01.17` | `C:MIGRATION` | `CORE-REQ.17` | `core.md` | moved |
| `W01.18` | `C:PII` | `CORE-REQ.18` | `core.md` | moved |
| `W01.19` | `O` | `CORE-REQ.19` | `core.md` | moved |
| `W01.20` | `O` | `CORE-REQ.20` | `core.md` | moved |
| `W01.21` | `O` | `CORE-REQ.21` | `core.md` | moved |
| `W02.01` | `M` | `CORE-EST.01` | `core.md` | moved |
| `W02.02` | `M` | `CORE-EST.02` | `core.md` | moved |
| `W02.03` | `M` | `CORE-EST.03` | `core.md` | moved |
| `W02.04` | `M` | `CORE-EST.04` | `core.md` | moved |
| `W02.05` | `M` | `CORE-EST.05` | `core.md` | moved |
| `W02.06` | `M` | `CORE-EST.06` | `core.md` | moved |
| `W02.07` | `M` | `CORE-EST.07` | `core.md` | moved |
| `W02.08` | `O` | `CORE-EST.08` | `core.md` | moved |
| `W02.09` | `O` | `CORE-EST.09` | `core.md` | moved |
| `W03.01` | `M` | `CORE-ARC.01` | `core.md` | moved |
| `W03.02` | `M` | `CORE-ARC.02` | `core.md` | moved |
| `W03.03` | `M` | `CORE-ARC.03` | `core.md` | moved |
| `W03.04` | `M` | `CORE-ARC.04` | `core.md` | moved |
| `W03.05` | `M` | `CORE-ARC.05` | `core.md` | moved |
| `W03.06` | `M` | `CORE-ARC.06` | `core.md` | moved |
| `W03.07` | `M` | `CORE-ARC.07` | `core.md` | moved |
| `W03.08` | `M` | `CORE-ARC.08` | `core.md` | moved |
| `W03.09` | `M` | `CORE-ARC.09` | `core.md` | moved |
| `W03.10` | `M` | `CORE-ARC.10` | `core.md` | moved |
| `W03.11` | `M` | `CORE-ARC.11` | `core.md` | moved |
| `W03.12` | `C:PUBLICAPI` | `MOD-API.12` | `modules/backend-and-apis.md` | moved |
| `W03.13` | `C:MULTITENANT` | `MOD-MTN.01` | `modules/multi-tenancy.md` | moved |
| `W03.14` | `O` | `CORE-ARC.12` | `core.md` | moved |
| `W03.15` | `O` | `CORE-ARC.13` | `core.md` | moved |
| `W03.16` | `O` | `CORE-ARC.14` | `core.md` | moved |
| `W03.17` | `O` | `CORE-ARC.15` | `core.md` | moved |
| `W04.01` | `M` | `WEB-UX.01` | `types/web.md` | moved |
| `W04.02` | `M` | `WEB-UX.02` | `types/web.md` | moved |
| `W04.03` | `M` | `WEB-UX.03` | `types/web.md` | moved |
| `W04.04` | `M` | `WEB-UX.04` | `types/web.md` | moved |
| `W04.05` | `M` | `WEB-UX.05` | `types/web.md` | moved |
| `W04.06` | `M` | `WEB-UX.06` | `types/web.md` | moved |
| `W04.07` | `M` | `WEB-UX.07` | `types/web.md` | moved |
| `W04.08` | `M` | `WEB-UX.08` | `types/web.md` | moved |
| `W04.09` | `M` | `WEB-UX.09` | `types/web.md` | moved |
| `W04.10` | `M` | `WEB-UX.10` | `types/web.md` | moved |
| `W04.11` | `M` | `WEB-UX.11` | `types/web.md` | moved |
| `W04.12` | `M` | `WEB-UX.12` | `types/web.md` | moved |
| `W04.13` | `M` | `WEB-UX.13` | `types/web.md` | moved |
| `W04.14` | `M` | `WEB-UX.14` | `types/web.md` | moved |
| `W04.15` | `C:PII` | `WEB-UX.15` | `types/web.md` | moved |
| `W04.16` | `O` | `WEB-UX.16` | `types/web.md` | moved |
| `W04.17` | `O` | `WEB-UX.17` | `types/web.md` | moved |
| `W04.18` | `O` | `WEB-UX.18` | `types/web.md` | moved |
| `W04.19` | `O` | `WEB-UX.19` | `types/web.md` | moved |
| `W05.01` | `M` | `WEB-FE.01` | `types/web.md` | moved |
| `W05.02` | `M` | `WEB-FE.02` | `types/web.md` | moved |
| `W05.03` | `M` | `WEB-FE.03` | `types/web.md` | reworded (replaced "where appropriate" with "where needed, with explicit dimensions") |
| `W05.04` | `M` | `WEB-FE.04` | `types/web.md` | moved |
| `W05.05` | `M` | `WEB-FE.05` | `types/web.md` | moved |
| `W05.06` | `M` | `WEB-FE.06` | `types/web.md` | moved |
| `W05.07` | `M` | `WEB-FE.07` | `types/web.md` | moved |
| `W05.08` | `M` | `WEB-FE.08` | `types/web.md` | moved |
| `W05.09` | `M` | `WEB-FE.09` | `types/web.md` | moved |
| `W05.10` | `O` | `WEB-FE.10` | `types/web.md` | moved |
| `W05.11` | `O` | `WEB-FE.11` | `types/web.md` | moved |
| `W05.12` | `O` | `WEB-FE.12` | `types/web.md` | moved |
| `W05.13` | `O` | `WEB-FE.13` | `types/web.md` | moved |
| `W06.01` | `M` | `MOD-API.01` | `modules/backend-and-apis.md` | moved |
| `W06.02` | `M` | `MOD-API.02` | `modules/backend-and-apis.md` | moved |
| `W06.03` | `M` | `MOD-API.03` | `modules/backend-and-apis.md` | moved |
| `W06.04` | `M` | `MOD-API.04` | `modules/backend-and-apis.md` | moved |
| `W06.05` | `M` | `MOD-API.05` | `modules/backend-and-apis.md` | moved |
| `W06.06` | `M` | `MOD-API.06` | `modules/backend-and-apis.md` | moved |
| `W06.07` | `M` | `MOD-API.07` | `modules/backend-and-apis.md` | moved |
| `W06.08` | `M` | `MOD-API.08` | `modules/backend-and-apis.md` | moved |
| `W06.09` | `M` | `MOD-API.09` | `modules/backend-and-apis.md` | moved |
| `W06.10` | `M` | `MOD-API.10` | `modules/backend-and-apis.md` | moved |
| `W06.11` | `M` | `MOD-API.11` | `modules/backend-and-apis.md` | moved |
| `W06.12` | `C:PUBLICAPI` | `MOD-API.13` | `modules/backend-and-apis.md` | moved |
| `W06.13` | `C:PUBLICAPI` | `MOD-API.14` | `modules/backend-and-apis.md` | moved |
| `W06.14` | `C:INTEGRATIONS` | `MOD-API.15` | `modules/backend-and-apis.md` | moved |
| `W06.15` | `O` | `MOD-API.16` | `modules/backend-and-apis.md` | moved |
| `W06.16` | `O` | `MOD-API.17` | `modules/backend-and-apis.md` | moved |
| `W06.17` | `O` | `MOD-API.18` | `modules/backend-and-apis.md` | moved |
| `W07.01` | `C:DB` | `MOD-DB.01` | `modules/database-and-data.md` | moved |
| `W07.02` | `C:DB` | `MOD-DB.02` | `modules/database-and-data.md` | reworded (replaced "sensible data types" with "explicit column data types") |
| `W07.03` | `C:DB` | `MOD-DB.03` | `modules/database-and-data.md` | moved |
| `W07.04` | `C:DB` | `MOD-DB.04` | `modules/database-and-data.md` | moved |
| `W07.05` | `C:DB` | `MOD-DB.05` | `modules/database-and-data.md` | moved |
| `W07.06` | `C:DB` | `MOD-DB.06` | `modules/database-and-data.md` | moved |
| `W07.07` | `C:DB` | `MOD-DB.07` | `modules/database-and-data.md` | moved |
| `W07.08` | `C:DB` | `MOD-DB.08` | `modules/database-and-data.md` | moved |
| `W07.09` | `C:DB` | `MOD-DB.09` | `modules/database-and-data.md` | moved |
| `W07.10` | `C:DB` | `MOD-DB.10` | `modules/database-and-data.md` | moved |
| `W07.11` | `C:DB` | `MOD-DB.11` | `modules/database-and-data.md` | moved |
| `W07.12` | `C:DB` | `MOD-DB.12` | `modules/database-and-data.md` | moved |
| `W07.13` | `C:DB` | `MOD-DB.13` | `modules/database-and-data.md` | moved |
| `W07.14` | `C:PII` | `MOD-DB.15` | `modules/database-and-data.md` | moved |
| `W07.15` | `C:PII` | `MOD-DB.16` | `modules/database-and-data.md` | moved |
| `W07.16` | `C:ACCOUNTS` | `MOD-AUTH.12` | `modules/authentication-and-authorization.md` | moved |
| `W07.17` | `C:MULTITENANT` | `MOD-MTN.02` | `modules/multi-tenancy.md` | moved |
| `W07.18` | `O` | `MOD-DB.17` | `modules/database-and-data.md` | moved |
| `W07.19` | `O` | `MOD-DB.18` | `modules/database-and-data.md` | moved |
| `W07.20` | `O` | `MOD-DB.19` | `modules/database-and-data.md` | moved |
| `W07.21` | `O` | `MOD-DB.20` | `modules/database-and-data.md` | moved |
| `W07.22` | `O` | `MOD-DB.21` | `modules/database-and-data.md` | moved |
| `W08.01` | `C:ACCOUNTS` | `MOD-AUTH.01` | `modules/authentication-and-authorization.md` | moved |
| `W08.02` | `C:ACCOUNTS` | `MOD-AUTH.02` | `modules/authentication-and-authorization.md` | moved |
| `W08.03` | `C:ACCOUNTS` | `MOD-AUTH.03` | `modules/authentication-and-authorization.md` | moved |
| `W08.04` | `C:ACCOUNTS` | `MOD-AUTH.04` | `modules/authentication-and-authorization.md` | moved |
| `W08.05` | `C:ACCOUNTS` | `MOD-AUTH.05` | `modules/authentication-and-authorization.md` | moved |
| `W08.06` | `C:ACCOUNTS` | `MOD-AUTH.06` | `modules/authentication-and-authorization.md` | moved |
| `W08.07` | `C:ACCOUNTS` | `MOD-AUTH.07` | `modules/authentication-and-authorization.md` | moved |
| `W08.08` | `C:ACCOUNTS` | `MOD-AUTH.08` | `modules/authentication-and-authorization.md` | moved |
| `W08.09` | `C:ACCOUNTS` | `MOD-AUTH.09` | `modules/authentication-and-authorization.md` | moved |
| `W08.10` | `O` | `MOD-AUTH.13` | `modules/authentication-and-authorization.md` | moved |
| `W08.11` | `O` | `MOD-AUTH.14` | `modules/authentication-and-authorization.md` | moved |
| `W08.12` | `O` | `MOD-AUTH.15` | `modules/authentication-and-authorization.md` | moved |
| `W08.13` | `O` | `MOD-AUTH.16` | `modules/authentication-and-authorization.md` | moved |
| `W09.01` | `M` | `CORE-SEC.01` | `core.md` | moved |
| `W09.02` | `M` | `CORE-SEC.02` | `core.md` | moved |
| `W09.03` | `M` | `CORE-SEC.03` | `core.md` | moved |
| `W09.04` | `M` | `CORE-SEC.04` | `core.md` | moved |
| `W09.05` | `M` | `CORE-SEC.05` | `core.md` | moved |
| `W09.06` | `M` | `CORE-SEC.06` | `core.md` | moved |
| `W09.07` | `M` | `CORE-SEC.07` | `core.md` | moved |
| `W09.08` | `M` | `CORE-SEC.08` | `core.md` | moved |
| `W09.09` | `M` | `CORE-SEC.09` | `core.md` | moved |
| `W09.10` | `M` | `CORE-SEC.10` | `core.md` | moved |
| `W09.11` | `M` | `CORE-SEC.11` | `core.md` | moved |
| `W09.12` | `M` | `CORE-SEC.12` | `core.md` | moved |
| `W09.13` | `M` | `CORE-SEC.13` | `core.md` | moved |
| `W09.14` | `M` | `CORE-SEC.14` | `core.md` | moved |
| `W09.15` | `C:ACCOUNTS` | `MOD-AUTH.10` | `modules/authentication-and-authorization.md` | moved |
| `W09.16` | `C:UPLOADS` | `MOD-UPL.01` | `modules/file-uploads.md` | moved |
| `W09.17` | `O` | `CORE-SEC.15` | `core.md` | moved |
| `W09.18` | `O` | `CORE-SEC.16` | `core.md` | moved |
| `W09.19` | `O` | `CORE-SEC.17` | `core.md` | moved |
| `W09.20` | `O` | `CORE-SEC.18` | `core.md` | moved |
| `W09.21` | `O` | `CORE-SEC.19` | `core.md` | moved |
| `W09.22` | `O` | `CORE-SEC.20` | `core.md` | moved |
| `W10.01` | `M` | `CORE-VAL.01` | `core.md` | moved |
| `W10.02` | `M` | `CORE-VAL.02` | `core.md` | moved |
| `W10.03` | `M` | `CORE-VAL.03` | `core.md` | moved |
| `W10.04` | `M` | `CORE-VAL.04` | `core.md` | moved |
| `W10.05` | `M` | `CORE-VAL.05` | `core.md` | moved |
| `W10.06` | `M` | `CORE-VAL.06` | `core.md` | moved |
| `W10.07` | `M` | `CORE-VAL.07` | `core.md` | moved |
| `W10.08` | `M` | `CORE-VAL.08` | `core.md` | moved |
| `W10.09` | `M` | `CORE-VAL.09` | `core.md` | reworded (replaced "normalised sensibly" with "normalised ... allow valid international formats") |
| `W10.10` | `O` | `CORE-VAL.10` | `core.md` | moved |
| `W10.11` | `O` | `CORE-VAL.11` | `core.md` | moved |
| `W10.12` | `O` | `CORE-VAL.12` | `core.md` | moved |
| `W11.01` | `M` | `CORE-REL.01` | `core.md` | moved |
| `W11.02` | `M` | `CORE-REL.02` | `core.md` | moved |
| `W11.03` | `M` | `CORE-REL.03` | `core.md` | moved |
| `W11.04` | `M` | `CORE-REL.04` | `core.md` | moved |
| `W11.05` | `M` | `CORE-REL.05` | `core.md` | moved |
| `W11.06` | `M` | `CORE-REL.06` | `core.md` | moved |
| `W11.07` | `M` | `CORE-REL.07` | `core.md` | moved |
| `W11.08` | `O` | `CORE-REL.08` | `core.md` | moved |
| `W11.09` | `O` | `CORE-REL.09` | `core.md` | moved |
| `W11.10` | `O` | `CORE-REL.10` | `core.md` | moved |
| `W11.11` | `O` | `CORE-REL.11` | `core.md` | moved |
| `W12.01` | `C:INTEGRATIONS` | `MOD-INT.01` | `modules/third-party-integrations.md` | moved |
| `W12.02` | `C:INTEGRATIONS` | `MOD-INT.02` | `modules/third-party-integrations.md` | moved |
| `W12.03` | `C:INTEGRATIONS` | `MOD-INT.03` | `modules/third-party-integrations.md` | moved |
| `W12.04` | `C:INTEGRATIONS` | `MOD-INT.04` | `modules/third-party-integrations.md` | moved |
| `W12.05` | `C:INTEGRATIONS` | `MOD-INT.05` | `modules/third-party-integrations.md` | moved |
| `W12.06` | `C:INTEGRATIONS` | `MOD-INT.06` | `modules/third-party-integrations.md` | moved |
| `W12.07` | `C:INTEGRATIONS` | `MOD-INT.07` | `modules/third-party-integrations.md` | moved |
| `W12.08` | `C:INTEGRATIONS` | `MOD-INT.08` | `modules/third-party-integrations.md` | moved |
| `W12.09` | `C:INTEGRATIONS` | `MOD-INT.09` | `modules/third-party-integrations.md` | moved |
| `W12.10` | `O` | `MOD-INT.11` | `modules/third-party-integrations.md` | moved |
| `W12.11` | `O` | `MOD-INT.12` | `modules/third-party-integrations.md` | moved |
| `W13.01` | `C:PAY` | `MOD-PAY.01` | `modules/payments-and-ecommerce.md` | moved |
| `W13.02` | `C:PAY` | `MOD-PAY.02` | `modules/payments-and-ecommerce.md` | moved |
| `W13.03` | `C:PAY` | `MOD-PAY.03` | `modules/payments-and-ecommerce.md` | moved |
| `W13.04` | `C:PAY` | `MOD-PAY.04` | `modules/payments-and-ecommerce.md` | moved |
| `W13.05` | `C:PAY` | `MOD-PAY.05` | `modules/payments-and-ecommerce.md` | moved |
| `W13.06` | `C:PAY` | `MOD-PAY.06` | `modules/payments-and-ecommerce.md` | moved |
| `W13.07` | `C:PAY` | `MOD-PAY.07` | `modules/payments-and-ecommerce.md` | moved |
| `W13.08` | `C:PAY` | `MOD-PAY.08` | `modules/payments-and-ecommerce.md` | moved |
| `W13.09` | `C:PAY` | `MOD-PAY.09` | `modules/payments-and-ecommerce.md` | moved |
| `W13.10` | `C:PAY` | `MOD-PAY.10` | `modules/payments-and-ecommerce.md` | moved |
| `W13.11` | `C:SHOP` | `MOD-PAY.11` | `modules/payments-and-ecommerce.md` | moved |
| `W13.12` | `C:SHOP` | `MOD-PAY.12` | `modules/payments-and-ecommerce.md` | moved |
| `W13.13` | `C:SHOP` | `MOD-PAY.13` | `modules/payments-and-ecommerce.md` | reworded (replaced "persists sensibly" with "persists across sessions and recalculates totals server-side") |
| `W13.14` | `C:SHOP` | `MOD-PAY.14` | `modules/payments-and-ecommerce.md` | moved |
| `W13.15` | `C:SHOP` | `MOD-PAY.15` | `modules/payments-and-ecommerce.md` | moved |
| `W13.16` | `C:SHOP` | `MOD-PAY.16` | `modules/payments-and-ecommerce.md` | moved |
| `W13.17` | `C:SHOP` | `MOD-PAY.17` | `modules/payments-and-ecommerce.md` | moved |
| `W13.18` | `C:SHOP` | `MOD-PAY.18` | `modules/payments-and-ecommerce.md` | moved |
| `W13.19` | `C:SHOP` | `MOD-PAY.19` | `modules/payments-and-ecommerce.md` | moved |
| `W13.20` | `C:SHOP` | `MOD-PAY.20` | `modules/payments-and-ecommerce.md` | moved |
| `W13.21` | `C:SHOP` | `MOD-PAY.21` | `modules/payments-and-ecommerce.md` | reworded (updated cross-reference from Section 17 to WEB-SEO) |
| `W13.22` | `O` | `MOD-PAY.22` | `modules/payments-and-ecommerce.md` | moved |
| `W13.23` | `O` | `MOD-PAY.23` | `modules/payments-and-ecommerce.md` | moved |
| `W13.24` | `O` | `MOD-PAY.24` | `modules/payments-and-ecommerce.md` | moved |
| `W14.01` | `C:EMAIL` | `MOD-MSG.01` | `modules/email-sms-and-messaging.md` | moved |
| `W14.02` | `C:EMAIL` | `MOD-MSG.02` | `modules/email-sms-and-messaging.md` | moved |
| `W14.03` | `C:EMAIL` | `MOD-MSG.03` | `modules/email-sms-and-messaging.md` | moved |
| `W14.04` | `C:EMAIL` | `MOD-MSG.04` | `modules/email-sms-and-messaging.md` | moved |
| `W14.05` | `C:EMAIL` | `MOD-MSG.05` | `modules/email-sms-and-messaging.md` | moved |
| `W14.06` | `C:EMAIL` | `MOD-MSG.06` | `modules/email-sms-and-messaging.md` | moved |
| `W14.07` | `C:EMAIL` | `MOD-MSG.07` | `modules/email-sms-and-messaging.md` | moved |
| `W14.08` | `C:EMAIL` | `MOD-MSG.09` | `modules/email-sms-and-messaging.md` | moved |
| `W14.09` | `C:EMAIL` | `MOD-MSG.10` | `modules/email-sms-and-messaging.md` | moved |
| `W14.10` | `O` | `MOD-MSG.11` | `modules/email-sms-and-messaging.md` | moved |
| `W14.11` | `O` | `MOD-MSG.12` | `modules/email-sms-and-messaging.md` | moved |
| `W15.01` | `C:MULTILANG` | `MOD-I18N.01` | `modules/languages-and-regions.md` | moved |
| `W15.02` | `C:MULTILANG` | `MOD-I18N.02` | `modules/languages-and-regions.md` | moved |
| `W15.03` | `C:MULTILANG` | `MOD-I18N.03` | `modules/languages-and-regions.md` | moved |
| `W15.04` | `C:MULTILANG` | `MOD-I18N.04` | `modules/languages-and-regions.md` | moved |
| `W15.05` | `C:MULTILANG` | `MOD-I18N.05` | `modules/languages-and-regions.md` | moved |
| `W15.06` | `C:MULTILANG` | `MOD-I18N.06` | `modules/languages-and-regions.md` | moved |
| `W15.07` | `O` | `MOD-I18N.07` | `modules/languages-and-regions.md` | moved |
| `W15.08` | `O` | `MOD-I18N.08` | `modules/languages-and-regions.md` | moved |
| `W16.01` | `C:CMS` | `WEB-CMS.01` | `types/web.md` | moved |
| `W16.02` | `C:CMS` | `WEB-CMS.02` | `types/web.md` | moved |
| `W16.03` | `C:CMS` | `WEB-CMS.03` | `types/web.md` | moved |
| `W16.04` | `C:CMS` | `WEB-CMS.04` | `types/web.md` | moved |
| `W16.05` | `C:CMS` | `WEB-CMS.05` | `types/web.md` | moved |
| `W16.06` | `C:CMS` | `WEB-CMS.06` | `types/web.md` | moved |
| `W16.07` | `C:CMS` | `WEB-CMS.07` | `types/web.md` | moved |
| `W16.08` | `C:CMS` | `WEB-CMS.08` | `types/web.md` | moved |
| `W16.09` | `C:CMS` | `WEB-CMS.09` | `types/web.md` | moved |
| `W16.10` | `C:CMS` | `WEB-CMS.10` | `types/web.md` | moved |
| `W16.11` | `C:CMS` | `WEB-CMS.11` | `types/web.md` | moved |
| `W16.12` | `O` | `WEB-CMS.12` | `types/web.md` | moved |
| `W16.13` | `O` | `WEB-CMS.13` | `types/web.md` | moved |
| `W17.01` | `M` | `WEB-SEO.01` | `types/web.md` | moved |
| `W17.02` | `C:SEO` | `WEB-SEO.02` | `types/web.md` | moved |
| `W17.03` | `C:SEO` | `WEB-SEO.03` | `types/web.md` | moved |
| `W17.04` | `C:SEO` | `WEB-SEO.04` | `types/web.md` | moved |
| `W17.05` | `C:SEO` | `WEB-SEO.05` | `types/web.md` | moved |
| `W17.06` | `C:SEO` | `WEB-SEO.06` | `types/web.md` | moved |
| `W17.07` | `C:SEO` | `WEB-SEO.07` | `types/web.md` | moved |
| `W17.08` | `C:SEO` | `WEB-SEO.08` | `types/web.md` | moved |
| `W17.09` | `C:SEO` | `WEB-SEO.09` | `types/web.md` | moved |
| `W17.10` | `C:SEO` | `WEB-SEO.10` | `types/web.md` | reworded (updated cross-reference from Section 19 to WEB-PRF) |
| `W17.11` | `C:SEO` | `WEB-SEO.11` | `types/web.md` | moved |
| `W17.12` | `C:SEO` | `WEB-SEO.12` | `types/web.md` | moved |
| `W17.13` | `C:SEO` | `WEB-SEO.13` | `types/web.md` | moved |
| `W17.14` | `C:SEO` | `WEB-SEO.14` | `types/web.md` | moved |
| `W17.15` | `C:SEO` | `WEB-SEO.15` | `types/web.md` | moved |
| `W17.16` | `C:MIGRATION` | `WEB-SEO.17` | `types/web.md` | moved |
| `W17.17` | `C:MIGRATION` | `WEB-SEO.18` | `types/web.md` | moved |
| `W17.18` | `C:MULTILANG` | `WEB-SEO.19` | `types/web.md` | moved |
| `W17.19` | `O` | `WEB-SEO.20` | `types/web.md` | moved |
| `W17.20` | `O` | `WEB-SEO.21` | `types/web.md` | moved |
| `W17.21` | `O` | `WEB-SEO.22` | `types/web.md` | moved |
| `W18.01` | `M` | `WEB-ANL.01` | `types/web.md` | moved |
| `W18.02` | `M` | `WEB-ANL.02` | `types/web.md` | moved |
| `W18.03` | `M` | `WEB-ANL.03` | `types/web.md` | moved |
| `W18.04` | `C:PII` | `WEB-ANL.04` | `types/web.md` | moved |
| `W18.05` | `C:PII` | `WEB-ANL.05` | `types/web.md` | moved |
| `W18.06` | `C:PII` | `WEB-ANL.06` | `types/web.md` | moved |
| `W18.07` | `C:PII` | `WEB-ANL.07` | `types/web.md` | moved |
| `W18.08` | `C:PII` | `WEB-ANL.08` | `types/web.md` | moved |
| `W18.09` | `O` | `WEB-ANL.09` | `types/web.md` | reworded (replaced "limited access" with "role-restricted publish access") |
| `W18.10` | `O` | `WEB-ANL.10` | `types/web.md` | moved |
| `W18.11` | `O` | `WEB-ANL.11` | `types/web.md` | moved |
| `W19.01` | `M` | `WEB-PRF.01` | `types/web.md` | moved |
| `W19.02` | `M` | `WEB-PRF.02` | `types/web.md` | moved |
| `W19.03` | `M` | `WEB-PRF.03` | `types/web.md` | moved |
| `W19.04` | `M` | `WEB-PRF.04` | `types/web.md` | moved |
| `W19.05` | `M` | `WEB-PRF.05` | `types/web.md` | moved |
| `W19.06` | `M` | `WEB-PRF.06` | `types/web.md` | moved |
| `W19.07` | `C:SHOP` | `WEB-PRF.07` | `types/web.md` | moved |
| `W19.08` | `O` | `WEB-PRF.08` | `types/web.md` | moved |
| `W19.09` | `O` | `WEB-PRF.09` | `types/web.md` | moved |
| `W19.10` | `O` | `WEB-PRF.10` | `types/web.md` | moved |
| `W19.11` | `O` | `WEB-PRF.11` | `types/web.md` | moved |
| `W20.01` | `M` | `CORE-HST.01` | `core.md` | moved |
| `W20.02` | `M` | `CORE-HST.02` | `core.md` | moved |
| `W20.03` | `M` | `CORE-HST.03` | `core.md` | moved |
| `W20.04` | `M` | `CORE-HST.04` | `core.md` | moved |
| `W20.05` | `M` | `CORE-HST.05` | `core.md` | moved |
| `W20.06` | `M` | `CORE-HST.06` | `core.md` | moved |
| `W20.07` | `M` | `CORE-HST.07` | `core.md` | moved |
| `W20.08` | `M` | `CORE-HST.08` | `core.md` | moved |
| `W20.09` | `M` | `CORE-HST.09` | `core.md` | moved |
| `W20.10` | `C:MIGRATION` | `CORE-HST.10` | `core.md` | moved |
| `W20.11` | `O` | `CORE-HST.11` | `core.md` | moved |
| `W20.12` | `O` | `CORE-HST.12` | `core.md` | moved |
| `W20.13` | `O` | `CORE-HST.13` | `core.md` | moved |
| `W21.01` | `M` | `CORE-ENV.01` | `core.md` | moved |
| `W21.02` | `M` | `CORE-ENV.02` | `core.md` | moved |
| `W21.03` | `M` | `CORE-ENV.03` | `core.md` | moved |
| `W21.04` | `M` | `CORE-ENV.04` | `core.md` | moved |
| `W21.05` | `M` | `CORE-ENV.05` | `core.md` | moved |
| `W21.06` | `M` | `CORE-ENV.06` | `core.md` | moved |
| `W21.07` | `M` | `CORE-ENV.07` | `core.md` | moved |
| `W21.08` | `M` | `CORE-ENV.08` | `core.md` | moved |
| `W21.09` | `M` | `CORE-ENV.09` | `core.md` | moved |
| `W21.10` | `M` | `CORE-ENV.10` | `core.md` | moved |
| `W21.11` | `M` | `CORE-ENV.11` | `core.md` | moved |
| `W21.12` | `O` | `CORE-ENV.12` | `core.md` | moved |
| `W21.13` | `O` | `CORE-ENV.13` | `core.md` | moved |
| `W21.14` | `O` | `CORE-ENV.14` | `core.md` | moved |
| `W21.15` | `O` | `CORE-ENV.15` | `core.md` | moved |
| `W21.16` | `O` | `CORE-ENV.16` | `core.md` | moved |
| `W22.01` | `M` | `CORE-TST.01` | `core.md` | moved |
| `W22.02` | `M` | `CORE-TST.02` | `core.md` | moved |
| `W22.03` | `M` | `CORE-TST.03` | `core.md` | moved |
| `W22.04` | `M` | `CORE-TST.04` | `core.md` | moved |
| `W22.05` | `M` | `CORE-TST.05` | `core.md` | moved |
| `W22.06` | `M` | `CORE-TST.06` | `core.md` | moved |
| `W22.07` | `M` | `CORE-TST.07` | `core.md` | reworded (updated cross-reference from Section 9 to CORE-SEC) |
| `W22.08` | `M` | `CORE-TST.08` | `core.md` | moved |
| `W22.09` | `M` | `CORE-TST.09` | `core.md` | moved |
| `W22.10` | `M` | `CORE-TST.10` | `core.md` | moved |
| `W22.11` | `C:EMAIL` | `MOD-MSG.08` | `modules/email-sms-and-messaging.md` | moved |
| `W22.12` | `C:PAY` | `MOD-PAY.06` | `modules/payments-and-ecommerce.md` | merged into MOD-PAY.06 (redundant cross-reference to Section 13 payment testing) |
| `W22.13` | `C:ACCOUNTS` | `MOD-AUTH.11` | `modules/authentication-and-authorization.md` | moved |
| `W22.14` | `C:MIGRATION` | `CORE-TST.11` | `core.md` | moved |
| `W22.15` | `C:MULTITENANT` | `MOD-MTN.03` | `modules/multi-tenancy.md` | moved |
| `W22.16` | `O` | `CORE-TST.12` | `core.md` | moved |
| `W22.17` | `O` | `CORE-TST.13` | `core.md` | moved |
| `W22.18` | `O` | `CORE-TST.14` | `core.md` | moved |
| `W22.19` | `O` | `CORE-TST.15` | `core.md` | moved |
| `W22.20` | `O` | `CORE-TST.16` | `core.md` | moved |
| `W22.21` | `O` | `CORE-TST.17` | `core.md` | moved |
| `W22.22` | `O` | `CORE-TST.18` | `core.md` | moved |
| `W23.01` | `M` | `CORE-UAT.01` | `core.md` | moved |
| `W23.02` | `M` | `CORE-UAT.02` | `core.md` | moved |
| `W23.03` | `M` | `CORE-UAT.03` | `core.md` | moved |
| `W23.04` | `M` | `CORE-UAT.04` | `core.md` | moved |
| `W23.05` | `M` | `CORE-UAT.05` | `core.md` | moved |
| `W23.06` | `M` | `CORE-UAT.06` | `core.md` | moved |
| `W23.07` | `O` | `CORE-UAT.07` | `core.md` | moved |
| `W23.08` | `O` | `CORE-UAT.08` | `core.md` | moved |
| `W24.01` | `M` | `CORE-RLS.01` | `core.md` | moved |
| `W24.02` | `M` | `CORE-RLS.02` | `core.md` | moved |
| `W24.03` | `M` | `CORE-RLS.03` | `core.md` | moved |
| `W24.04` | `M` | `CORE-RLS.04` | `core.md` | moved |
| `W24.05` | `M` | `CORE-RLS.05` | `core.md` | moved |
| `W24.06` | `M` | `CORE-RLS.06` | `core.md` | moved |
| `W24.07` | `M` | `CORE-RLS.07` | `core.md` | moved |
| `W24.08` | `M` | `CORE-RLS.08` | `core.md` | moved |
| `W24.09` | `M` | `CORE-RLS.09` | `core.md` | moved |
| `W24.10` | `M` | `CORE-RLS.10` | `core.md` | moved |
| `W24.11` | `C:SEO` | `WEB-SEO.16` | `types/web.md` | moved & reworded (clarified "at release") |
| `W24.12` | `C:MIGRATION` | `CORE-RLS.11` | `core.md` | moved |
| `W24.13` | `O` | `CORE-RLS.12` | `core.md` | moved |
| `W24.14` | `O` | `CORE-RLS.13` | `core.md` | moved |
| `W24.15` | `O` | `CORE-RLS.14` | `core.md` | moved |
| `W24.16` | `O` | `CORE-RLS.15` | `core.md` | moved |
| `W25.01` | `M` | `CORE-OPS.01` | `core.md` | moved |
| `W25.02` | `M` | `CORE-OPS.02` | `core.md` | moved |
| `W25.03` | `M` | `CORE-OPS.03` | `core.md` | moved |
| `W25.04` | `M` | `CORE-OPS.04` | `core.md` | moved |
| `W25.05` | `M` | `CORE-OPS.05` | `core.md` | moved |
| `W25.06` | `M` | `CORE-OPS.06` | `core.md` | moved |
| `W25.07` | `M` | `CORE-OPS.07` | `core.md` | moved |
| `W25.08` | `M` | `CORE-OPS.08` | `core.md` | moved |
| `W25.09` | `C:INTEGRATIONS` | `MOD-INT.10` | `modules/third-party-integrations.md` | moved |
| `W25.10` | `O` | `CORE-OPS.09` | `core.md` | moved |
| `W25.11` | `O` | `CORE-OPS.10` | `core.md` | moved |
| `W25.12` | `O` | `CORE-OPS.11` | `core.md` | moved |
| `W25.13` | `O` | `CORE-OPS.12` | `core.md` | reworded (aligned with 11-operation-maintenance billable SOW add-on rule) |
| `W26.01` | `M` | `CORE-DOC.01` | `core.md` | moved |
| `W26.02` | `M` | `CORE-DOC.02` | `core.md` | moved |
| `W26.03` | `M` | `CORE-DOC.03` | `core.md` | moved |
| `W26.04` | `M` | `CORE-DOC.04` | `core.md` | moved |
| `W26.05` | `M` | `CORE-DOC.05` | `core.md` | moved |
| `W26.06` | `M` | `CORE-DOC.06` | `core.md` | moved |
| `W26.07` | `M` | `CORE-DOC.07` | `core.md` | moved |
| `W26.08` | `M` | `CORE-DOC.08` | `core.md` | moved |
| `W26.09` | `M` | `CORE-DOC.09` | `core.md` | moved |
| `W26.10` | `M` | `CORE-DOC.10` | `core.md` | moved |
| `W26.11` | `M` | `CORE-DOC.11` | `core.md` | moved |
| `W26.12` | `M` | `CORE-DOC.12` | `core.md` | moved |
| `W26.13` | `C:PUBLICAPI` | `MOD-API.13` | `modules/backend-and-apis.md` | merged into MOD-API.13 (redundant with C:PUBLICAPI API documentation) |
| `W26.14` | `C:DB` | `MOD-DB.14` | `modules/database-and-data.md` | moved |
| `W26.15` | `O` | `CORE-DOC.13` | `core.md` | moved |
| `W26.16` | `O` | `CORE-DOC.14` | `core.md` | moved |
| `W26.17` | `O` | `CORE-DOC.15` | `core.md` | moved |
| `W26.18` | `O` | `CORE-DOC.16` | `core.md` | moved |
| `W27.01` | `M` | `CORE-MNT.01` | `core.md` | moved |
| `W27.02` | `M` | `CORE-MNT.02` | `core.md` | reworded (replaced "Regular" with "on a defined cadence") |
| `W27.03` | `M` | `CORE-MNT.03` | `core.md` | reworded (clarified "on an agreed schedule") |
| `W27.04` | `M` | `CORE-MNT.04` | `core.md` | moved |
| `W27.05` | `M` | `CORE-MNT.05` | `core.md` | reworded (replaced "periodically" with "on a defined cadence") |
| `W27.06` | `M` | `CORE-MNT.06` | `core.md` | moved |
| `W27.07` | `C:PII` | `CORE-MNT.07` | `core.md` | moved |
| `W27.08` | `O` | `CORE-MNT.08` | `core.md` | moved |
| `W27.09` | `O` | `CORE-MNT.09` | `core.md` | moved |
| `W27.10` | `O` | `CORE-MNT.10` | `core.md` | moved |
| `W28.01` | `C:AI` | `MOD-AI.01` | `modules/ai-features.md` | moved |
| `W28.02` | `C:AI` | `MOD-AI.02` | `modules/ai-features.md` | moved |
| `W28.03` | `C:AI` | `MOD-AI.03` | `modules/ai-features.md` | moved |
| `W28.04` | `C:AI` | `MOD-AI.04` | `modules/ai-features.md` | moved |
| `W28.05` | `C:AI` | `MOD-AI.05` | `modules/ai-features.md` | moved |
| `W28.06` | `C:AI` | `MOD-AI.06` | `modules/ai-features.md` | moved |
| `W28.07` | `C:AI` | `MOD-AI.07` | `modules/ai-features.md` | moved |
| `W28.08` | `C:AI` | `MOD-AI.08` | `modules/ai-features.md` | moved |
| `W28.09` | `C:AI` | `MOD-AI.09` | `modules/ai-features.md` | moved |
| `W28.10` | `C:AI` | `MOD-AI.10` | `modules/ai-features.md` | moved |
| `W28.11` | `C:AI` | `MOD-AI.11` | `modules/ai-features.md` | moved |
| `W28.12` | `O` | `MOD-AI.12` | `modules/ai-features.md` | moved |
| `W28.13` | `O` | `MOD-AI.13` | `modules/ai-features.md` | moved |
| `W28.14` | `O` | `MOD-AI.14` | `modules/ai-features.md` | moved |
| `W28.15` | `O` | `MOD-AI.15` | `modules/ai-features.md` | moved |
| `W29.01` | `M` | `CORE-AID.01` | `core.md` | moved |
| `W29.02` | `M` | `CORE-AID.02` | `core.md` | moved |
| `W29.03` | `M` | `CORE-AID.03` | `core.md` | moved |
| `W29.04` | `M` | `CORE-AID.04` | `core.md` | moved |
| `W29.05` | `O` | `CORE-AID.05` | `core.md` | moved |
| `W29.06` | `O` | `CORE-AID.06` | `core.md` | moved |
