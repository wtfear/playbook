---
title: "Criteria: Part 7 — Test Design Techniques (CORE-TDES)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../../04-engineering-standards/reliability-and-resilience.md"
  - "../../../05-engagement-patterns/existing-project-takeovers.md"
---

# Criteria: Part 7 — Test Design Techniques (`CORE-TDES`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TDES.01`–`CORE-TDES.06` (aligned to **ISO/IEC/IEEE 29119-4**). Not approved agency policy until marked `status: approved`.

---

### CORE-TDES.01 - Input validation and rules tested using equivalence partitioning, boundary values, decision tables, and negative cases
- **Tag:** M — Catches off-by-one bugs, missing rule combinations, and unexpected/malicious inputs systematically with minimal test cases.
- **Why required:** Ad-hoc happy-path inputs miss `<` vs. `<=` boundary errors, invalid input partitions, and multi-condition pricing/discount combinations (`ISO/IEC/IEEE 29119-4`; `validation-across-lifecycle.md`).
- **Satisfied when:** Unit/integration tests for forms, APIs, and business rules include valid/invalid equivalence classes, boundary values (`min-1`, `min`, `max`, `max+1`), decision-table rule combinations, and negative/malformed payloads.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISO/IEC/IEEE 29119-4 Test Design Techniques (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Critical rule tables and validation bounds per domain (Development).
- **N/A when:** Purely static sites with zero forms, APIs, or conditional business rules.
- **See also:** Connects to `CORE-TLVL.01` and `CORE-TDAT.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2); ISO/IEC/IEEE 29119-4. Confidence: `REPO`.

### CORE-TDES.02 - Stateful workflows (orders, trials, subscriptions, auth) tested across valid and invalid state transitions
- **Tag:** M — Prevents illegal state jumps (e.g., cancelled order marked shipped, expired trial accessing paid routes).
- **Why required:** State machines frequently break on out-of-order events, double-transitions, or invalid backward transitions (`ISO/IEC/IEEE 29119-4` State Transition Testing).
- **Satisfied when:** Tests cover every valid state transition AND negative tests confirm invalid/out-of-order state transitions are rejected cleanly without corrupting state.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** ISO/IEC/IEEE 29119-4 State Transition Testing (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** State machine diagrams per entity (`order`, `subscription`, `account`) (Development).
- **N/A when:** Stateless apps with zero multi-state entity lifecycles.
- **See also:** Connects to `CORE-TLVL.01`.
- **Basis:** `GAP: repo is silent` on explicit state-transition test coverage; verified at ISO/IEC/IEEE 29119-4. Confidence: `EXTERNAL`.

### CORE-TDES.03 - Concurrency/race conditions, retry idempotency, and time-dependent boundaries (DST, month-end, leap year) tested
- **Tag:** C:PAY — Prevents double-spends, oversold inventory, duplicate webhook actions, and daylight-saving schedule bugs.
- **Why required:** Sequential tests miss parallel-request race conditions, duplicate retries, and midnight/DST/month-end date math bugs (`reliability-and-resilience.md` Sec 2).
- **Satisfied when:** Automated tests fire concurrent parallel requests (verifying locking/idempotency prevents duplicates/overselling) and mock clock boundaries (UTC midnight, DST transition, Feb 29/month-end) where schedules or billing depend on dates.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/reliability-and-resilience.md` (Sec 2, "Idempotency").
- **Decide per project:** Specific race-prone endpoints and time-zone rules per domain (Development).
- **N/A when:** `PAY`, `OFFLINE`, `RECORDS`, `SCHEDULED`, and `INTEGRATIONS` flags are all off (stateless read-only apps).
- **See also:** Connects to `CORE-TDOM.01` and `CORE-TDOM.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2); `e-commerce-and-transactional-web.md`. Confidence: `REPO`.

### CORE-TDES.04 - Time-boxed exploratory testing executed with written charters by someone other than the primary author
- **Tag:** M — Uncovers usability traps, broken edge flows, and unanticipated interactions that scripted tests miss.
- **Why required:** Automated scripts only check what the author anticipated; across our 20-member team, a second squad member exploring unscripted user flows catches real-world UX and state bugs (`testing-and-quality-engineering.md`).
- **Satisfied when:** A brief exploratory charter note (target area, time-box, tester name != primary author, or solo fallback note) records findings and logged defects prior to release.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** ISO/IEC/IEEE 29119-4 Exploratory Testing (`https://www.iso.org/`, ISO/IEC/IEEE, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Charter duration and focus areas per release (Project Delivery with Development).
- **N/A when:** Purely headless internal scripts with zero interactive user flows (note `N/A` reason).
- **See also:** Connects to `CORE-TROL.01`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2); ISO/IEC/IEEE 29119-4. Confidence: `REPO`.

### CORE-TDES.05 - Characterisation tests capture existing observable behavior before modifying untested legacy code
- **Tag:** C:TAKEOVER — Prevents silent regressions when refactoring or rescuing inherited codebases that lack test suites.
- **Why required:** Modifying undocumented legacy code without first pinning its current input/output behavior breaks hidden business rules (`05-engagement-patterns/existing-project-takeovers.md`).
- **Satisfied when:** Characterization/golden-master tests pass against the untouched legacy module before refactoring begins and continue passing after changes.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `05-engagement-patterns/existing-project-takeovers.md` (Sec 2).
- **Decide per project:** Legacy modules in scope for modification (Development).
- **N/A when:** `TAKEOVER` and `MIGRATION` flags are off (greenfield build).
- **See also:** Connects to `CORE-TSTR.06`.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 2); `modernization-and-migrations.md`. Confidence: `REPO`.

### CORE-TDES.06 - Pairwise combinatorial, property-based, or mutation testing applied to high-risk calculation engines
- **Tag:** O — Uncovers subtle edge cases in multi-parameter configurations or verifies test-suite assertion strength.
- **Why worth doing:** Hand-picked examples miss rare parameter interactions and weak assertions in complex billing, tax, or parser logic.
- **Do it when:** High-risk financial, scheduling, or configuration-matrix engines warrant deeper verification beyond standard unit tests.
- **Satisfied when:** Pairwise parameter matrix, property-based invariants, or mutation-testing report runs cleanly on the targeted calculation module.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `CORE-TLVL.01` and `CORE-TDEF.04`.
- **Basis:** `GAP: repo is silent` on property-based/mutation/pairwise testing; `reasoning (not sourced)`. Confidence: `EXTERNAL`.
