---
title: "Criteria: Part 9 — Automation and Build Pipeline (CORE-TAUT)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../../04-engineering-standards/ci-cd-and-release-engineering.md"
---

# Criteria: Part 9 — Automation and Build Pipeline (`CORE-TAUT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TAUT.01`–`CORE-TAUT.05`. Not approved agency policy until marked `status: approved`.

---

### CORE-TAUT.01 - Automated vs. manual test split decided per project based on stability, risk, and maintenance cost
- **Tag:** M — Prevents wasting agency hours automating volatile throwaway UI while leaving critical logic unautomated.
- **Why required:** Automating rapidly shifting prototypes or complex visual polish drains budget, whereas leaving core calculations/auth manual slows every release (`testing-and-quality-engineering.md` Sec 2; `DORA`).
- **Satisfied when:** The project test plan (`CORE-TSTR.01`) explicitly records which test layers are automated in CI (e.g., critical unit/integration/smoke) vs. executed manually (e.g., exploratory, visual/AT walkthroughs).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** DORA Test Automation capability (`https://dora.dev/`, Google Cloud, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Automated E2E scope vs. manual QA scope based on project lifespan and budget (Development with Project Delivery).
- **N/A when:** Throwaway 1-week POCs with zero ongoing maintenance.
- **See also:** Connects to `CORE-TSTR.01` and `CORE-TLVL.05`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2); DORA. Confidence: `REPO`.

### CORE-TAUT.02 - Automated test suites run in CI as merge quality gates with test results reported on pull requests
- **Tag:** M — Catches broken tests before code reaches shared branches (`main` / `staging`).
- **Why required:** Tests that only run locally on a developer's laptop get skipped under deadline pressure and fail to protect shared branches (`ci-cd-and-release-engineering.md` Sec 2–3).
- **Satisfied when:** CI workflow runs unit/integration/static gates automatically on every PR, reports pass/fail status on the PR, and branch protection blocks merging on failing checks.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** DORA Continuous Delivery & Test Automation (`https://dora.dev/`, Google Cloud, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which slower suites (e.g., full E2E) run per PR vs. on merge to staging (Development).
- **N/A when:** No-code configurations with zero executable test suites (note `N/A` reason).
- **See also:** Connects to `CORE-TSTA.02` and `04-engineering-standards/ci-cd-and-release-engineering.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2–3); DORA. Confidence: `REPO`.

### CORE-TAUT.03 - Flaky tests are quarantined or fixed immediately rather than ignored or re-run blindly
- **Tag:** M — Preserves team trust in CI gates so engineers do not ignore real failures.
- **Why required:** When CI fails intermittently on timing/shared-state flakes, developers start hitting "re-run" blindly and miss genuine regressions (`testing-and-quality-engineering.md` Sec 2, "Test isolation and determinism").
- **Satisfied when:** CI test logs show zero unaddressed recurring flaky tests; any test exhibiting non-deterministic failure is either fixed for isolation or quarantined with a tracked issue ticket for remediation.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** `04-engineering-standards/testing-and-quality-engineering.md` (Sec 2).
- **Decide per project:** Quarantine SLA / tracking label in the issue tracker (Development).
- **N/A when:** Projects with zero automated test suites.
- **See also:** Connects to `CORE-TDAT.01` (resettable state).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TAUT.04 - Test code is peer-reviewed and maintained under the same quality standards as production code
- **Tag:** M — Prevents brittle, unreadable, or false-passing test suites from rotting over time.
- **Why required:** Unreviewed test code often contains empty assertions, hardcoded sleeps, or skipped cases that create false confidence (`code-quality-and-review.md` Sec 2).
- **Satisfied when:** PR reviews check test assertions, edge-case coverage, and absence of hardcoded waits/skipped assertions (`CORE-TSTA.04`) alongside production diffs.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/code-quality-and-review.md` (Sec 2).
- **Decide per project:** none
- **N/A when:** Projects with zero automated test files.
- **See also:** Connects to `CORE-TSTA.04` and `CORE-TROL.03` (AI-generated test review).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/code-quality-and-review.md` (Sec 2). Confidence: `REPO`.

### CORE-TAUT.05 - CI suite execution time tracked so developer PR feedback stays fast
- **Tag:** O — Prevents slow 30-minute PR queues from stalling a 20-member team's delivery velocity.
- **Why worth doing:** Fast feedback loops encourage engineers to run tests frequently (`testing-and-quality-engineering.md` Sec 2 notes < 60s target for unit suites).
- **Do it when:** CI PR checks begin taking noticeably longer as the test suite grows.
- **Satisfied when:** CI job timings are visible in workflow logs and slow integration/E2E suites are split from fast PR unit/lint checks.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `CORE-TAUT.02` and `04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2, "Fast PR CI").
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2); `ci-cd-and-release-engineering.md`. Confidence: `REPO`.
