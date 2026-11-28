---
title: "Core Testing Checklist (12-Part Verification)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./testing-reference.md"
  - "./testing-matrix.md"
  - "../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
---

# Core Testing Checklist (`CORE-T*`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags and the Minimum Test Set below are **proposals** for founder review. Nothing here is approved agency policy until marked `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it.** Adapted for our **20-member team** (squad peer review, independent QA verification, and clear Engineering ↔ Project Delivery handoffs, with a scoped fallback for rare single-developer micro-engagements).

---

## 0. How to Use, Project Decisions & Flags

1. Copy this checklist into the project (never tick the master copy).
2. Fill in the **Project Decisions** table and tick active **Flags** using [`testing-matrix.md`](./testing-matrix.md).
3. Tick an item only with verifiable evidence (CI run URL, test log, screenshot, or written sign-off). Mark non-applicable items `N/A` with a one-line reason.

### Project Decisions (Fill in per project; leave nothing assumed)
| Decision | Value for this project | Who decides |
| :--- | :--- | :--- |
| Risk tier & engagement pattern | | Project Delivery & Development |
| Supported browsers, devices, OS versions | | Development with Client |
| Performance & load targets | | Client with Development |
| Accessibility conformance target (if legally/contractually required) | | Legal and Client |
| Recovery targets (RTO / RPO) & restore drill scope | | Client and Project Delivery |
| AI evaluation pass thresholds & spend caps | | Client and Finance |
| Deliberately excluded tests & accepted risks | | Client and Project Delivery |
| Release exit criteria & known-issue sign-off approver | | Client and Project Delivery |

### Flags
- [ ] **DB** - project has a database | **PUBLICAPI** - exposes public/partner API | **INTEGRATIONS** - external third-party APIs
- [ ] **PAY** - online payments | **ACCOUNTS** - user login/roles | **PII** - personal data | **MULTILANG** - multiple locales/RTL
- [ ] **MULTITENANT** - multi-customer shared system | **WEB** / **MOBILE** / **SAAS** / **AI** / **AUTOMATION** / **DATA** / **CLOUD** / **DESKTOP**
- [ ] **REGULATED** - regulated domain | **MIGRATION** - replaces live system | **TAKEOVER** - existing codebase | **PROTOTYPE** - MVP/POC

---

## Proposed Minimum Test Set (Every Project — Founder Proposal)
> *Proposed baseline for every production project regardless of stack: `CORE-TSTR.01`, `CORE-TSTA.01`–`.03`, `CORE-TLVL.01`, `CORE-TLVL.03`, `CORE-TLVL.05`–`.06`, `CORE-TCHG.01`–`.04`, `CORE-TDAT.01`–`.02`, `CORE-TDEF.01`–`.03`, `CORE-TPRD.01`, `CORE-TPRD.03`, and `CORE-TROL.01`.*

---

## Part 1 - Strategy and Risk (`CORE-TSTR`)
Verifies that testing scope matches project risk, deliberate exclusions are accepted in writing, effort is fed into estimates, and engagement patterns tailor rigor cleanly. Prevents blind over-testing on prototypes and dangerous under-testing on high-risk systems.

**Source playbooks:** [`project-risk-and-tailoring.md`](../../01-engineering-governance/project-risk-and-tailoring.md) (Sec 2), [`05-feasibility-estimation-and-planning.md`](../../03-delivery-lifecycle/05-feasibility-estimation-and-planning.md) (Sec 2), [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2).

- [ ] **M** `CORE-TSTR.01` Test strategy and plan written from project risks and acceptance criteria, recording which matrix test types apply - [criteria](./criteria/part-01-strategy-and-risk.md#core-tstr01)
- [ ] **M** `CORE-TSTR.02` Testing effort estimated as an explicit input to project scoping (Sales owns the commercial proposal) - [criteria](./criteria/part-01-strategy-and-risk.md#core-tstr02)
- [ ] **M** `CORE-TSTR.03` Entry and exit criteria defined per project stage, including who signs off each gate - [criteria](./criteria/part-01-strategy-and-risk.md#core-tstr03)
- [ ] **M** `CORE-TSTR.04` Deliberately untested areas and accepted risks recorded in writing with the client - [criteria](./criteria/part-01-strategy-and-risk.md#core-tstr04)
- [ ] **M** `CORE-TSTR.05` Requirement-to-test traceability links each acceptance criterion to verifying tests - [criteria](./criteria/part-01-strategy-and-risk.md#core-tstr05)
- [ ] **M** `CORE-TSTR.06` Test strategy tailored explicitly for the active engagement pattern (prototype, takeover, migration, maintenance, hotfix, or exit) - [criteria](./criteria/part-01-strategy-and-risk.md#core-tstr06)

## Part 2 - Static Testing (`CORE-TSTA`)
Verifies defects are caught before code executes via human reviews and automated static analysis. Prevents wasted runtime debugging and leaked secrets.

**Source playbooks:** [`code-quality-and-review.md`](../../04-engineering-standards/code-quality-and-review.md) (Sec 2), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`dependencies-and-software-supply-chain.md`](../../04-engineering-standards/dependencies-and-software-supply-chain.md) (Sec 2).

- [ ] **M** `CORE-TSTA.01` Requirements, acceptance criteria, and architecture/design reviewed before implementation starts - [criteria](./criteria/part-02-static-testing.md#core-tsta01)
- [ ] **M** `CORE-TSTA.02` Formatting, strict linting, and static type checking pass in CI before merge - [criteria](./criteria/part-02-static-testing.md#core-tsta02)
- [ ] **M** `CORE-TSTA.03` Dependency CVE scan, secret scan (including Git history), and SAST run with critical findings resolved or waived - [criteria](./criteria/part-02-static-testing.md#core-tsta03)
- [ ] **M** `CORE-TSTA.04` Peer code review completed by a second engineer before merge (or documented solo-engagement fallback) - [criteria](./criteria/part-02-static-testing.md#core-tsta04)
- [ ] **C:CLOUD** `CORE-TSTA.05` Infrastructure-as-code and container image static security scans pass - [criteria](./criteria/part-02-static-testing.md#core-tsta05)
- [ ] **O** `CORE-TSTA.06` Static accessibility linting and technical documentation review completed prior to release - [criteria](./criteria/part-02-static-testing.md#core-tsta06)

## Part 3 - Test Levels (`CORE-TLVL`)
Verifies coverage across component/unit, integration, contract, system, end-to-end, and acceptance levels without skipping boundary joins. Prevents unit-tested components from failing when wired together.

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`08-verification-and-client-acceptance.md`](../../03-delivery-lifecycle/08-verification-and-client-acceptance.md) (Sec 2).

- [ ] **M** `CORE-TLVL.01` Unit tests verify critical business, pricing, permission, and calculation logic in isolation - [criteria](./criteria/part-03-test-levels.md#core-tlvl01)
- [ ] **O** `CORE-TLVL.02` Component tests verify stateful UI components or service modules with immediate collaborators - [criteria](./criteria/part-03-test-levels.md#core-tlvl02)
- [ ] **M** `CORE-TLVL.03` Integration tests verify app-to-database, queue, and third-party sandbox boundaries - [criteria](./criteria/part-03-test-levels.md#core-tlvl03)
- [ ] **C:PUBLICAPI** `CORE-TLVL.04` Contract and API schema tests verify inputs, error formats, and consumer backward compatibility - [criteria](./criteria/part-03-test-levels.md#core-tlvl04)
- [ ] **M** `CORE-TLVL.05` System and end-to-end tests verify complete critical user journeys in staging - [criteria](./criteria/part-03-test-levels.md#core-tlvl05)
- [ ] **M** `CORE-TLVL.06` Client acceptance (UAT) on staging and operational readiness acceptance (OAT) signed off in writing before launch - [criteria](./criteria/part-03-test-levels.md#core-tlvl06)

## Part 4 - Quality Attributes (`CORE-TQLT`, ISO/IEC 25010:2023)
Verifies non-functional quality characteristics—performance, compatibility, accessibility, reliability, security, privacy, localization, observability, cost, and safety—using explicit per-project targets. Prevents silent outages, security breaches, and compliance failures.

**Source playbooks:** [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2), [`ux-ui-and-accessibility.md`](../../04-engineering-standards/ux-ui-and-accessibility.md) (Sec 2), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2).

- [ ] **M** `CORE-TQLT.01` Performance measured against agreed project budgets (Core Web Vitals, API latency, or mobile startup; load/stress/endurance where scoped) - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt01)
- [ ] **C:WEB** `CORE-TQLT.02` Browser, OS, and device compatibility tested across the agreed support matrix - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt02)
- [ ] **C:WEB** `CORE-TQLT.03` Accessibility verified with automated scans plus keyboard and screen-reader walkthroughs (Legal decides jurisdictional obligations) - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt03)
- [ ] **C:DB** `CORE-TQLT.04` Backup restoration tested against an isolated instance with data integrity verified before launch - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt04)
- [ ] **C:ACCOUNTS** `CORE-TQLT.05` Role-by-role authorization matrix tested negatively for horizontal and vertical privilege escalation (IDOR) - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt05)
- [ ] **O** `CORE-TQLT.06` Dynamic security testing (DAST), fuzzing, or independent penetration test completed for high-risk/regulated builds - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt06)
- [ ] **C:PII** `CORE-TQLT.07` Privacy controls verified end to end: consent blocks unapproved trackers, export/deletion execute, and logs hold zero PII - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt07)
- [ ] **C:MULTILANG** `CORE-TQLT.08` Localization verified across supported languages, RTL layouts (if scoped), time zones, and currencies - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt08)
- [ ] **M** `CORE-TQLT.09` Environment portability and configuration parity verified across dev, staging, and production - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt09)
- [ ] **M** `CORE-TQLT.10` Synthetic error/probe test confirms observability logs and alerts reach the designated responder channel - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt10)
- [ ] **C:AI** `CORE-TQLT.11` Cloud and AI cost limits, quotas, and safety fail-safes tested against agreed budgets and approval gates - [criteria](./criteria/part-04-quality-attributes.md#core-tqlt11)

## Part 5 - Change-Related Testing (`CORE-TCHG`)
Verifies every code, dependency, schema, or configuration change safely before and after deployment. Prevents regressions, failed upgrades, and irreversible data migrations.

**Source playbooks:** [`ci-cd-and-release-engineering.md`](../../04-engineering-standards/ci-cd-and-release-engineering.md) (Sec 2–5), [`09-release-readiness-and-deployment.md`](../../03-delivery-lifecycle/09-release-readiness-and-deployment.md) (Sec 2).

- [ ] **M** `CORE-TCHG.01` Smoke test passes on every staging and production deployment - [criteria](./criteria/part-05-change-related-testing.md#core-tchg01)
- [ ] **M** `CORE-TCHG.02` Confirmation (retest) verifies every resolved defect using the original failing scenario before closure - [criteria](./criteria/part-05-change-related-testing.md#core-tchg02)
- [ ] **M** `CORE-TCHG.03` Targeted sanity checks pass on hotfixes and minor configuration patches - [criteria](./criteria/part-05-change-related-testing.md#core-tchg03)
- [ ] **M** `CORE-TCHG.04` Risk-selected regression suite passes before every release and after every dependency or framework upgrade - [criteria](./criteria/part-05-change-related-testing.md#core-tchg04)
- [ ] **C:DB** `CORE-TCHG.05` Data migration forward execution and rollback rehearsed on production-sized anonymised data - [criteria](./criteria/part-05-change-related-testing.md#core-tchg05)
- [ ] **C:MOBILE** `CORE-TCHG.06` In-place installation and upgrade from prior release version verified without local data loss - [criteria](./criteria/part-05-change-related-testing.md#core-tchg06)
- [ ] **C:PUBLICAPI** `CORE-TCHG.07` Backward compatibility verified against the oldest supported API consumer or mobile app version - [criteria](./criteria/part-05-change-related-testing.md#core-tchg07)

## Part 6 - Domain Modules (`CORE-TDOM`)
Verifies domain-specific test obligations beyond generic web/backend checks by routing to the applicable specialty criteria. Prevents blind spots in AI, automation, data/ML, mobile, cloud, payments, and bots.

**Source playbooks:** [`02-service-specialties/README.md`](../../02-service-specialties/README.md), [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md), [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md), [`mobile-applications.md`](../../02-service-specialties/mobile-applications.md).

- [ ] **C:PAY** `CORE-TDOM.01` Payment and messaging sandboxes tested end to end, with sandbox-vs.-production differences and duplicate-event prevention verified - [criteria](./criteria/part-06-domain-modules.md#core-tdom01)
- [ ] **C:MULTITENANT** `CORE-TDOM.02` Cross-tenant negative tests verify isolation across API, database, files, search, caches, and background jobs - [criteria](./criteria/part-06-domain-modules.md#core-tdom02)
- [ ] **C:AI** `CORE-TDOM.03` AI golden evals, RAG retrieval grounding, tool permissions, prompt-injection red-teaming, and multi-run consistency tested - [criteria](./criteria/part-06-domain-modules.md#core-tdom03)
- [ ] **C:AUTOMATION** `CORE-TDOM.04` Automation failure paths, idempotency, schedules/time zones, and shadow-mode comparison tested - [criteria](./criteria/part-06-domain-modules.md#core-tdom04)
- [ ] **C:DATA** `CORE-TDOM.05` Data/ML pipelines tested for freshness, completeness, duplicates, referential integrity, reconciliation, leakage, and drift - [criteria](./criteria/part-06-domain-modules.md#core-tdom05)
- [ ] **C:CLOUD** `CORE-TDOM.06` Infrastructure code tested for drift detection, cloud configuration security, and certificate expiry monitoring - [criteria](./criteria/part-06-domain-modules.md#core-tdom06)
- [ ] **C:DESKTOP** `CORE-TDOM.07` Desktop packaging, code signing, clean install, and auto-update rollback verified - [criteria](./criteria/part-06-domain-modules.md#core-tdom07)

## Part 7 - Test Design Techniques (`CORE-TDES`)
Verifies systematic test-case design using ISO/IEC/IEEE 29119-4 techniques rather than ad-hoc happy-path checks. Prevents boundary, state-transition, concurrency, and legacy-refactor bugs.

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2), [`existing-project-takeovers.md`](../../05-engagement-patterns/existing-project-takeovers.md) (Sec 2).

- [ ] **M** `CORE-TDES.01` Input validation and rules tested using equivalence partitioning, boundary values, decision tables, and negative cases - [criteria](./criteria/part-07-test-design-techniques.md#core-tdes01)
- [ ] **M** `CORE-TDES.02` Stateful workflows (orders, trials, subscriptions, auth) tested across valid and invalid state transitions - [criteria](./criteria/part-07-test-design-techniques.md#core-tdes02)
- [ ] **C:PAY** `CORE-TDES.03` Concurrency/race conditions, retry idempotency, and time-dependent boundaries (DST, month-end, leap year) tested - [criteria](./criteria/part-07-test-design-techniques.md#core-tdes03)
- [ ] **M** `CORE-TDES.04` Time-boxed exploratory testing executed with written charters by someone other than the primary author - [criteria](./criteria/part-07-test-design-techniques.md#core-tdes04)
- [ ] **C:TAKEOVER** `CORE-TDES.05` Characterisation tests capture existing observable behavior before modifying untested legacy code - [criteria](./criteria/part-07-test-design-techniques.md#core-tdes05)
- [ ] **O** `CORE-TDES.06` Pairwise combinatorial, property-based, or mutation testing applied to high-risk calculation engines - [criteria](./criteria/part-07-test-design-techniques.md#core-tdes06)

## Part 8 - Test Data and Environments (`CORE-TDAT`)
Verifies synthetic test data hygiene, environment parity, and isolated execution. Prevents production PII leaks and flaky shared-state test failures.

**Source playbooks:** [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2), [`environments-configuration-and-secrets.md`](../../04-engineering-standards/environments-configuration-and-secrets.md) (Sec 2).

- [ ] **M** `CORE-TDAT.01` Test and demo data is synthetic or anonymised and resettable; zero real customer PII is used in dev or staging - [criteria](./criteria/part-08-test-data-and-environments.md#core-tdat01)
- [ ] **M** `CORE-TDAT.02` Test environments isolate secrets, payment keys, and outbound messaging from live production systems - [criteria](./criteria/part-08-test-data-and-environments.md#core-tdat02)
- [ ] **M** `CORE-TDAT.03` Staging topology and configuration parity maintained against production, with environment drift checked - [criteria](./criteria/part-08-test-data-and-environments.md#core-tdat03)
- [ ] **M** `CORE-TDAT.04` Edge-case fixtures (empty states, max lengths, Unicode, invalid formats) and third-party sandbox limits documented - [criteria](./criteria/part-08-test-data-and-environments.md#core-tdat04)
- [ ] **O** `CORE-TDAT.05` Ephemeral preview environments provisioned per pull request for UI and stakeholder verification - [criteria](./criteria/part-08-test-data-and-environments.md#core-tdat05)

## Part 9 - Automation and Build Pipeline (`CORE-TAUT`)
Verifies fast, maintainable automated CI quality gates with disciplined flaky-test handling. Prevents broken merges and unmaintained test suites.

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`ci-cd-and-release-engineering.md`](../../04-engineering-standards/ci-cd-and-release-engineering.md) (Sec 2–3).

- [ ] **M** `CORE-TAUT.01` Automated vs. manual test split decided per project based on stability, risk, and maintenance cost - [criteria](./criteria/part-09-automation-and-build-pipeline.md#core-taut01)
- [ ] **M** `CORE-TAUT.02` Automated test suites run in CI as merge quality gates with test results reported on pull requests - [criteria](./criteria/part-09-automation-and-build-pipeline.md#core-taut02)
- [ ] **M** `CORE-TAUT.03` Flaky tests are quarantined or fixed immediately rather than ignored or re-run blindly - [criteria](./criteria/part-09-automation-and-build-pipeline.md#core-taut03)
- [ ] **M** `CORE-TAUT.04` Test code is peer-reviewed and maintained under the same quality standards as production code - [criteria](./criteria/part-09-automation-and-build-pipeline.md#core-taut04)
- [ ] **O** `CORE-TAUT.05` CI suite execution time tracked so developer PR feedback stays fast - [criteria](./criteria/part-09-automation-and-build-pipeline.md#core-taut05)

## Part 10 - Defects, Measures and Exit Criteria (`CORE-TDEF`)
Verifies objective defect triage, honest measure interpretation, and formal release gating. Prevents silent P0/P1 escapes and recurring production incidents.

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`retrospective-and-root-cause-learning.md`](../../06-engineering-improvement/retrospective-and-root-cause-learning.md) (Sec 2).

- [ ] **M** `CORE-TDEF.01` Defects logged with reproduction steps, environment, and `P0`–`P3` severity, and triaged before release - [criteria](./criteria/part-10-defects-measures-and-exit-criteria.md#core-tdef01)
- [ ] **M** `CORE-TDEF.02` Stage exit criteria met (zero open `P0`/`P1` defects) or known issues explicitly accepted by the client in writing - [criteria](./criteria/part-10-defects-measures-and-exit-criteria.md#core-tdef02)
- [ ] **M** `CORE-TDEF.03` Production defect escapes tracked and converted into permanent regression tests during post-incident review - [criteria](./criteria/part-10-defects-measures-and-exit-criteria.md#core-tdef03)
- [ ] **O** `CORE-TDEF.04` Code coverage reviewed as a diagnostic aid (recognizing coverage measures executed lines, not assertion strength) - [criteria](./criteria/part-10-defects-measures-and-exit-criteria.md#core-tdef04)

## Part 11 - Testing in Production and Operation (`CORE-TPRD`)
Verifies safe post-release validation, monitoring, and recovery readiness in live operation. Prevents silent production failures and untested rollback plans.

**Source playbooks:** [`09-release-readiness-and-deployment.md`](../../03-delivery-lifecycle/09-release-readiness-and-deployment.md) (Sec 2), [`backup-recovery-and-incident-engineering.md`](../../04-engineering-standards/backup-recovery-and-incident-engineering.md) (Sec 2).

- [ ] **M** `CORE-TPRD.01` Post-deploy smoke checks and live verification run immediately after production cutover - [criteria](./criteria/part-11-testing-in-production-and-operation.md#core-tprd01)
- [ ] **M** `CORE-TPRD.02` Rollback procedure rehearsed and feasible within the agreed release window - [criteria](./criteria/part-11-testing-in-production-and-operation.md#core-tprd02)
- [ ] **M** `CORE-TPRD.03` Monitoring alerts verified to fire to a real responder via controlled synthetic test - [criteria](./criteria/part-11-testing-in-production-and-operation.md#core-tprd03)
- [ ] **O** `CORE-TPRD.04` Canary/shadow releases, feature flags, synthetic monitors, and scheduled dependency failure drills configured - [criteria](./criteria/part-11-testing-in-production-and-operation.md#core-tprd04)

## Part 12 - Roles and Independence (`CORE-TROL`)
Verifies independent verification across our 20-member team, clear client acceptance ownership, and safe AI-assisted test authoring. Prevents author blind spots and low-value tautological AI tests.

**Source playbooks:** [`code-quality-and-review.md`](../../04-engineering-standards/code-quality-and-review.md) (Sec 2), [`ai-assisted-development.md`](../../04-engineering-standards/ai-assisted-development.md) (Sec 2).

- [ ] **M** `CORE-TROL.01` Second-person peer review and pre-release exploratory/QA checks performed by a squad member other than the author (or via documented solo-engagement fallback) - [criteria](./criteria/part-12-roles-and-independence.md#core-trol01)
- [ ] **M** `CORE-TROL.02` Client executes and signs off acceptance testing (UAT) against agreed business scenarios - [criteria](./criteria/part-12-roles-and-independence.md#core-trol02)
- [ ] **M** `CORE-TROL.03` AI-generated tests reviewed by an engineer to ensure they verify requirements (not tautological code mirroring) with zero client data pasted into AI tools - [criteria](./criteria/part-12-roles-and-independence.md#core-trol03)
- [ ] **O** `CORE-TROL.04` External specialists engaged for high-risk security, formal accessibility, or large-scale performance audits, and team testing skills refreshed - [criteria](./criteria/part-12-roles-and-independence.md#core-trol04)

---

## Completion Summary (Fill in per project)

| Part | Items that apply | Done | N/A (reason noted) | Open | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 Strategy & Risk | | | | | |
| 2 Static Testing | | | | | |
| 3 Test Levels | | | | | |
| 4 Quality Attributes | | | | | |
| 5 Change-Related | | | | | |
| 6 Domain Modules | | | | | |
| 7 Design Techniques | | | | | |
| 8 Test Data & Env | | | | | |
| 9 Automation & CI | | | | | |
| 10 Defects & Exit | | | | | |
| 11 Prod & Operation | | | | | |
| 12 Roles & Independence | | | | | |
