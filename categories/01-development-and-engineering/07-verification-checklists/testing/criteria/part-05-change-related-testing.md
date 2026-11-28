---
title: "Criteria: Part 5 — Change-Related Testing (CORE-TCHG)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/ci-cd-and-release-engineering.md"
  - "../../../03-delivery-lifecycle/09-release-readiness-and-deployment.md"
---

# Criteria: Part 5 — Change-Related Testing (`CORE-TCHG`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TCHG.01`–`CORE-TCHG.07`. Not approved agency policy until marked `status: approved`.

---

### CORE-TCHG.01 - Smoke test passes on every staging and production deployment
- **Tag:** M — Catches broken deployments, missing env vars, or startup crashes within minutes of deploy.
- **Why required:** Even when CI passes, bad environment secrets, DNS issues, or reverse-proxy rules can render a freshly deployed environment unusable (`ci-cd-and-release-engineering.md` Sec 3).
- **Satisfied when:** Automated or documented smoke checks (health endpoint `200`, primary landing/login render, DB connectivity) execute and pass after every deploy to staging and production.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 3–5).
- **Decide per project:** Core smoke endpoints/flows per application (Development).
- **N/A when:** Never N/A for deployed applications.
- **See also:** Connects to `CORE-TPRD.01`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 3–5); `03-delivery-lifecycle/09-release-readiness-and-deployment.md`. Confidence: `REPO`.

### CORE-TCHG.02 - Confirmation (retest) verifies every resolved defect using the original failing scenario before closure
- **Tag:** M — Proves the exact reported bug is actually fixed rather than masked or partially addressed.
- **Why required:** Closing defect tickets based solely on developer intent without re-running the failing input leaves broken edge cases in production (`ISTQB CTFL v4.0` Ch. 2).
- **Satisfied when:** Each resolved defect ticket links to a new/updated regression test or staging retest log showing the exact original reproduction steps now pass, verified by someone other than the fixer where possible.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISTQB CTFL v4.0 Ch. 2 Confirmation Testing (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** none
- **N/A when:** Never N/A when bugs are fixed.
- **See also:** Connects to `CORE-TDEF.01` and `CORE-TDEF.03`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2, "Bug reproduction standards"); ISTQB CTFL v4.0. Confidence: `REPO`.

### CORE-TCHG.03 - Targeted sanity checks pass on hotfixes and minor configuration patches
- **Tag:** M — Confirms urgent small changes work in the touched module before broader regression or rollout.
- **Why required:** Emergency hotfixes and config tweaks under time pressure frequently introduce obvious typos or broken adjacent paths if not sanity-checked (`05-engagement-patterns/emergency-fixes.md`).
- **Satisfied when:** The hotfix/patch PR records targeted verification of the modified flow and immediate neighbors in staging (or canary) before promotion, plus dual-merge back to main.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Reference values:** `05-engagement-patterns/emergency-fixes.md` (Sec 2).
- **Decide per project:** none
- **N/A when:** Full release cycles where full regression (`CORE-TCHG.04`) already runs immediately.
- **See also:** Connects to `05-engagement-patterns/emergency-fixes.md`.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 2). Confidence: `REPO`.

### CORE-TCHG.04 - Risk-selected regression suite passes before every release and after every dependency or framework upgrade
- **Tag:** M — Prevents code edits or package updates from silently breaking previously working features.
- **Why required:** Shared utilities, ORM upgrades, and framework patches routinely cause unintended side effects in distant features (`ISTQB CTFL v4.0` Ch. 2; `dependencies-and-software-supply-chain.md`).
- **Satisfied when:** Automated regression tests (plus risk-selected manual flows for unautomated critical paths) pass on the release candidate and on dependency/framework upgrade PRs before merging/deploying.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISTQB CTFL v4.0 Ch. 2 Regression Testing (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy); DORA (`https://dora.dev/`, Google Cloud, accessed 2026-11-28).
- **Decide per project:** Regression scope for manual flows vs. automated CI suite (Development).
- **N/A when:** Initial throwaway prototype with no prior release baseline.
- **See also:** Connects to `CORE-TDEF.03` (escaped bugs added to regression).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2); `testing-and-quality-engineering.md`. Confidence: `REPO`.

### CORE-TCHG.05 - Data migration forward execution and rollback rehearsed on production-sized anonymised data
- **Tag:** C:DB — Prevents schema migrations from locking production tables, timing out, or failing irreversibly during deploy.
- **Why required:** Migrations tested only on 10-row dev seeds fail on million-row tables, null edge cases, or foreign-key constraints in production (`09-release-readiness-and-deployment.md` Sec 2).
- **Satisfied when:** Forward migration and rollback steps run cleanly on a production-sized anonymised staging copy, recording execution time and post-migration data integrity checks.
- **Evidence:** Database schema/migration file and PR review or query-plan verification.
- **Reference values:** `03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2); `data-databases-and-test-data.md` (Sec 2).
- **Decide per project:** Acceptable migration window and expand-and-contract zero-downtime requirement (Development with Project Delivery).
- **N/A when:** `DB` flag is off or release contains zero schema/data migrations.
- **See also:** Connects to `CORE-TDAT.01` and `CORE-TPRD.02`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2); `data-databases-and-test-data.md`. Confidence: `REPO`.

### CORE-TCHG.06 - In-place installation and upgrade from prior release version verified without local data loss
- **Tag:** C:MOBILE — Protects users upgrading an installed mobile/desktop app from crashes or wiped local databases.
- **Why required:** Installed client apps keep local SQLite/preferences state across releases; untested local schema migrations crash on launch after store updates (`mobile-applications.md`).
- **Satisfied when:** Installing the prior release version with populated local data and upgrading in place to the release candidate succeeds with all user state preserved, verified on physical test devices/VMs.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISO/IEC 25010:2023 Flexibility (*Installability*) (`https://www.iso.org/standard/78176.html`, ISO/IEC, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Oldest prior version tested for in-place upgrade (Development).
- **N/A when:** `MOBILE` (and `DESKTOP`) flags are off (server-hosted web apps).
- **See also:** Connects to `CORE-TDOM.07` (desktop packaging/auto-update).
- **Basis:** `GAP: repo is silent` on local mobile/desktop upgrade-migration testing; verified at ISO/IEC 25010:2023 (*Installability*). Confidence: `EXTERNAL`.

### CORE-TCHG.07 - Backward compatibility verified against the oldest supported API consumer or mobile app version
- **Tag:** C:PUBLICAPI — Prevents backend releases from breaking external partner integrations or older mobile binaries still in users' hands.
- **Why required:** Mobile users and API partners do not upgrade instantaneously; removing fields or changing endpoint semantics breaks live clients (`api-and-integration-engineering.md` Sec 2).
- **Satisfied when:** Automated API/contract tests run against the oldest supported consumer/app version (or documented deprecation policy) and pass before backend deployment.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/api-and-integration-engineering.md` (Sec 2, versioning).
- **Decide per project:** Minimum supported API/app version window and deprecation notice period (Development with Client).
- **N/A when:** `PUBLICAPI` and `MOBILE` flags are off and only a single synchronized frontend consumes the backend.
- **See also:** Connects to `CORE-TLVL.04` (contract testing).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2); `02-service-specialties/mobile-applications.md`. Confidence: `REPO`.
