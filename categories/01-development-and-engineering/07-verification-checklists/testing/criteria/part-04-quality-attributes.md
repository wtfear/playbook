---
title: "Criteria: Part 4 — Quality Attributes (CORE-TQLT)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/performance-and-capacity.md"
  - "../../../04-engineering-standards/ux-ui-and-accessibility.md"
  - "../../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../../04-engineering-standards/observability-and-operational-readiness.md"
  - "../../../../../research/rn-01-iso-25010-software-quality.md"
---

# Criteria: Part 4 — Quality Attributes (`CORE-TQLT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TQLT.01`–`CORE-TQLT.11` (aligned to **ISO/IEC 25010:2023**). Not approved agency policy until marked `status: approved`.

---

### CORE-TQLT.01 - Performance measured against agreed project budgets (Core Web Vitals, API latency, or mobile startup; load/stress/endurance where scoped)
- **Tag:** M — Prevents slow pages, N+1 query collapses, and memory leaks under real user load.
- **Why required:** Single-user dev environments hide slow database queries, oversized bundles, and concurrency bottlenecks until production launch (`performance-and-capacity.md` Sec 2).
- **Satisfied when:** Performance measurements (Lighthouse/CrUX Core Web Vitals for web, API load test p95/p99 latency for backend/SaaS, or startup/memory profile for mobile) are recorded against the agreed project budget on staging.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** web.dev Core Web Vitals (`LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at 75th percentile; `https://web.dev/articles/vitals`, Google, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Target concurrency, latency budgets, and whether stress/spike/endurance tests are in scope (Client with Development).
- **N/A when:** Internal low-traffic scripts with zero latency or concurrency requirements.
- **See also:** Connects to `testing-reference.md` Sec 2.2.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `REPO`.

### CORE-TQLT.02 - Browser, OS, and device compatibility tested across the agreed support matrix
- **Tag:** C:WEB — Prevents layout breakage and browser-specific JS/CSS bugs for real users.
- **Why required:** Users access apps on varied browsers, iOS/Android versions, and small viewports that differ from developer workstations (`web-applications-and-websites.md` Sec 2).
- **Satisfied when:** Core user flows and responsive layouts are verified across every browser, OS version, and viewport in the agreed project support matrix (including at least one real mobile device), with screenshots/results logged.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISO/IEC 25010:2023 Compatibility (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Supported browser/OS/device list (Development with Client).
- **N/A when:** `WEB` (and `MOBILE`/`DESKTOP`) flags are off (headless backend/CLI/automation).
- **See also:** Connects to `02-service-specialties/web-applications-and-websites.md` (Sec 2).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/web-applications-and-websites.md` (Sec 2). Confidence: `REPO`.

### CORE-TQLT.03 - Accessibility verified with automated scans plus keyboard and screen-reader walkthroughs (Legal decides jurisdictional obligations)
- **Tag:** C:WEB — Removes barriers for keyboard-only and assistive-technology users and supports contractual/legal accessibility compliance.
- **Why required:** Automated scans alone catch only a fraction of barriers; keyboard traps, missing focus indicators, and broken screen-reader labels require manual walkthroughs (`ux-ui-and-accessibility.md` Sec 2; `W3C WCAG-EM`).
- **Satisfied when:** Representative pages/flows (WCAG-EM structured + random sample) pass automated axe/Lighthouse checks with zero critical errors AND pass a manual keyboard-only + screen-reader walkthrough against the agreed WCAG 2.2 level.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** W3C WCAG 2.2 (`https://www.w3.org/TR/WCAG22/`, W3C) & WCAG-EM (`https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/`, W3C, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Legal accessibility obligation and target WCAG conformance level (Legal and Client).
- **N/A when:** Headless APIs/automations with zero user interface.
- **See also:** Connects to `CORE-TSTA.06`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ux-ui-and-accessibility.md` (Sec 2). Confidence: `REPO`.

### CORE-TQLT.04 - Backup restoration tested against an isolated instance with data integrity verified before launch
- **Tag:** C:DB — Proves backups can actually be restored cleanly before relying on them in a production incident.
- **Why required:** Misconfigured backup scripts, missing encryption keys, or corrupt dumps often remain undetected until an outage occurs (`backup-recovery-and-incident-engineering.md` Sec 2).
- **Satisfied when:** An automated backup is restored onto an isolated test/staging database instance, row counts/schema integrity are verified, and the restore duration and result are recorded in the release log.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** ISO/IEC 25010:2023 Reliability (*Recoverability*) (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** RTO/RPO targets and whether recurring post-launch DR drills are contracted (`11-operation-maintenance-and-technical-closure.md` Sec 5, Project Delivery and Client).
- **N/A when:** `DB` flag is off (stateless app with zero persistent database).
- **See also:** Resolves matrix/checklist restore consistency (`data-databases-and-test-data.md` Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2); `data-databases-and-test-data.md`. Confidence: `REPO`.

### CORE-TQLT.05 - Role-by-role authorization matrix tested negatively for horizontal and vertical privilege escalation (IDOR)
- **Tag:** C:ACCOUNTS — Prevents Broken Access Control (`OWASP A01:2025`), the top web/API vulnerability class.
- **Why required:** Missing server-side ownership or role checks let authenticated users read or modify other users' or admin records by changing an ID (`security-and-privacy-engineering.md` Sec 2; `OWASP WSTG-ATHZ`).
- **Satisfied when:** Automated negative tests verify every protected endpoint across all roles (anonymous, standard user A accessing user B's ID, standard user accessing admin route) returns `401` or `403`.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** OWASP WSTG v4.2 `WSTG-ATHZ` (`https://owasp.org/www-project-web-security-testing-guide/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Role and permission matrix per application (Development with Client).
- **N/A when:** `ACCOUNTS` flag is off (public site with zero authenticated roles or private user records).
- **See also:** Connects to `CORE-TDOM.02` (multi-tenant isolation).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `api-and-integration-engineering.md`. Confidence: `REPO`.

### CORE-TQLT.06 - Dynamic security testing (DAST), fuzzing, or independent penetration test completed for high-risk/regulated builds
- **Tag:** O — Uncovers runtime configuration, header, session, and injection flaws that static code scans miss (`NIST SSDF PW.8`).
- **Why worth doing:** Runtime attack testing validates deployed infrastructure, WAF/headers, and complex multi-step auth flows together.
- **Do it when:** High-risk SaaS, fintech/healthcare (`REGULATED`), or enterprise contracts requiring third-party assurance.
- **Satisfied when:** DAST/fuzzing or an independent penetration test report is delivered and all Critical/High findings are remediated or formally waived.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **See also:** `CORE-TSTA.03` (static security scans) and `project-risk-and-tailoring.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); NIST SP 800-218 SSDF `PW.8`. Confidence: `REPO`.

### CORE-TQLT.07 - Privacy controls verified end to end: consent blocks unapproved trackers, export/deletion execute, and logs hold zero PII
- **Tag:** C:PII — Proves technical privacy implementations actually match Legal's privacy policy and consent rules.
- **Why required:** Consent banners that still fire ad pixels before opt-in, broken deletion flows, or PII in server logs create direct regulatory exposure (`security-and-privacy-engineering.md` Sec 2).
- **Satisfied when:** Browser network inspection confirms non-essential trackers stay blocked until consent, user export/deletion flows execute completely on staging, and log/telemetry grep confirms zero raw PII or tokens.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** OWASP MASVS-PRIVACY (`https://mas.owasp.org/MASVS/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Applicable privacy regime, consent rules, and retention windows (Legal and Client).
- **N/A when:** `PII` flag is off.
- **See also:** Connects to `CORE-TDAT.01`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `02-service-specialties/web-applications-and-websites.md` (Sec 4). Confidence: `REPO`.

### CORE-TQLT.08 - Localization verified across supported languages, RTL layouts (if scoped), time zones, and currencies
- **Tag:** C:MULTILANG — Prevents broken layouts, untranslated keys, and wrong time-zone/currency displays for regional users.
- **Why required:** Longer translated strings overflow buttons, missing RTL mirroring breaks Arabic/Hebrew UIs, and local-timezone assumptions shift scheduled dates (`testing-reference.md` Sec 2.9).
- **Satisfied when:** Every supported locale renders with zero raw translation keys or clipped text, RTL layouts mirror cleanly if enabled, and UTC-stored timestamps display accurately in target time zones.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISO/IEC 25010:2023 Interaction Capability / Compatibility (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Supported locales, currencies, and RTL requirement (Client and Marketing).
- **N/A when:** `MULTILANG` flag is off.
- **See also:** Connects to `CORE-TDES.03` (DST/time boundaries).
- **Basis:** `GAP: repo is silent` on RTL/localization testing mechanics; `data-databases-and-test-data.md` covers UTC timestamps. Confidence: `EXTERNAL`.

### CORE-TQLT.09 - Environment portability and configuration parity verified across dev, staging, and production
- **Tag:** M — Prevents "works on staging" deployment failures caused by missing env vars or host-specific assumptions.
- **Why required:** Hardcoded paths, missing `.env.example` keys, or mismatched service versions break production deploys (`environments-configuration-and-secrets.md` Sec 2).
- **Satisfied when:** A clean build runs from documented env config (`CORE-TDAT.03`), startup fails fast on missing required env vars, and staging/production configs share the exact schema.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** ISO/IEC 25010:2023 Flexibility (*Adaptability*) (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Target hosting platforms and config injection mechanism (Development).
- **N/A when:** Purely static HTML/CSS sites with zero runtime configuration.
- **See also:** Connects to `CORE-TDAT.03`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2); `research/rn-01-twelve-factor-modern-evolution.md`. Confidence: `REPO`.

### CORE-TQLT.10 - Synthetic error/probe test confirms observability logs and alerts reach the designated responder channel
- **Tag:** M — Prevents silent outages where monitoring appears configured but alerts never actually arrive.
- **Why required:** Expired Slack/PagerDuty webhooks, misrouted alert rules, or filtered log levels cause silent alert failures (`observability-and-operational-readiness.md` Sec 2).
- **Satisfied when:** Triggering a controlled test exception or synthetic health-check failure produces a structured log entry and delivers an alert notification to the named responder channel, with screenshot/log evidence attached.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/observability-and-operational-readiness.md` (Sec 2).
- **Decide per project:** Alert recipients, escalation channels, and severity thresholds (Project Delivery with Development).
- **N/A when:** Purely local offline CLI/desktop tools with zero hosted services or monitoring.
- **See also:** Connects to `CORE-TPRD.03`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `REPO`.

### CORE-TQLT.11 - Cloud and AI cost limits, quotas, and safety fail-safes tested against agreed budgets and approval gates
- **Tag:** C:AI — Prevents runaway LLM/cloud consumption (`OWASP LLM10`) and unreviewed high-impact AI/automation side effects (`ISO 25010:2023 Safety`).
- **Why required:** Runaway agent loops or uncapped autoscaling can exhaust corporate/client budgets rapidly, while missing fail-safes allow unsafe automated mutations (`llmops-and-model-governance.md` Sec 2; `ENG-Q21`).
- **Satisfied when:** Simulated burst/loop tests verify rate/token/spend caps and alerts trigger at configured thresholds, AND negative tests confirm high-impact write actions halt without human approval.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** ISO/IEC 25010:2023 *Safety* (`https://www.iso.org/standard/78176.html`, ISO/IEC); OWASP LLM10 (`https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/`, OWASP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Monthly/daily spend caps and actions requiring human approval (Finance, Client, and Legal).
- **N/A when:** `AI` (and `AISTEP`/`CLOUD` budget-capped) flags are off.
- **See also:** Connects to `CORE-TDOM.03` and `open-questions.md` (`ENG-Q21`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/llmops-and-model-governance.md` (Sec 2); `performance-and-capacity.md`; `open-questions.md` (`ENG-Q21`). Confidence: `REPO`.
