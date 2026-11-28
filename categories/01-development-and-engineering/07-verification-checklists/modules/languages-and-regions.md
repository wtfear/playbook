---
title: "Module: Languages, Regions and Currency (MOD-I18N)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../coverage-gap-register.md"
---

# Module: Languages, Regions and Currency (`MOD-I18N`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `MULTILANG` flag is active.

## Languages, Regions and Currency

Verifies externalized copy, UTF-8 encoding, locale formatting, language switching/fallbacks, translation workflows, and Finance-approved currency rounding rules. Prevents garbled character encoding, hardcoded untranslatable strings, and multi-currency rounding disputes.

**Source playbooks:** [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 3, "Foreign Clients & Localizations"); `GAP: repo is silent` on i18n routing/translation workflows (logged in [`coverage-gap-register.md`](../../coverage-gap-register.md) GAP-24).

- [ ] **C:MULTILANG** `MOD-I18N.01` Text kept out of the code so it can be translated; layout tolerates longer text - [criteria](../criteria/mod-i18n.md#mod-i18n01)
- [ ] **C:MULTILANG** `MOD-I18N.02` UTF-8 used throughout (pages, database, emails) - [criteria](../criteria/mod-i18n.md#mod-i18n02)
- [ ] **C:MULTILANG** `MOD-I18N.03` Dates, numbers, and currency formatted per locale; time zones handled correctly - [criteria](../criteria/mod-i18n.md#mod-i18n03)
- [ ] **C:MULTILANG** `MOD-I18N.04` Language switcher and a fallback when a translation is missing - [criteria](../criteria/mod-i18n.md#mod-i18n04)
- [ ] **C:MULTILANG** `MOD-I18N.05` Translation workflow agreed: who provides and reviews translations - [criteria](../criteria/mod-i18n.md#mod-i18n05)
- [ ] **C:MULTILANG** `MOD-I18N.06` Currency conversion and rounding rules agreed with the client (Finance decides the rules) - [criteria](../criteria/mod-i18n.md#mod-i18n06)
- [ ] **O** `MOD-I18N.07` Right-to-left layout support - [criteria](../criteria/mod-i18n.md#mod-i18n07)
- [ ] **O** `MOD-I18N.08` Region-specific content, pricing, or legal pages - [criteria](../criteria/mod-i18n.md#mod-i18n08)
