---
title: "i18n and Localization"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# i18n and Localization

## 1. Purpose & Scope
Support multi-language or multi-region audiences cleanly without hardcoded strings or broken layouts.

## 2. Roles & Handoffs
Frontend/Backend Developers externalize strings and formatting; Client provides/approves translations.

## 3. When It Applies
Multi-language or multi-region sites and apps.

## 4. Core Standards & Rules
- Externalize all UI copy, validation errors, and email templates into locale files/CMS.
- Use `Intl` / locale-aware formatters for dates, numbers, and currencies.
- Include `hreflang` and localized metadata for multi-locale SEO.

## 5. Practical Steps
1. Define locale routing strategy (`/en/`, `/de/`, or domain) in architecture.
2. Test long translated strings and RTL layout if applicable.

## 6. Verification Criteria
- [ ] Zero hardcoded user-facing strings in components for localized flows.
- [ ] `hreflang` and `lang` attribute match active locale.

## 7. Evidence & Artifacts
- Locale key coverage check and staging screenshots across locales.

## 8. Common Pitfalls & Open Questions
- Translating UI copy while leaving validation errors or transactional emails in English.

## Verification Checkbook (`WEB-I18` — 10 items)

- [ ] **C:MULTILANG** `WEB-I18.01` Text kept out of code; layout tolerates longer text. *Verify:* pseudo-translation test.
- [ ] **C:MULTILANG** `WEB-I18.02` UTF-8 throughout pages, database, emails. *Verify:* special-character test.
- [ ] **C:MULTILANG** `WEB-I18.03` Dates, numbers, currency by locale; time zones handled. *Verify:* locale test.
- [ ] **C:MULTILANG** `WEB-I18.04` Currency rounding and conversion rules agreed (Finance decides). *Verify:* note.
- [ ] **C:MULTILANG** `WEB-I18.05` Translation workflow and fallback for missing text. *Verify:* process note.
- [ ] **C:CMS** `WEB-I18.06` CMS choice recorded; editor roles and permissions defined. *Verify:* role list.
- [ ] **C:CMS** `WEB-I18.07` Draft and preview workflow tested; content in the backup plan. *Verify:* test and backup list.
- [ ] **C:CMS** `WEB-I18.08` Plugin, theme, and extension list minimal; update policy defined. *Verify:* inventory and policy.
- [ ] **C:CMS** `WEB-I18.09` Content migration verified (counts, links, images) and content freeze set. *Verify:* migration report.
- [ ] **C:CMS** `WEB-I18.10` Admin guide and training delivered. *Verify:* guide and session record.
