---
title: "Criteria: Part 10 — Defects, Measures and Exit Criteria (CORE-TDEF)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
  - "../../../06-engineering-improvement/retrospective-and-root-cause-learning.md"
---

# Criteria: Part 10 — Defects, Measures and Exit Criteria (`CORE-TDEF`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TDEF.01`–`CORE-TDEF.04`. Not approved agency policy until marked `status: approved`.

---

### CORE-TDEF.01 - Defects logged with reproduction steps, environment, and `P0`–`P3` severity, and triaged before release
- **Tag:** M — Prevents critical bugs from being buried in chat threads or misprioritized during release crunch.
- **Why required:** Unlogged or poorly described bugs waste debugging time and slip into production; standardized `P0`–`P3` triage lets Engineering and Project Delivery decide release blockers objectively (`testing-and-quality-engineering.md` Sec 2).
- **Satisfied when:** Every defect found in QA/UAT is logged in the issue tracker with steps to reproduce, environment/build version, expected vs. actual result, and `P0`–`P3` severity (`P0` Critical, `P1` Major, `P2` Minor, `P3` Cosmetic), and triaged prior to release.
- **Evidence:** Monitoring/alert configuration or staging telemetry/log screenshot.
- **Reference values:** `04-engineering-standards/testing-and-quality-engineering.md` (Sec 2, "Defect Classification & Triage Rubric").
- **Decide per project:** Triage cadence and defect-tracker workflow (Project Delivery and Development).
- **N/A when:** Never N/A when defects are discovered during testing.
- **See also:** Connects to `CORE-TCHG.02` (confirmation retest).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TDEF.02 - Stage exit criteria met (zero open `P0`/`P1` defects) or known issues explicitly accepted by the client in writing
- **Tag:** M — Prevents launching broken core functionality or creating post-launch disputes over known minor defects.
- **Why required:** Shipping with unacknowledged `P0`/`P1` bugs causes immediate customer failures, while shipping known `P2`/`P3` polish items without written client acknowledgment creates warranty disputes (`08-verification-and-client-acceptance.md`).
- **Satisfied when:** Pre-release triage report shows zero open `P0`/`P1` defects, and any deferred `P2`/`P3` known issues are listed with target follow-up status and accepted in writing by the client alongside UAT sign-off (`CORE-TLVL.06`).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `04-engineering-standards/testing-and-quality-engineering.md` (Sec 2); `ISO/IEC/IEEE 29119-2` (`https://www.iso.org/`, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether any `P1` workaround exception can ever be waived by client sign-off (Client and Project Delivery).
- **N/A when:** Never N/A for production launches.
- **See also:** Connects to `CORE-TSTR.03` and `CORE-TLVL.06`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2); `testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TDEF.03 - Production defect escapes tracked and converted into permanent regression tests during post-incident review
- **Tag:** M — Stops the same production bug from recurring on future releases and feeds continuous improvement.
- **Why required:** Fixing a live bug with a quick patch without adding a regression test leaves the codebase vulnerable to re-introducing the exact same failure (`retrospective-and-root-cause-learning.md` Sec 2).
- **Satisfied when:** Every `P0`/`P1` production escape is tagged in the tracker, reviewed in post-incident/retrospective notes, and paired with an automated regression test (or documented manual check) before closing the follow-up.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `06-engineering-improvement/retrospective-and-root-cause-learning.md` (Sec 2); `06-engineering-improvement/delivery-and-quality-measures.md` (Change Failure Rate).
- **Decide per project:** Severity threshold triggering formal escape post-mortem (Development with Project Delivery).
- **N/A when:** Pre-launch projects with zero production releases yet (apply post-launch).
- **See also:** Connects to `CORE-TCHG.02` and `CORE-TCHG.04`.
- **Basis:** `categories/01-development-and-engineering/06-engineering-improvement/retrospective-and-root-cause-learning.md` (Sec 2); `delivery-and-quality-measures.md`. Confidence: `REPO`.

### CORE-TDEF.04 - Code coverage reviewed as a diagnostic aid (recognizing coverage measures executed lines, not assertion strength)
- **Tag:** O — Highlights untested branches in critical modules without encouraging vanity 100% coverage gaming.
- **Why worth doing:** Helps engineers spot uncovered error paths in pricing/auth modules while avoiding meaningless tests written just to hit a percentage.
- **Do it when:** Reviewing test completeness on critical business logic or core backend services (`CORE-TLVL.01`).
- **Satisfied when:** Coverage report is inspected on critical modules to identify untested branches/error paths rather than enforcing an arbitrary global percentage gate.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `CORE-TLVL.01` and `04-engineering-standards/testing-and-quality-engineering.md` (Sec 2, "Meaningful test coverage over arbitrary vanity metrics").
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.
