---
title: "Criteria: Part 1 — Strategy and Risk (CORE-TSTR)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../testing-matrix.md"
  - "../../../01-engineering-governance/project-risk-and-tailoring.md"
  - "../../../03-delivery-lifecycle/05-feasibility-estimation-and-planning.md"
  - "../../../04-engineering-standards/testing-and-quality-engineering.md"
---

# Criteria: Part 1 — Strategy and Risk (`CORE-TSTR`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TSTR.01`–`CORE-TSTR.06` (including the Proposed Minimum Test Set). Not approved agency policy until marked `status: approved`.

---

### CORE-TSTR.01 - Test strategy and plan written from project risks and acceptance criteria, recording which matrix test types apply
- **Tag:** M — Ensures testing scope matches real business/technical risks rather than ad-hoc end-of-sprint checks.
- **Why required:** Without an explicit test plan tied to risk tier and acceptance criteria, critical areas (integrations, permissions, backups) get skipped under deadline pressure (`ISO/IEC/IEEE 29119-2`).
- **Satisfied when:** A concise test plan document in the project repo/tracker lists the project risk tier, active matrix flags, applicable test types from `testing-matrix.md` (including the Proposed Minimum Test Set), and named squad QA/review owners.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** ISO/IEC/IEEE 29119-2 Test Planning Process (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Project risk tier and active test-matrix flags (Project Delivery and Development).
- **N/A when:** Never N/A for client or production deliverables.
- **See also:** Connects to `CORE-TSTR.04` (exclusions) and `testing-matrix.md` Sec 1.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/project-risk-and-tailoring.md` (Sec 2); `04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-TSTR.02 - Testing effort estimated as an explicit input to project scoping (Sales owns the commercial proposal)
- **Tag:** M — Prevents QA, staging UAT, and non-functional testing from being squeezed out by unbudgeted engineering estimates.
- **Why required:** Estimating only coding hours leaves zero budget for integration tests, accessibility walkthroughs, or staging bug-fix cycles, causing rushed launches (`05-feasibility-estimation-and-planning.md` Sec 2).
- **Satisfied when:** Engineering WBS/estimation notes explicitly include line items for automated testing, staging QA, and UAT/remediation support before Sales finalizes the commercial proposal.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Commercial pricing, buffer, and SOW scope boundaries (Sales and Project Delivery).
- **N/A when:** Internal non-commercial spikes or pre-sales prototypes with no commercial SOW.
- **See also:** Connects to `03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2); category boundary with Sales (`README.md`). Confidence: `REPO`.

### CORE-TSTR.03 - Entry and exit criteria defined per project stage, including who signs off each gate
- **Tag:** M — Prevents incomplete or unverified builds from advancing into client UAT or production deployment.
- **Why required:** Without explicit entry/exit criteria, builds with broken migrations or open critical bugs waste client UAT time and cause launch-day rollbacks (`08-verification-and-client-acceptance.md`).
- **Satisfied when:** The test plan defines entry criteria for staging/UAT (e.g., CI green, seed data loaded) and exit criteria for production release (`CORE-TDEF.02`), naming the Development and Project Delivery/Client sign-off approvers.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** ISO/IEC/IEEE 29119-2 Test Management Process (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Specific stage gates and named client/delivery approver (Project Delivery and Client).
- **N/A when:** Never N/A for production releases.
- **See also:** Connects to `CORE-TDEF.02` and `01-engineering-governance/review-gates-and-evidence.md`.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/review-gates-and-evidence.md` (Sec 2); `03-delivery-lifecycle/08-verification-and-client-acceptance.md`. Confidence: `REPO`.

### CORE-TSTR.04 - Deliberately untested areas and accepted risks recorded in writing with the client
- **Tag:** M — Protects both the client and agency from misunderstanding what was knowingly deferred (especially on MVPs/prototypes).
- **Why required:** Skipping load tests, multi-browser checks, or automated E2E on a tight MVP without written acknowledgment turns an intentional trade-off into a post-launch defect dispute.
- **Satisfied when:** Every deferred or skipped test area from `testing-matrix.md` is listed in the project decisions/release note alongside the specific risk accepted, confirmed in writing by the client or Project Delivery.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** none
- **Decide per project:** Which optional or deferred checks are knowingly excluded and accepted (Client and Project Delivery).
- **N/A when:** Zero matrix-required tests are deferred or excluded.
- **See also:** Connects to `CORE-TSTR.01` and `01-engineering-governance/exceptions-and-escalation.md`.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/exceptions-and-escalation.md` (Sec 2); `05-engagement-patterns/prototypes-and-proofs-of-concept.md`. Confidence: `REPO`.

### CORE-TSTR.05 - Requirement-to-test traceability links each acceptance criterion to verifying tests
- **Tag:** M — Confirms no agreed acceptance criterion was forgotten before client UAT.
- **Why required:** Even high unit-test counts can leave entire user-facing acceptance criteria unverified if nobody maps requirements to test cases (`03-delivery-lifecycle/02-discovery-and-requirements.md`).
- **Satisfied when:** A lightweight traceability table (in the test plan or issue tracker) maps every acceptance criterion ID/story to at least one automated test ID or documented manual/UAT verification step.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISO/IEC/IEEE 29119-2 (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Traceability granularity (story-level vs. individual acceptance-criterion level) (Development with Project Delivery).
- **N/A when:** Exploratory spikes with no formal acceptance criteria.
- **See also:** Connects to `CORE-TLVL.06` (UAT).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2); `04-engineering-standards/validation-across-lifecycle.md`. Confidence: `REPO`.

### CORE-TSTR.06 - Test strategy tailored explicitly for the active engagement pattern (prototype, takeover, migration, maintenance, hotfix, or exit)
- **Tag:** M — Applies the right-sized verification focus (e.g., characterization tests for takeovers, parity tests for migrations) instead of one-size-fits-all testing.
- **Why required:** Applying greenfield-only test assumptions to a legacy takeover or emergency hotfix either stalls urgent fixes or misses legacy behavior regressions (`05-engagement-patterns/`).
- **Satisfied when:** The test plan names the active engagement pattern from `testing-matrix.md` Sec 3 and applies its pattern-specific checks (e.g., `CORE-TDES.05` for takeovers, `CORE-TQLT.04` / parity checks for migrations, `CORE-TCHG.03` for hotfixes).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Active engagement pattern classification (Project Delivery and Development).
- **N/A when:** Never N/A (every project maps to an engagement pattern).
- **See also:** Connects to `testing-matrix.md` Sec 3 and `05-engagement-patterns/README.md`.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/README.md`. Confidence: `REPO`.
