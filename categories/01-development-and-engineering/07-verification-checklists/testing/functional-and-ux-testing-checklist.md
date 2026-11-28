---
title: "Testing Checklist: Functional, Design Techniques, Change-Related and UX Testing (TST-FNC)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-architecture-and-strategy.md"
  - "../core.md"
  - "../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../04-engineering-standards/ux-ui-and-accessibility.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
---

# Testing Checklist: Functional, Techniques, Change-Related & UX (`TST-FNC`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until marked `status: approved`.

**How to perform:**
- **Levels & Techniques:** Test critical rules with unit tests using ISO 29119-4 techniques (equivalence partitioning, boundary values, state transitions, decision tables); test DB/API/third-party sandboxes in integration tests (explicitly checking sandbox vs. production differences).
- **Change-Related:** Run confirmation tests on every bug fix, sanity checks on targeted hotfixes, regression before release, and smoke checks right after deploy.
- **Hard-to-Find Bugs & UX:** Test concurrency/double-submits, time-zone/DST boundaries, idempotency, compatibility, localization, and accessibility (WCAG 2.2 AA reference; Legal decides jurisdictional mandates).

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`ux-ui-and-accessibility.md`](../../04-engineering-standards/ux-ui-and-accessibility.md) (Sec 2), [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2).

- [ ] **M** `TST-FNC.01` **Unit Level:** Critical business logic (pricing, taxes, permissions, dates, state machines) covered by automated unit tests (`CORE-TST.02`)
- [ ] **M** `TST-FNC.02` **Design Techniques (ISO 29119-4):** Inputs and lifecycles tested using equivalence classes, boundary values (`min-1`/`min`/`max`/`max+1`), state transitions, and decision tables (`CORE-TST.05`)
- [ ] **M** `TST-FNC.03` **Integration Level & Sandboxes:** App-to-DB and third-party sandbox integrations (payments, webhooks, email/SMS) tested, documenting known sandbox-vs.-production differences (`MOD-INT.03`)
- [ ] **C:PUBLICAPI** `TST-FNC.04` **Contract & API:** Schema/contract tests verify request/response shapes, error formats, and consumer backward compatibility (`MOD-API.16`, `SAAS-API.09`)
- [ ] **M** `TST-FNC.05` **System / End-to-End Level:** Core user journeys (sign-up, login, primary workflow, checkout) pass end to end on staging (`CORE-TST.03`)
- [ ] **M** `TST-FNC.06` **Concurrency, Idempotency & Time:** Concurrent submissions, duplicate webhooks/retries, and time-zone / daylight-saving boundaries tested where state changes occur (`CORE-REL.03`, `AUT-REL.10`)
- [ ] **M** `TST-FNC.07` **Confirmation (Retest) & Sanity:** Every resolved defect is confirmed fixed by re-running the failing scenario, and hotfixes pass targeted sanity checks
- [ ] **M** `TST-FNC.08` **Regression:** Full regression suite (automated + targeted manual) passes on the release candidate before deploy (`CORE-TST.15`)
- [ ] **M** `TST-FNC.09` **Post-Deploy Smoke:** Production smoke test passes immediately after deploy (health, auth, core workflow, error tracking active) (`CORE-RLS.07`)
- [ ] **M** `TST-FNC.10` **Compatibility & Error Routes:** Agreed browsers, OS versions, screen sizes, custom 404/error pages, and redirects verified (`CORE-TST.04`, `CORE-TST.08`)
- [ ] **C:WEB** `TST-FNC.11` **Accessibility:** Automated scan plus keyboard-only and screen-reader walkthrough pass agreed target (WCAG 2.2 AA reference; Legal decides jurisdictional rules) (`CORE-TST.06`, `WEB-UX`)
- [ ] **C:MULTILANG** `TST-FNC.12` **Localization & Regional Formats:** Languages, RTL layouts (if applicable), time zones, date/number formats, and currencies verified (`MOD-I18N`)
- [ ] **O** `TST-FNC.13` **Exploratory Charters & Visual Diff:** Time-boxed exploratory testing charters and visual regression checks run on key templates (`CORE-TST.17`–`18`)
- [ ] **O** `TST-FNC.14` **Property-Based / Mutation / Legacy Characterization:** Characterization tests added before touching untested legacy code; property-based or mutation tests used on complex calculations
