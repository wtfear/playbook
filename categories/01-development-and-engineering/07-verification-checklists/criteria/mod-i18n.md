---
title: "Criteria: Languages, Regions and Currency Module (MOD-I18N)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/languages-and-regions.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../coverage-gap-register.md"
---

# Criteria: Languages, Regions and Currency (`MOD-I18N`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-I18N.01`–`MOD-I18N.08`. Not approved agency policy until marked `status: approved`.

---

### MOD-I18N.01 - Text kept out of the code so it can be translated; layout tolerates longer text
- **Tag:** C:MULTILANG — Prevents hardcoded UI strings from breaking translations and avoids text clipping in longer languages (e.g., German).
- **Satisfied when:** UI/email copy loads from locale resource files (zero hardcoded user-facing strings in components) and key layouts pass visual QA with expanded-length test strings without overflow/truncation.
- **Evidence:** Locale resource files + expanded-string layout QA check.
- **Basis:** `categories/01-development-and-engineering/coverage-gap-register.md` (GAP-24) & W3C i18n guidance (`external`). Confidence: `MEDIUM`.

### MOD-I18N.02 - UTF-8 used throughout (pages, database, emails)
- **Tag:** C:MULTILANG — Prevents mojibake/garbled characters across non-ASCII scripts, diacritics, and currency symbols.
- **Satisfied when:** HTML `<meta charset="utf-8">`, HTTP `Content-Type` headers, DB character encoding (`UTF8` / `utf8mb4`), and email MIME headers all specify UTF-8, verified with non-ASCII test strings.
- **Evidence:** DB/HTML/email encoding config + non-ASCII round-trip test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3, "Foreign Clients & Localizations"). Confidence: `HIGH`.

### MOD-I18N.03 - Dates, numbers, and currency formatted per locale; time zones handled correctly
- **Tag:** C:MULTILANG — Prevents `MM/DD` vs `DD/MM` confusion and off-by-one-day timezone bugs.
- **Satisfied when:** Backend stores and exchanges timestamps in UTC ISO 8601, and UI formats dates, numbers, and currencies using `Intl`/locale formatters in the user's or site's configured timezone/locale.
- **Evidence:** API UTC timestamp check + locale formatting unit/UI tests.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3, ISO 8601 UTC). Confidence: `HIGH`.

### MOD-I18N.04 - Language switcher and a fallback when a translation is missing
- **Tag:** C:MULTILANG — Prevents blank UI labels or broken keys (`nav.home_title`) when a translation key is missing.
- **Satisfied when:** Users can switch active locale cleanly, and missing translation keys fall back deterministically to the default language rather than rendering raw key identifiers.
- **Evidence:** Language-switcher E2E test + missing-key fallback unit test.
- **Basis:** `categories/01-development-and-engineering/coverage-gap-register.md` (GAP-24). Confidence: `MEDIUM`.

### MOD-I18N.05 - Translation workflow agreed: who provides and reviews translations
- **Tag:** C:MULTILANG — Prevents launch delays from unreviewed machine translations or missing copy ownership.
- **Satisfied when:** Project scope documents who supplies source copy, who translates/reviews each locale, and how updated translation files are imported into the repo/CMS.
- **Evidence:** Written translation-workflow note in project brief/README.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `MEDIUM`.

### MOD-I18N.06 - Currency conversion and rounding rules agreed with the client (Finance decides the rules)
- **Tag:** C:MULTILANG — Prevents invoice/checkout penny mismatches across multi-currency pricing.
- **Satisfied when:** Finance/client-approved rules specify exchange-rate source, display vs. settlement currency, and rounding mode, verified by currency calculation tests.
- **Evidence:** Written Finance/client currency rule sign-off + unit test pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3) & Finance boundary. Confidence: `HIGH`.

### MOD-I18N.07 - Right-to-left layout support
- **Tag:** O — Ensures Arabic, Hebrew, and other RTL languages mirror layout, icons, and alignment cleanly.
- **Satisfied when:** `dir="rtl"` switches layout via CSS logical properties (`margin-inline`, `text-align: start`) and passes visual QA on RTL locales (`CORE-TQLT.08`).
- **Evidence:** RTL locale screenshot/QA check.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-04-quality-attributes.md` (`CORE-TQLT.08`). Confidence: `HIGH`.

### MOD-I18N.08 - Region-specific content, pricing, or legal pages
- **Tag:** O — Supports regional tax rules, local pricing, or jurisdiction-specific privacy/terms pages.
- **Satisfied when:** Regional routing/selectors display the Legal/client-approved local pricing, currency, and privacy/terms pages per target region.
- **Evidence:** Regional QA walkthrough against client region matrix.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `MEDIUM`.
