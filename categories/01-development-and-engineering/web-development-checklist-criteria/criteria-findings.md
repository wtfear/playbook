---
title: "Checklist Criteria Findings Log"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../web-development-checklist.md"
  - "../coverage-gap-register.md"
  - "../open-questions.md"
---

# Checklist Criteria Findings Log

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** This log records ambiguities, overlaps, tag questions, repo conflicts, and coverage gaps discovered while writing background criteria for `web-development-checklist.md`. No checklist items were altered to fix these findings.

---

## 1. Ambiguous or NOT YET CHECKABLE Items
- None in Sections 1, 7, or 9 required a `NOT YET CHECKABLE` verdict; however, **`W01.13`** (priorities set) and **`W09.10`** (default credentials/debug mode removed) lack explicit backing in the repo standards and rely on project-level conventions.

## 2. Duplicate or Overlapping Items
- **`W07.11`** (*Automated backups on, and a restore tested at least once before launch*) overlaps with **`W25.03`** (*Backups automated, stored separately from the live system, and restore proven by a test*) and **`W27.03`** (*Backups and restores verified on a schedule*).
- **`W07.14`** (*Personal and sensitive fields identified; only necessary data collected*) overlaps with **`W01.07`** (*Data to be collected or stored listed, with its sensitivity*) and **`W09.13`** (*Personal data minimised and protected in transit and at rest*).
- **`W09.01`** (*Whole site served over HTTPS; HTTP redirects to HTTPS*) overlaps with **`W20.05`** (*HTTP to HTTPS redirect and one canonical host*).
- **`W09.07`** (*Secrets kept out of the repository and client code; any leaked secret rotated*) overlaps with **`W05.06`** (*No secrets, private keys, or internal URLs in client-side code*) and **`W21.04`** (*Secrets held in environment variables or a secret manager; .env files and keys never committed*).
- **`W09.08`** (*Dependencies scanned for known vulnerabilities; critical ones fixed before launch*) overlaps with **`W27.02`** (*Regular security and dependency updates scheduled*).
- **`W09.14`** (*Basic security testing done before launch*) overlaps with **`W22.07`** (*Basic security checks run (see Section 9)*).

## 3. Questionable M / C / O Tags
- **`W09.12`** (*Server-side request forgery (SSRF) considered wherever the server fetches user-supplied URLs*): Tagged `M`, yet the item text itself is conditional ("wherever the server fetches user-supplied URLs"); simple brochure sites never fetch URLs, so engineers will frequently mark it N/A.
- **`W09.03`** (*Database queries parameterised*): Tagged `M`, even though the checklist has a dedicated `DB` flag in Section 7; static brochure sites without a database must mark it N/A.
- **`W07.16`** (*Deleting or exporting a user's data is possible...*): Tagged `C:ACCOUNTS`, though an app without user login accounts can still collect `PII` via forms (e.g. newsletter/lead forms) that also require deletion/export under GDPR/DPDP.

## 4. Bundled Items (Multiple Checks in One)
- **`W01.05`**: Bundles 7 distinct non-functional domains (performance, security, accessibility, browser/device support, availability, SEO, languages) into one checkbox.
- **`W09.05`**: Bundles 4 distinct HTTP headers (CSP, `X-Content-Type-Options`, clickjacking protection, `Referrer-Policy`) into one checkbox.
- **`W09.09`**: Bundles server/DB/admin access restriction with closing unused accounts, ports, and services.
- **`W09.10`**: Bundles 4 distinct pre-launch hygiene checks (default credentials, sample data, debug mode, test endpoints).
- **`W09.16`**: Bundles 4 distinct upload controls (type/size limits, server content check, private/non-web-root storage, non-execution).

## 5. Missing Topics in Checklist (Pilot Sections)
- **Section 1:** Missing an explicit check for **client-side staging/hosting budget approval** before provisioning paid cloud tiers (currently sits in Section 2 `W02.06`, after requirements).
- **Section 7:** Missing explicit mention of **full-text search indexing** vs. relational/vector choice (tracked in `coverage-gap-register.md` GAP-13).
- **Section 9:** Missing explicit mention of **CORS restriction** in Section 9 (it appears in Section 6 `W06.11` instead) and **autonomous LLM/agent tool permission boundaries** (covered in Section 28 `W28.04`, but relevant to general security review).

## 6. Repo Conflicts Observed
- **Pre-Launch vs. Ongoing Backup Restore Drills (`W07.11` vs. `04-engineering-standards/data-databases-and-test-data.md` vs. `03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md`):**
  - `data-databases-and-test-data.md` (Section 5, line 61) still lists *"Quarterly backup restore drill completed and logged with RTO/RPO metrics"* as evidence, whereas `11-operation-maintenance-and-technical-closure.md` (Section 5, line 70) was updated to make quarterly sandbox DR drills an **optional, billable client add-on**. Checklist `W07.11` requires at least one restore test *before launch*, which aligns with lean practice, while ongoing quarterly drills remain contradictory across standards.
- **OWASP Top 10 Edition (`04-engineering-standards/security-and-privacy-engineering.md` vs. OWASP Top 10:2025):**
  - Checklist `W09.02` references *"current OWASP Top 10 risk categories"*. OWASP Top 10:2025 merged SSRF (`W09.12`) into A01 Broken Access Control; the repo standards do not yet reflect the 2025 taxonomy update.

## 7. GAP Items (Repo Is Silent — Pilot Sections)
- **`W01.13`**: Prioritization method (must/should/could) — `GAP: repo is silent` (`UNVERIFIED`).
- **`W01.20`**: Competitor or reference site review — `GAP: repo is silent` (`UNVERIFIED`).
- **`W01.21`**: Pre-launch baseline metrics — `GAP: repo is silent` (`UNVERIFIED`).
- **`W07.03`**: Storing money in integer minor units or fixed-point decimals (no floating point) — `GAP: repo is silent` (`REPO` only has an `amount_cents` example in `foundation-document-template.md`, no explicit rule in `data-databases-and-test-data.md`).
- **`W07.06`**: Wrapping multi-step changes in ACID transactions — `GAP: repo is silent` (`UNVERIFIED`).
- **`W07.10`**: Database not reachable from public internet — `GAP: repo is silent` (`UNVERIFIED`).
- **`W07.19`**: Soft delete vs. hard delete decision per table — `GAP: repo is silent` (`UNVERIFIED`).
- **`W07.20`**: Audit trail for sensitive changes — `GAP: repo is silent` (`UNVERIFIED`).
- **`W07.21`**: Extra encryption for sensitive columns — `GAP: repo is silent` (general crypto baseline exists, column-level encryption does not).
- **`W09.02`**: Current OWASP Top 10:2025 mapping — `EXTERNAL` (repo references OWASP Top 10 generally, without 2025 edition details).
- **`W09.10`**: Removing default credentials, sample data, debug mode, test endpoints — `GAP: repo is silent` (`UNVERIFIED`).
- **`W09.12`**: SSRF protections for user-supplied URLs — `GAP: repo is silent` (`EXTERNAL` verified via OWASP SSRF Prevention Cheat Sheet).
- **`W09.15`**: CSRF protection on cookie-based state-changing requests — `GAP: repo is silent` (`EXTERNAL` verified via OWASP CSRF Prevention Cheat Sheet).
- **`W09.18`**: WAF / CDN / bot protection on public forms — `GAP: repo is silent` (`UNVERIFIED`; GAP-11 pending).
- **`W09.20`**: `security.txt` vulnerability reporting contact — `GAP: repo is silent` (`UNVERIFIED`).
- **`W09.21`**: Subresource Integrity (SRI) for third-party scripts — `GAP: repo is silent` (`UNVERIFIED`).
