---
title: "Core Testing Reference (Test Types, Levels, Attributes, Techniques and Domains)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../../README.md"
  - "../../../../research/rn-01-software-testing-standards.md"
  - "../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../04-engineering-standards/performance-and-capacity.md"
  - "../../04-engineering-standards/ux-ui-and-accessibility.md"
---

# Core Testing Reference (`CORE-T*`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Authoritative reference defining every test level, quality attribute, change-related purpose, technique, domain check, and testing process area across Parts 1–12 of the Core Testing coverage map. Nothing here is approved agency policy until marked `status: approved`.

> [!IMPORTANT]
> **Category Separation:** Entries are grouped strictly by kind (**Test Levels**, **Quality Attributes**, **Purposes / Change-Related**, **Test Design Techniques**, **Domain Modules**, and **Process / Strategy / Data / Pipeline / Production / Roles**) so levels, attributes, techniques, and domains are never conflated.

---

## Category 1: Test Levels (`CORE-TLVL`)

### 1.1 Unit Testing
- **Category:** Level
- **What it checks:** Individual functions, methods, or pure business rules (pricing, taxes, permissions, date math, state transitions) in isolation from external I/O.
- **Why it is required:** Defects in isolated calculation and permission logic are detected immediately during development before compounding across integrated components (`ISTQB CTFL v4.0` Ch. 2; `testing-and-quality-engineering.md` Sec 2).
- **When it is required:** Every project with custom logic or calculations (Web, Mobile, SaaS, AI, API/Data, custom-code Automation).
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** CI unit test run output and commit SHA.
- **Candidate tools:** Vitest, Jest, Pytest, Go `testing` *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28); `testing-and-quality-engineering.md` (Sec 2).
- **Decide per project:** Critical logic scope and suite runtime budget (Development).

### 1.2 Component Testing
- **Category:** Level
- **What it checks:** Self-contained UI components, services, or modules with their immediate internal collaborators (e.g., React component rendering + state hooks, or a repository class with an in-memory/test double).
- **Why it is required:** Verifies module contracts and UI component states (loading, empty, error) faster and more deterministically than full end-to-end browser runs (`ISTQB CTFL v4.0` Ch. 2).
- **When it is required:** Projects with stateful UI components or modular backend services.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** CI component test execution log.
- **Candidate tools:** Testing Library, Storybook test runner, Pytest *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28).
- **Decide per project:** Which UI/service modules warrant dedicated component tests (Development).

### 1.3 Integration Testing
- **Category:** Level
- **What it checks:** Interactions between components and external boundaries (app ↔ database queries/transactions, app ↔ queue, app ↔ payment/email/AI sandboxes).
- **Why it is required:** Unit mocks can hide SQL syntax errors, transaction deadlocks, serialization mismatches, and third-party API contract misunderstandings (`ISTQB CTFL v4.0` Ch. 2; `testing-and-quality-engineering.md` Sec 2).
- **When it is required:** Every project with a database, queue, or external integration (`DB`, `BACKEND`, `INTEGRATIONS`, `PAY`, `AI`).
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Integration test run output against test containers/sandboxes.
- **Candidate tools:** Testcontainers, Supertest, Pytest + test DB *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28); `testing-and-quality-engineering.md` (Sec 2).
- **Decide per project:** Local/CI container setup vs. staging sandbox usage (Development).

### 1.4 Contract and API Testing
- **Category:** Level
- **What it checks:** Request/response schemas, status codes, error formats (e.g., RFC 7807), and backward compatibility between API providers and consumers.
- **Why it is required:** Prevents silent breaking changes when backend APIs evolve independently of web frontends, mobile apps, or external partner consumers (`api-and-integration-engineering.md` Sec 2).
- **When it is required:** Projects exposing public/partner APIs (`PUBLICAPI`), separate mobile/web clients (`MOB`), or event-driven webhooks (`EVENTDRIVEN`).
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Schema validation / contract test pass report in CI.
- **Candidate tools:** OpenAPI schema validators, Pact, Schemathesis *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** `api-and-integration-engineering.md` (Sec 2); ISTQB CTFL v4.0 Ch. 2 (System Integration).
- **Decide per project:** API versioning and deprecation window (Development with client).

### 1.5 System Testing
- **Category:** Level
- **What it checks:** Behavior of the complete, integrated system in a staging environment against functional and non-functional requirements.
- **Why it is required:** Validates that all deployed services, configs, permissions, and third-party connections work together as a unified deliverable (`ISTQB CTFL v4.0` Ch. 2).
- **When it is required:** Every production deliverable prior to client UAT and release.
- **Who can do it in a small team:** Second person (another engineer in our 20-member team) or developer under solo-engagement fallback.
- **Evidence to attach:** Staging system test run summary and screenshots/logs.
- **Candidate tools:** Playwright, curl/HTTPie, Postman/Bruno *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28).
- **Decide per project:** Staging environment readiness criteria (Development).

### 1.6 End-to-End (E2E) Testing
- **Category:** Level
- **What it checks:** Complete user journeys from UI/entry point through backend, database, and notifications (e.g., sign-up, checkout, booking, webhook flow).
- **Why it is required:** Users experience complete workflows rather than isolated endpoints; broken redirects, CORS errors, or session handoffs only surface end to end (`testing-and-quality-engineering.md` Sec 2).
- **When it is required:** Every project with user-facing or multi-step business journeys.
- **Who can do it in a small team:** Developer or second person.
- **Evidence to attach:** Automated E2E trace/video or documented manual walkthrough log.
- **Candidate tools:** Playwright, Cypress, Maestro (mobile) *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** `testing-and-quality-engineering.md` (Sec 2, "The Testing Pyramid").
- **Decide per project:** List of critical journeys covered by automated vs. manual E2E (Development with Project Delivery).

### 1.7 Acceptance Testing (Client UAT & Operational OAT)
- **Category:** Level
- **What it checks:** Whether the system satisfies agreed business acceptance criteria (UAT) and operational readiness (OAT: backups, monitoring, runbooks) (`ISTQB CTFL v4.0` Ch. 2).
- **Why it is required:** Prevents post-launch scope disputes, unverified notifications/copy, and operationally unmaintainable handoffs (`08-verification-and-client-acceptance.md` Sec 2).
- **When it is required:** Every client project before production go-live.
- **Who can do it in a small team:** Client (UAT) + second person / ops owner (OAT) + Project Delivery coordination.
- **Evidence to attach:** Written client UAT sign-off and OAT checklist completion.
- **Candidate tools:** Staging environment + issue tracker *(candidate examples, not decisions)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28); `08-verification-and-client-acceptance.md` (Sec 2).
- **Decide per project:** Acceptance criteria, UAT window, and sign-off approver (Project Delivery and Client).

---

## Category 2: Quality Attributes (`CORE-TQLT`, aligned to ISO/IEC 25010:2023)

### 2.1 Functional Correctness and Completeness
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Functional Suitability*)
- **What it checks:** Whether implemented features produce accurate results and cover every stated requirement without missing edge cases.
- **Why it is required:** Incomplete or inaccurate core functions invalidate business outcomes regardless of infrastructure stability (`ISO/IEC 25010:2023`).
- **When it is required:** Every project.
- **Who can do it in a small team:** Developer + second person + Client (UAT).
- **Evidence to attach:** Acceptance-criteria test matrix with pass/fail status.
- **Candidate tools:** Requirement tracker + automated test suite *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28).
- **Decide per project:** Acceptance criteria per feature (Project Delivery and Client).

### 2.2 Performance Testing (Load, Stress, Spike, Endurance, Scalability, Capacity)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Performance Efficiency*)
- **What it checks:** Response latency, throughput, memory stability over time (endurance), burst handling (spike), breaking points (stress), and resource scaling under expected/peak traffic.
- **Why it is required:** Performance bottlenecks, N+1 queries, and memory leaks often remain invisible in single-user dev testing until real launch traffic arrives (`performance-and-capacity.md` Sec 2).
- **When it is required:** Mandatory (`M`) for Web (CWV), Mobile, SaaS, AI, API/Data, Cloud; conditional (`C:FINANCIAL`/high-volume) for Automation.
- **Who can do it in a small team:** Developer (or performance specialist for high-concurrency systems).
- **Evidence to attach:** Load test report (p95/p99 latency, error rate) or Lighthouse/CrUX CWV report.
- **Candidate tools:** k6, Locust, Lighthouse, WebPageTest *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISO/IEC 25010:2023; web.dev Core Web Vitals (`https://web.dev/articles/vitals`, Google, accessed 2026-11-28 — time-sensitive); `performance-and-capacity.md` (Sec 2).
- **Decide per project:** Target concurrency, latency budgets, and device/network profiles (Client with Development).

### 2.3 Compatibility Testing (Browser, Device, OS, Interoperability)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Compatibility*)
- **What it checks:** Correct rendering and behavior across agreed browsers, OS versions, screen sizes, and interoperability with external systems.
- **Why it is required:** Layout breakage, unsupported JS/CSS APIs, or mobile OS quirks block real users who do not share the developer's machine (`web-applications-and-websites.md` Sec 2).
- **When it is required:** Every Web, Mobile, SaaS, and Desktop project.
- **Who can do it in a small team:** Developer + second person on real test devices.
- **Evidence to attach:** Device/browser test matrix with screenshots/results.
- **Candidate tools:** BrowserStack, Playwright device emulation, physical test phones *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28).
- **Decide per project:** Supported browser/OS/device list (Development with Client).

### 2.4 Usability and Accessibility Testing
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Interaction Capability*)
- **What it checks:** Clear user flows, error recovery, keyboard-only navigation, screen-reader operability, color contrast, and WCAG 2.2 criteria.
- **Why it is required:** Removes barriers for people using assistive technologies and meets contractual/legal accessibility obligations where Legal determines they apply (`ux-ui-and-accessibility.md` Sec 2; `W3C WCAG-EM`).
- **When it is required:** Web, Mobile, SaaS, Desktop, and `CUSTOMERFACING` AI interfaces.
- **Who can do it in a small team:** Developer + second person (specialist auditor for formal compliance).
- **Evidence to attach:** Automated scan report + manual keyboard/screen-reader walkthrough notes (WCAG-EM sample).
- **Candidate tools:** axe-core, Lighthouse, VoiceOver, TalkBack, NVDA *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** W3C WCAG 2.2 (`https://www.w3.org/TR/WCAG22/`, W3C, accessed 2026-11-28) & WCAG-EM (`https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/`, W3C, accessed 2026-11-28); ISO/IEC 25010:2023.
- **Decide per project:** Legal accessibility obligation and target WCAG conformance level (Legal and Client).

### 2.5 Reliability Testing (Fault Tolerance, Recovery, Availability, Failure Drills, Backup Restore)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Reliability*)
- **What it checks:** Graceful degradation when dependencies fail, retry/circuit-breaker behavior, and documented backup restoration (`MOD-DB.11`, `CORE-OPS.03`).
- **Why it is required:** Untested failover paths and unverified backups fail silently during real outages (`backup-recovery-and-incident-engineering.md` Sec 2; `reliability-and-resilience.md` Sec 2).
- **When it is required:** Mandatory (`C:DB`) backup restore test whenever a database exists; dependency failure checks whenever `INTEGRATIONS` or `AI` is active.
- **Who can do it in a small team:** Developer / platform engineer.
- **Evidence to attach:** Documented restore-test log (timestamp, row/integrity check) and simulated outage test output.
- **Candidate tools:** Staging DB restore scripts, fault-injection proxies *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC 25010:2023; `backup-recovery-and-incident-engineering.md` (Sec 2).
- **Decide per project:** RTO/RPO recovery targets and whether recurring DR drills are contracted (`11-operation-maintenance-and-technical-closure.md` Sec 5, Project Delivery and Client).

### 2.6 Security Testing (SAST, DAST, Dependency, Secrets, AuthZ Matrix, Fuzzing, Pen Test)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Security*)
- **What it checks:** Split by technique: (a) SAST/dependency CVE/secret scans; (b) DAST & fuzzing on exposed inputs; (c) role-by-role authorization matrix (IDOR/privilege escalation); (d) independent penetration test for high-risk apps.
- **Why it is required:** Single-pass security checks miss classes of flaws; NIST SSDF (`PW.7`, `PW.8`) and OWASP WSTG/MASTG pair static code/dependency checks with runtime authorization and attack testing.
- **When it is required:** Scans and role-by-role AuthZ matrix on every project; DAST/fuzzing/pen test per project risk tier (`01-engineering-governance/project-risk-and-tailoring.md`).
- **Who can do it in a small team:** Developer (scans + AuthZ tests); external specialist (independent pen test).
- **Evidence to attach:** Clean/triaged CI scan logs, AuthZ negative test results, and pen-test remediation report.
- **Candidate tools:** Semgrep, Trivy, Gitleaks, OWASP ZAP *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** OWASP WSTG v4.2 (`https://owasp.org/www-project-web-security-testing-guide/`, OWASP, accessed 2026-11-28), ASVS, MASTG (`https://mas.owasp.org/MASVS/`, OWASP, accessed 2026-11-28); NIST SP 800-218 SSDF `PW.7`/`PW.8` & SP 800-115 (`https://csrc.nist.gov/`, NIST, accessed 2026-11-28).
- **Decide per project:** Risk tier and independent pen-test requirement (Development with Legal/Client).

### 2.7 Maintainability Testing (Testability)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Maintainability*)
- **What it checks:** Whether code modularity, dependency injection/mock boundaries, and test isolation allow engineers to write and update tests cleanly without fragile setup.
- **Why it is required:** Tightly coupled code resists automated testing and increases defect rates during future maintenance (`ISO/IEC 25010:2023`; `code-quality-and-review.md`).
- **When it is required:** All maintained codebases beyond throwaway prototypes.
- **Who can do it in a small team:** Developer + peer code reviewer.
- **Evidence to attach:** PR review confirmation and fast, isolated test execution.
- **Candidate tools:** Linters, complexity analyzers, unit test runners *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28).
- **Decide per project:** Modularity and refactoring thresholds (Development).

### 2.8 Portability and Flexibility Testing (Install, Upgrade, Config & Env Differences)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Flexibility*)
- **What it checks:** Clean installation, version upgrades, and behavior across different environment configurations (dev, staging, prod, or client-hosted infrastructure).
- **Why it is required:** Hardcoded host assumptions or broken config overrides cause production failures despite passing locally (`rn-01-twelve-factor-modern-evolution.md`).
- **When it is required:** Every deployed application; install/upgrade checks mandatory for Mobile and Desktop.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Clean-checkout build/deploy log and upgrade test notes.
- **Candidate tools:** Docker, CI build matrices *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28).
- **Decide per project:** Target deployment environments (Development with Client).

### 2.9 Localization Testing (Languages, Time Zones, Currency, RTL)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Interaction Capability / Compatibility*)
- **What it checks:** Translated strings, truncation/overflow, right-to-left (RTL) mirroring, UTC-to-local time-zone display, date/number formatting, and currency precision/symbols.
- **Why it is required:** Untested translations break UI layouts, and locale/time-zone mismatches corrupt dates or currency displays (`MOD-I18N`).
- **When it is required:** Whenever `MULTILANG` is active or users span multiple time zones.
- **Who can do it in a small team:** Developer + second person / native-language client reviewer.
- **Evidence to attach:** Screenshots per locale/RTL and UTC/DST test results.
- **Candidate tools:** Pseudo-localization scripts, Playwright locale emulation *(candidate examples, not decisions)*.
- **Standard or source reference:** `reasoning (not sourced)` for agency multi-region UX; `MOD-I18N` / `MOD-DB.04`.
- **Decide per project:** Supported locales, currencies, and RTL requirement (Client and Marketing).

### 2.10 Privacy Testing (Deletion, Export, Consent, PII-Free Logs)
- **Category:** Quality Attribute (Privacy Engineering)
- **What it checks:** That consent banners actually block non-essential trackers until accepted, user data export produces usable complete data, deletion purges live/index/cache records, and logs/crash reports hold zero raw PII.
- **Why it is required:** Paper privacy policies fail legal scrutiny if technical consent, export, or deletion mechanisms do not actually execute (`security-and-privacy-engineering.md` Sec 2).
- **When it is required:** Whenever `PII` or `ACCOUNTS` is active.
- **Who can do it in a small team:** Developer + second person.
- **Evidence to attach:** Network-tab consent proof, sample export artifact, deletion verification log, and log-grep check.
- **Candidate tools:** Browser DevTools network inspector, automated integration tests *(candidate examples, not decisions)*.
- **Standard or source reference:** `security-and-privacy-engineering.md` (Sec 2); OWASP MASVS-PRIVACY (`https://mas.owasp.org/MASVS/`, OWASP, accessed 2026-11-28).
- **Decide per project:** Legal privacy regime, consent rules, and retention periods (Legal and Client).

### 2.11 Observability Testing (Alerts Actually Fire)
- **Category:** Quality Attribute (Operational Readiness)
- **What it checks:** That synthetic errors, health-probe failures, and threshold breaches actually generate structured logs, reach error tracking, and deliver alerts to a real responder channel.
- **Why it is required:** Unverified alert routes frequently fail silently due to expired webhooks, wrong channel IDs, or suppressed log levels (`observability-and-operational-readiness.md` Sec 2).
- **When it is required:** Every production service.
- **Who can do it in a small team:** Developer / ops owner.
- **Evidence to attach:** Screenshot/log of test alert arriving in the responder channel.
- **Candidate tools:** Sentry test event, synthetic health probe *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** `observability-and-operational-readiness.md` (Sec 2).
- **Decide per project:** Alert recipients and severity channels (Project Delivery with Development).

### 2.12 Cost Testing (Cloud and AI Spend Behavior)
- **Category:** Quality Attribute (FinOps / Capacity)
- **What it checks:** That cloud autoscaling caps, LLM token budgets, and rate/spend limits trigger as configured under simulated load without runaway billing (`ENG-Q21`).
- **Why it is required:** Uncapped retry loops or unbounded AI/cloud calls can generate unexpected bills before monthly invoices arrive (`performance-and-capacity.md` Sec 2).
- **When it is required:** Projects with `AI`, `AISTEP`, `METERED`, or autoscaling cloud workloads.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Load/budget-cap test log showing quota enforcement and alert trigger.
- **Candidate tools:** Provider spend-limit dashboards, token-counting test harnesses *(candidate examples, not decisions)*.
- **Standard or source reference:** `performance-and-capacity.md` (Sec 2); OWASP LLM10 (`https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/`, OWASP, accessed 2026-11-28).
- **Decide per project:** Spend ceilings and alert thresholds (Finance and Client).

### 2.13 Safety Testing (ISO/IEC 25010:2023)
- **Category:** Quality Attribute (ISO/IEC 25010:2023 — *Safety*)
- **What it checks:** Operational constraints, fail-safe defaults, and human-in-the-loop gates preventing harm to people, finances, or critical records.
- **Why it is required:** Autonomous AI/automation or regulated workflows can cause irreversible real-world harm if fail-safes fail (`ISO/IEC 25010:2023`).
- **When it is required:** Projects with `REGULATED`, `WRITE`, `FINANCIAL`, or `AI` impact.
- **Who can do it in a small team:** Developer + second person + Client/Legal review.
- **Evidence to attach:** Negative test proving blocked/rejected high-impact actions do not execute.
- **Candidate tools:** Integration test suites, sandbox dry-run mode *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28).
- **Decide per project:** High-impact actions requiring fail-safe or human approval (Client and Legal).

---

## Category 3: Purposes & Change-Related Testing (`CORE-TCHG`)

### 3.1 Smoke Testing
- **Category:** Purpose / Change-Related
- **What it checks:** A fast, shallow check after a build or deployment confirming the application starts and core routes/health checks respond.
- **Why it is required:** Catches broken deployments, missing env vars, or startup crashes immediately before users encounter a dead site (`CORE-RLS.07`).
- **When it is required:** Every deployment to staging or production.
- **Who can do it in a small team:** Developer / CI pipeline.
- **Evidence to attach:** Post-deploy smoke test log / HTTP `200` check.
- **Candidate tools:** Playwright smoke tag, curl health check *(candidate examples, not decisions)*.
- **Standard or source reference:** `ci-cd-and-release-engineering.md` (Sec 3–5).
- **Decide per project:** Core smoke endpoints/journeys (Development).

### 3.2 Sanity Testing
- **Category:** Purpose / Change-Related
- **What it checks:** Focused verification on a narrow changed area after a minor fix or config tweak to confirm it behaves sensibly before running broader tests.
- **Why it is required:** Saves time on small fixes by catching obvious errors in the touched feature immediately (`reasoning (not sourced)`).
- **When it is required:** Targeted hotfixes, config updates, or minor patches.
- **Who can do it in a small team:** Developer or second person.
- **Evidence to attach:** PR verification note / targeted test run output.
- **Candidate tools:** Targeted test runner filter *(candidate examples, not decisions)*.
- **Standard or source reference:** `05-engagement-patterns/emergency-fixes.md` (Sec 2).
- **Decide per project:** none

### 3.3 Confirmation Testing (Retesting a Fix)
- **Category:** Purpose / Change-Related
- **What it checks:** Re-running the exact reproduction steps or failing test case after a defect is fixed to prove the bug is resolved.
- **Why it is required:** Without re-running the original failing condition, partial or misdirected fixes frequently ship still broken (`ISTQB CTFL v4.0` Ch. 2).
- **When it is required:** Every fixed defect (`P0`–`P3`) before closing the ticket.
- **Who can do it in a small team:** Second person (or developer with regression test attached).
- **Evidence to attach:** Regression test case or screenshot/log on the ticket.
- **Candidate tools:** Automated regression test + issue tracker *(candidate examples, not decisions)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28).
- **Decide per project:** none

### 3.4 Regression Testing (Including Regression Set Selection)
- **Category:** Purpose / Change-Related
- **What it checks:** Previously working features across the system after code, dependency, or configuration changes, selecting the regression set by risk, blast radius, and change frequency.
- **Why it is required:** Changes in shared modules, schemas, or dependencies can introduce unintended side effects in unrelated areas (`ISTQB CTFL v4.0` Ch. 2).
- **When it is required:** Before every release and after every dependency/maintenance update.
- **Who can do it in a small team:** CI automated suite + second person for unautomated critical paths.
- **Evidence to attach:** CI regression run output + manual regression checklist sign-off.
- **Candidate tools:** CI test runner, Playwright *(candidate examples, not decisions)*.
- **Standard or source reference:** ISTQB CTFL v4.0 Ch. 2 (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28); DORA Test Automation (`https://dora.dev/`, Google Cloud, accessed 2026-11-28).
- **Decide per project:** Core regression suite scope (Development).

### 3.5 Dependency, Framework and Platform Upgrade Testing
- **Category:** Purpose / Change-Related
- **What it checks:** Application behavior, build integrity, and deprecated API removal after upgrading packages, language runtimes, OS SDKs, or automation connectors.
- **Why it is required:** Minor/major dependency or OS updates introduce breaking changes silently if not verified against the regression suite (`dependencies-and-software-supply-chain.md` Sec 2).
- **When it is required:** Every dependency, runtime, or platform version upgrade.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Staging test pass log on the upgrade PR.
- **Candidate tools:** Dependabot/Renovate PR + CI suite *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** `dependencies-and-software-supply-chain.md` (Sec 2).
- **Decide per project:** Upgrade cadence and maintenance SLA (Project Delivery and Client).

### 3.6 Installation and Upgrade Testing
- **Category:** Purpose / Change-Related
- **What it checks:** Clean installation, uninstallation, and in-place upgrade from the previous live version (preserving local DBs, settings, and sessions).
- **Why it is required:** Users on older mobile/desktop versions can lose local data or crash on launch if local schema migrations are untested (`MOB-TST.02`).
- **When it is required:** Mobile, Desktop, and self-hosted packages.
- **Who can do it in a small team:** Developer + second person.
- **Evidence to attach:** Upgrade test log from prior release version to release candidate.
- **Candidate tools:** Physical test devices / clean VM snapshots *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC 25010:2023 (*Installability*); `mobile-applications.md`.
- **Decide per project:** Oldest supported version for upgrade testing (Development).

### 3.7 Data Migration Rehearsal and Rollback Testing
- **Category:** Purpose / Change-Related
- **What it checks:** Forward schema/data migration AND rollback on a production-sized anonymised copy, verifying zero data loss and acceptable downtime window.
- **Why it is required:** Migrations that work on tiny dev seeds often lock production tables or fail on dirty legacy rows (`09-release-readiness-and-deployment.md` Sec 2).
- **When it is required:** Every project with `DB` or `MIGRATION`.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Rehearsal log showing migration duration, row counts, and rollback verification.
- **Candidate tools:** Staging DB snapshot + migration CLI *(candidate examples, not decisions)*.
- **Standard or source reference:** `09-release-readiness-and-deployment.md` (Sec 2); `data-databases-and-test-data.md` (Sec 2).
- **Decide per project:** Acceptable migration maintenance window (Development with Project Delivery).

### 3.8 Deployment Verification, Configuration Testing & Backward Compatibility
- **Category:** Purpose / Change-Related
- **What it checks:** That deployed env vars/flags match target environment (configuration testing), release artifacts match expectations (deployment verification), and backend updates do not break old API consumers or old mobile app versions (backward compatibility).
- **Why it is required:** Config typos and unversioned backend changes break live clients immediately after deploy (`ci-cd-and-release-engineering.md` Sec 3).
- **When it is required:** Every release; backward compatibility mandatory for `PUBLICAPI`, `MOB`, and `SAAS`.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Env diff/startup check + compatibility test against oldest supported client version.
- **Candidate tools:** CI smoke checks, contract test suite *(candidate examples, not decisions)*.
- **Standard or source reference:** `ci-cd-and-release-engineering.md` (Sec 3); `mobile-applications.md`.
- **Decide per project:** Minimum supported client/API version window (Development with Client).

---

## Category 4: Test Design Techniques (`CORE-TDES`)

### 4.1 Black-Box Specification Techniques (Equivalence Partitioning, Boundary Values, Decision Tables, State Transitions, Pairwise)
- **Category:** Technique (ISO/IEC/IEEE 29119-4)
- **What it checks:** Representative valid/invalid input classes (EP), edges `min-1`/`min`/`max`/`max+1` (BVA), multi-condition business rules (Decision Tables), lifecycle state rules like `trial -> active -> past_due -> cancelled` (State Transitions), and multi-parameter option combinations (Pairwise).
- **Why it is required:** Structured test design catches off-by-one bugs, invalid state jumps, and missing rule combinations with minimal test cases (`ISO/IEC/IEEE 29119-4`).
- **When it is required:** Validation, pricing, permissions, state workflows, and multi-option configs across all projects.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Unit/integration test cases covering partitions, boundaries, states, and rule tables.
- **Candidate tools:** Unit test parameterized cases (`test.each`, `pytest.mark.parametrize`), pairwise generators *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC/IEEE 29119-4 (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28).
- **Decide per project:** Critical state machines and rule tables requiring full coverage (Development).

### 4.2 Experience-Based Techniques (Error Guessing & Exploratory Charters)
- **Category:** Technique (ISO/IEC/IEEE 29119-4)
- **What it checks:** Common failure-prone inputs (nulls, emojis, double clicks) via Error Guessing, plus time-boxed unscripted investigation of flows via Exploratory Charters.
- **Why it is required:** Scripted tests only verify expected paths; exploratory charters run by a second person uncover usability traps and unanticipated edge cases (`testing-and-quality-engineering.md`; `ISTQB CTFL v4.0`).
- **When it is required:** Pre-release staging QA on user-facing Web, Mobile, SaaS, AI, and Desktop apps.
- **Who can do it in a small team:** Second person (across our 20-member team) or developer under solo fallback.
- **Evidence to attach:** Brief charter note (scope, duration, defects found).
- **Candidate tools:** Browser DevTools, screen recorder *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC/IEEE 29119-4; ISTQB CTFL v4.0.
- **Decide per project:** Charter time-box per release (Project Delivery with Development).

### 4.3 Property-Based & Mutation Testing
- **Category:** Technique
- **What it checks:** Invariant properties across hundreds of generated inputs (property-based) and whether unit tests actually catch injected code faults (mutation testing).
- **Why it is required:** High-assurance financial, cryptographic, or parser logic can pass hand-picked examples while hiding subtle edge-case bugs (`reasoning (not sourced)`).
- **When it is required:** Optional (`O`) for high-risk calculation, billing, or parsing engines.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Property/mutation test run summary.
- **Candidate tools:** fast-check, Hypothesis, Stryker, mutmut *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** `reasoning (not sourced)` (targeted high-assurance technique).
- **Decide per project:** Which critical modules justify property/mutation testing (Development).

### 4.4 Hard-to-Find Bug Techniques (Concurrency/Races, Time-Dependent, Idempotency, Negative Testing)
- **Category:** Technique
- **What it checks:** Parallel double-requests/race conditions (e.g., inventory overselling), DST/month-end/leap-year boundaries, duplicate webhook/retry idempotency, and invalid/malicious inputs (negative testing).
- **Why it is required:** Sequential happy-path tests miss double-spend races, duplicate billing webhooks, and DST job misfires (`reliability-and-resilience.md` Sec 2; `e-commerce-and-transactional-web.md`).
- **When it is required:** Mandatory wherever state mutations, payments, webhooks, scheduled jobs, or untrusted inputs exist.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Automated concurrency/idempotency/time-mock test pass output.
- **Candidate tools:** `Promise.all` race tests, `freezegun` / fake timers *(candidate examples, not decisions)*.
- **Standard or source reference:** `reliability-and-resilience.md` (Sec 2, "Idempotency"); `e-commerce-and-transactional-web.md` (Sec 2).
- **Decide per project:** Concurrency and time-zone edge cases per domain (Development).

### 4.5 Characterisation Testing (Legacy Code)
- **Category:** Technique
- **What it checks:** Captures the existing observable input/output behavior of untested legacy code before refactoring or migrating it.
- **Why it is required:** Prevents accidental behavior changes when modifying legacy systems that lack existing unit/integration tests (`05-engagement-patterns/existing-project-takeovers.md`).
- **When it is required:** Mandatory (`C:TAKEOVER` / `C:MIGRATION`) when modifying untested legacy code.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Golden-master / characterization test suite passing before refactor begins.
- **Candidate tools:** Snapshot/approval tests, API record-and-replay *(candidate examples, not decisions)*.
- **Standard or source reference:** `05-engagement-patterns/existing-project-takeovers.md` (Sec 2); `modernization-and-migrations.md` (Sec 2).
- **Decide per project:** Legacy modules in scope for refactoring (Development).

---

## Category 5: Domain Modules (`CORE-TDOM`)

| Domain | What It Checks | Why Required | Primary Reference |
| :--- | :--- | :--- | :--- |
| **API & Backend** | AuthZ, validation, pagination, rate limits, RFC 7807 errors | Prevents broken access control and unbounded queries | `api-and-integration-engineering.md` |
| **Web Front End** | Forms, routing, Core Web Vitals, console-error-free rendering | Prevents broken client flows and slow UX | `web-applications-and-websites.md` |
| **Mobile** | Real devices, interruptions, offline sync, update/install paths | Prevents device crashes and update data loss | `mobile-applications.md`, OWASP MASTG |
| **Data Pipelines & Analytics** | Freshness, completeness, duplicates, referential integrity, reconciliation, dashboard accuracy | Prevents silent stale/corrupted analytics | `data-engineering-and-analytics.md` |
| **ML Models** | Train/eval split validation, data leakage, drift, fairness on people-affecting models | Prevents biased or degraded predictions | NIST AI RMF (`MEASURE`) |
| **AI & LLM Apps** | Golden evals, RAG retrieval/grounding, tool permissions, prompt-injection red-team, multi-run stability, cost/latency | Non-deterministic output + injection/agency risks | OWASP LLM Top 10:2025, `llmops-and-model-governance.md` |
| **Automation & Workflows** | Failure paths, shadow mode, idempotency, schedules & time zones | Prevents silent stops or duplicate actions | `automation-and-business-systems.md` |
| **Infrastructure & Cloud** | IaC validation, drift detection, cloud config scanning, cert expiry | Prevents misconfigured public exposure & outages | `cloud-and-platform-engineering.md` |
| **Payments & Messaging** | Sandbox vs. production differences, webhooks, duplicate prevention, delivery/opt-out | Prevents double charges and unconsented sends | `e-commerce-and-transactional-web.md`, `messaging-bots-and-conversational-agents.md` |
| **Multi-Tenancy** | Cross-tenant negative tests across DB, files, search, caches, jobs | Prevents cross-customer data leaks | `data-databases-and-test-data.md` |
| **Desktop** | Packaging, code signing, clean install, auto-update rollback | Prevents OS Gatekeeper/SmartScreen blocks | `desktop-applications.md` |
| **Chatbots & Messaging Bots** | Conversation flows, approved templates, human handoff | Prevents broken loops and policy blocks | `messaging-bots-and-conversational-agents.md` |

---

## Category 6: Process Areas — Strategy, Data/Environments, Pipeline, Defects, Production & Roles

### 6.1 Strategy, Risk, Minimum Test Set & Engagement Tailoring (`CORE-TSTR`)
- **Category:** Process (ISO/IEC/IEEE 29119-2)
- **What it checks:** Risk-based test prioritization, proposed minimum test set, deliberate exclusions with accepted risk, requirement-to-test traceability, entry/exit criteria, testing effort inputs to estimates (Sales owns proposal), and engagement-pattern tailoring (Prototype, Takeover, Migration, Maintenance, Emergency Fix, Client Exit).
- **Why it is required:** Prevents over-testing low-risk prototypes or under-testing high-risk production systems (`01-engineering-governance/project-risk-and-tailoring.md`; `ISO/IEC/IEEE 29119-2`).
- **When it is required:** Every project at planning/intake.
- **Who can do it in a small team:** Tech lead / developer with Project Delivery & Client.
- **Evidence to attach:** Written test plan + traceability table + documented exclusions.
- **Candidate tools:** Markdown test plan, issue tracker *(candidate examples, not decisions)*.
- **Standard or source reference:** ISO/IEC/IEEE 29119-2 (`https://www.iso.org/`, accessed 2026-11-28); `project-risk-and-tailoring.md`.
- **Decide per project:** Risk tier, engagement pattern, and accepted exclusions (Client, Project Delivery, Sales).

### 6.2 Test Data & Environments (`CORE-TDAT`)
- **Category:** Process (ISO/IEC/IEEE 29119-2)
- **What it checks:** Synthetic/anonymised/resettable test data, zero real PII in tests, edge-case fixtures, staging parity with production, preview environments, third-party sandbox limits, test secrets hygiene, environment drift, and test isolation.
- **Why it is required:** Real customer PII in dev/staging causes breach liability, while environment drift and shared mutable state cause false passes and flaky CI (`data-databases-and-test-data.md` Sec 2; `environments-configuration-and-secrets.md`).
- **When it is required:** Every project.
- **Who can do it in a small team:** Developer.
- **Evidence to attach:** Seed/fixture scripts, env config parity checklist, sandbox limit notes.
- **Candidate tools:** Faker/factory scripts, Docker Compose, ephemeral preview envs *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** `data-databases-and-test-data.md` (Sec 2); `environments-configuration-and-secrets.md` (Sec 2).
- **Decide per project:** Staging hosting model and sandbox accounts (Development with Client).

### 6.3 Automation & Build Pipeline (`CORE-TAUT`)
- **Category:** Process (DORA Continuous Testing)
- **What it checks:** Balanced automation vs. manual split, PR CI test execution, fast feedback speed, flaky-test quarantine, test maintenance, merge quality gates, test code reviewed like production code, test reporting, and automation ROI for a small team.
- **Why it is required:** DORA research shows continuous automated testing in CI/CD reduces Change Failure Rate while maintaining delivery speed (`https://dora.dev/`, accessed 2026-11-28); unmaintained flaky suites erode trust.
- **When it is required:** Every active repository beyond throwaway spikes.
- **Who can do it in a small team:** Developer + peer reviewer.
- **Evidence to attach:** CI workflow file + green PR run + test review history.
- **Candidate tools:** GitHub Actions, Playwright, Vitest/Pytest *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** DORA Test Automation (`https://dora.dev/`, Google Cloud, accessed 2026-11-28); `testing-and-quality-engineering.md`.
- **Decide per project:** CI timeout budget and E2E automation scope vs. manual QA (Development).

### 6.4 Defects, Measures & Exit Criteria (`CORE-TDEF`)
- **Category:** Process (ISO/IEC/IEEE 29119-2)
- **What it checks:** Defect logging with `P0`–`P3` severity, triage, written client acceptance of known issues, stage exit criteria, honest interpretation of coverage metrics (coverage shows executed lines, not assertion quality), production defect-escape tracking, test reports, and retrospective learning.
- **Why it is required:** Prevents shipping unacknowledged `P0`/`P1` defects and ensures escaped bugs become permanent regression tests (`testing-and-quality-engineering.md` Sec 2; `06-engineering-improvement/retrospective-and-root-cause-learning.md`).
- **When it is required:** Every project.
- **Who can do it in a small team:** Developer + Project Delivery + Client (known-issue sign-off).
- **Evidence to attach:** Defect triage log, exit criteria checklist, and post-incident escape review.
- **Candidate tools:** GitHub Issues / Linear, CI test summary *(candidate examples, not decisions)*.
- **Standard or source reference:** `testing-and-quality-engineering.md` (Sec 2); `06-engineering-improvement/retrospective-and-root-cause-learning.md`.
- **Decide per project:** Release exit thresholds and acceptable known-issue waivers (Client and Project Delivery).

### 6.5 Testing in Production & Operation (`CORE-TPRD`)
- **Category:** Process (Google SRE)
- **What it checks:** Post-deploy smoke checks, synthetic monitoring, canary/shadow releases, feature flags, alert-firing tests, backup restore drills, failure drills, rollback rehearsal, and post-release verification.
- **Why it is required:** Pre-production environments cannot fully replicate live traffic and config; progressive delivery and live alert verification limit blast radius (`Google SRE`, `https://sre.google/`, accessed 2026-11-28).
- **When it is required:** Smoke checks, alert-firing test, and post-release check on every production deploy; canary/failure drills per risk tier.
- **Who can do it in a small team:** Developer / release owner.
- **Evidence to attach:** Post-deploy smoke output, alert-test screenshot, rollback rehearsal log.
- **Candidate tools:** Uptime/synthetic monitors, feature-flag platforms *(candidate examples, not decisions; time-sensitive: verify before adoption)*.
- **Standard or source reference:** Google SRE (`https://sre.google/`, Google, accessed 2026-11-28); `09-release-readiness-and-deployment.md`.
- **Decide per project:** Post-launch watch window and canary/drill scope (Development with Project Delivery).

### 6.6 Roles, Independence & AI-Assisted Test Generation (`CORE-TROL`)
- **Category:** Process
- **What it checks:** Single-developer limits & self-testing mitigations, second-person peer review across our 20-member team, client UAT role, when to engage specialists (security, accessibility, performance), AI-assisted test generation rules (human review, avoiding mirror-the-code tautologies, zero client data in AI tools), and keeping testing skills current.
- **Why it is required:** Authors share blind spots between code and tests they wrote; AI-generated tests that merely mirror implementation bugs create false confidence (`code-quality-and-review.md`; `ai-assisted-development.md`).
- **When it is required:** Every project.
- **Who can do it in a small team:** Second engineer across squads (or solo fallback + Client UAT for single-dev micro-engagements); specialist when high-risk/regulated.
- **Evidence to attach:** PR review trail, UAT sign-off, and AI-test review confirmation.
- **Candidate tools:** PR templates, specialist audit engagements *(candidate examples, not decisions)*.
- **Standard or source reference:** `code-quality-and-review.md` (Sec 2); `ai-assisted-development.md` (Sec 2).
- **Decide per project:** Specialist budget and solo-fallback approval if single-developer (Project Delivery and Founders).
