---
title: "Testing Architecture, Taxonomy and Strategy (12-Part Analysis)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../README.md"
  - "../core.md"
  - "../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
  - "../../01-engineering-governance/project-risk-and-tailoring.md"
---

# Testing Architecture, Taxonomy and Strategy

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Rebuilt 12-part testing analysis checked against **ISTQB CTFL v4.0**, **ISO/IEC 25010:2023**, **ISO/IEC/IEEE 29119-2 / 29119-4**, and **OWASP Testing Guides**. Nothing here is approved agency policy until marked `status: approved`.

---

## 1. Strategy, Risk & Minimum Test Set
- **Risk-Based Tailoring:** Testing depth scales with [`01-engineering-governance/project-risk-and-tailoring.md`](../../01-engineering-governance/project-risk-and-tailoring.md) (data sensitivity, financial/legal impact, availability expectations) rather than applying identical ceremony to a prototype and a multi-tenant SaaS.
- **Matrix-to-Checklist Tag Mapping:**
  - **●** → **`M`** (Mandatory for that project type unless marked `N/A` with a written reason).
  - **◐** → **`C:FLAG`** (Mandatory when the corresponding feature/risk flag—such as `DB`, `PUBLICAPI`, `ACCOUNTS`, `AI`, `MULTILANG`, `MIGRATION`—is active).
  - **○** → **`O`** (Optional/recommended; skipping needs no justification).
  - **—** → **`N/A`** (Rarely relevant for that project type).
- **Minimum Test Set (Every Production Project):** Static lint/type/secret checks, unit tests on critical business/calculation/permission logic, integration checks on DB/external boundaries, E2E verification of core user journeys, confirmation + regression checks on fixes, client UAT against acceptance criteria, and a post-deploy smoke + alert-firing check.

## 2. Static Testing (Before Code Runs — ISTQB CTFL v4.0 Ch. 3)
- **Reviews:** Requirements/acceptance-criteria clarity review (`CORE-REQ`), architecture/design review (`CORE-ARC.13`), and peer PR code review (`code-quality-and-review.md`).
- **Automated Static Analysis:** Formatting, strict linting, static type checking (`tsc --noEmit`, `mypy`, `go vet`), SAST, secret scanning (including Git history), dependency CVE/license scanning, and IaC/container misconfiguration scanning.

## 3. Test Levels (ISTQB CTFL v4.0 Ch. 2)
1. **Component (Unit) Testing:** Individual functions/rules (pricing, taxes, permissions, dates, state machines) in isolation.
2. **Integration Testing:** Component integration (app ↔ DB, app ↔ queue) and system integration (app ↔ payment/email/AI/CRM sandboxes).
3. **System Testing:** End-to-end functional and non-functional behavior of the integrated system in a staging environment matching production config.
4. **Acceptance Testing:** User Acceptance Testing (UAT with client against acceptance criteria), Operational Acceptance Testing (OAT: backups, restore, monitoring, runbooks), and Contractual/Regulatory acceptance (where Legal/client requires).

## 4. Quality Attributes (ISO/IEC 25010:2023 — 9 Characteristics)
1. **Functional Suitability:** Completeness, correctness, and appropriateness against acceptance criteria.
2. **Performance Efficiency:** Time behavior (Core Web Vitals, API p95/p99, mobile startup), resource utilization (memory leaks, battery), and capacity (load, stress, spike, endurance).
3. **Compatibility:** Co-existence and interoperability (browser matrix, mobile OS/device matrix, third-party API contracts).
4. **Interaction Capability *(formerly Usability)* & Accessibility:** Learnability, error protection, keyboard/screen-reader operability (WCAG 2.2 AA reference; **Legal decides** jurisdictional legal obligations per client/region).
5. **Reliability:** Maturity, availability, fault tolerance (dependency timeouts/retries/circuit breakers), and recoverability (documented backup **restore test** — **mandatory `C:DB`** whenever a database exists, resolving any ambiguity with `MOD-DB.11` / `CORE-OPS.03`).
6. **Security (Split by Technique, Not One Bucket):** Dependency/container CVE scans, secret scans, SAST, DAST, role-by-role **authorization matrix** testing (IDOR/tenant/privilege boundaries), privacy verification (export, deletion, consent gating, PII-free logs), and independent penetration testing for high-risk projects.
7. **Maintainability:** Modularity, testability, readability, and code-review standards.
8. **Flexibility *(formerly Portability)* & Localization:** Adaptability across environments (config parity), installability/upgradeability (mobile/desktop), and localization (`i18n`, time zones, currencies, RTL layouts).
9. **Safety *(ISO 25010:2023)*:** Operational constraints, fail-safes, and human-in-the-loop gates for AI/automation actions affecting money, records, or people.

## 5. Change-Related Tests
- **Smoke Testing:** Fast post-deploy check confirming the deployed build starts and core paths respond.
- **Sanity Testing:** Targeted check after a minor change/hotfix confirming the changed area behaves sensibly before deeper regression.
- **Confirmation Testing (Re-testing):** Re-running the exact failing case after a bug fix to prove the defect is resolved.
- **Regression Testing:** Re-running existing automated/manual suites to confirm changes did not break unrelated features.
- **Upgrade & Migration Testing:** Schema forward/rollback rehearsals on production-sized anonymised data, mobile/desktop version-upgrade data preservation, and dependency/framework upgrade verification.

## 6. Domain Modules & Engagement Patterns
- **Domains Covered:** Web (`WEB`), Mobile (`MOB`), SaaS (`SAAS`), AI & Chatbots (`AIA`), Automation (`AUT`), Backend APIs (`API`), Data/ML Pipelines (`DAT`: freshness, completeness, duplicates, referential integrity, reconciliation, leakage/drift), Cloud/Infrastructure (`CLD`: IaC tests, drift detection, TLS/cert expiry), and Desktop (`DSK`: installers, signing, auto-update).
- **Engagement Patterns (`05-engagement-patterns/`):**
  - *Prototypes/POCs:* Lightweight smoke/happy-path checks; knowingly deferred tests documented in writing.
  - *Greenfield:* Full test pyramid per risk tier.
  - *Legacy Takeover:* **Characterization tests** around existing behavior before refactoring.
  - *Migration:* Content/record **parity tests** and redirect verification.
  - *Ongoing Maintenance:* Regression + confirmation tests on every dependency/feature update.
  - *Emergency Hotfix:* Targeted confirmation test + smoke + post-hotfix regression back-merge.

## 7. Test Design Techniques (ISO/IEC/IEEE 29119-4)
- **Black-Box:** Equivalence Partitioning (valid/invalid classes), Boundary Value Analysis (`min-1`, `min`, `max`, `max+1`), State Transition Testing (account/order/subscription lifecycles), Decision Table Testing (pricing/tax/entitlement combinations).
- **Experience-Based:** Error Guessing (nulls, empty strings, DST transitions, concurrent double-clicks/race conditions, duplicate webhooks/idempotency) and time-boxed **Exploratory Charters**.
- **White-Box / Advanced (Targeted):** Branch/condition coverage on critical financial/auth logic; property-based or mutation testing where high-assurance calculation logic warrants it.

## 8. Test Data & Environments
- **Test Data:** Synthetic or anonymised only (`MOD-DB.12`); resettable fixtures; zero real customer PII in dev/staging.
- **Environment Parity & Third-Party Sandboxes:** Staging mirrors production topology/config; test payment/messaging/API sandboxes are verified before launch, explicitly noting where sandbox behavior differs from production (rate limits, webhook timing, tax calculation).

## 9. Automation & Build Pipeline
- **What to Automate:** Fast unit tests (< 60s target), critical integration/contract tests, core E2E smoke paths, and static/security scans in PR CI.
- **Flaky Tests & Coverage:** Flaky tests are quarantined or fixed immediately (never ignored); code coverage measures *what executed*, not *assertion quality* or *missing requirements*.

## 10. Defects, Metrics & Exit Criteria
- **Defect Triage (`testing-and-quality-engineering.md`):** `P0` Critical, `P1` Major, `P2` Minor, `P3` Cosmetic, each with a reproducible script/steps.
- **Exit Criteria:** Zero open `P0`/`P1` defects (or explicit written client waiver), traceability to acceptance criteria, and signed UAT (`CORE-UAT.06`).

## 11. Production Testing
- **Safe Production Verification:** Post-deploy smoke checks, canary/feature-flag verification, synthetic journey monitors, and **observability alert verification** (proving alerts actually fire to the responder channel).

## 12. Roles & Independence (20-Member Team + Solo Fallback)
- **20-Member Agency Baseline:** Across squads, peer code review and exploratory/acceptance testing are performed by someone other than the code author to avoid author blind spots.
- **Solo-Engineer Micro-Engagement Fallback:** For rare single-engineer micro-engagements, automated CI checks, explicit self-review/exploratory checklists, and client UAT mitigate the lack of an internal second tester.
