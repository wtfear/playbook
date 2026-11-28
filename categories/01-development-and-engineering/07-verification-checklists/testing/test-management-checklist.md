---
title: "Testing Checklist: Test Management, Static Testing and Acceptance (TST-MGT)"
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
  - "../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
---

# Testing Checklist: Test Management, Static Testing & Acceptance (`TST-MGT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until marked `status: approved`.

**How to perform:** Run static reviews/linters before dynamic execution, agree measurable targets and synthetic data upfront, isolate test environments from production, quarantine flaky tests, triage defects (`P0`–`P3`), enforce independent review across our 20-member team, and obtain signed UAT before go-live.

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`08-verification-and-client-acceptance.md`](../../03-delivery-lifecycle/08-verification-and-client-acceptance.md) (Sec 2), [`code-quality-and-review.md`](../../04-engineering-standards/code-quality-and-review.md) (Sec 2).

- [ ] **M** `TST-MGT.01` **Strategy & Plan:** Test plan derived from acceptance criteria and project risk tier, recording which matrix test types apply (`CORE-TST.01`)
- [ ] **M** `TST-MGT.02` **Agreed Targets:** Measurable targets agreed per project before testing (performance budgets, supported browsers/devices, AI pass criteria, recovery targets)
- [ ] **M** `TST-MGT.03` **Static Reviews:** Requirements/acceptance criteria and architecture/design reviewed before build, plus peer PR code review (`CORE-ARC.13`, `CORE-ENV.10`)
- [ ] **M** `TST-MGT.04` **Static Analysis:** Automated formatting, strict linting, and static type checking pass in CI before merge
- [ ] **M** `TST-MGT.05` **Environment Parity & Isolation:** Test/staging environments mirror production config and are isolated from live data, live payment keys, and real outbound messaging
- [ ] **M** `TST-MGT.06` **Synthetic & Resettable Data:** Test and seed data is synthetic or anonymised (zero real customer PII) and resettable between test runs (`CORE-TST.10`, `MOD-DB.12`)
- [ ] **M** `TST-MGT.07` **Determinism & Flaky Control:** Automated tests are isolated and deterministic; flaky tests are quarantined or fixed rather than re-run blindly
- [ ] **M** `TST-MGT.08` **Defect Triage:** Bugs recorded with reproduction steps, environment, and `P0`–`P3` severity (`P0` Critical, `P1` Major, `P2` Minor, `P3` Cosmetic)
- [ ] **M** `TST-MGT.09` **Exit Criteria & Known Issues:** Zero open `P0`/`P1` defects at release, and any known lower-severity issues accepted in writing by the client (`CORE-TST.09`)
- [ ] **M** `TST-MGT.10` **Independence (20-Member Team):** Exploratory and pre-release checks run by someone other than the code author (or under the documented solo-engineer fallback for rare single-dev micro-engagements)
- [ ] **M** `TST-MGT.11` **Client Acceptance (UAT):** Client verifies staging against acceptance criteria, confirms copy/legal/notifications, and records written sign-off (`CORE-UAT.01`–`06`)
- [ ] **M** `TST-MGT.12` **Traceability & Engagement Tailoring:** Test cases trace to acceptance criteria; any knowingly skipped tests on prototypes/takeovers are documented in writing
- [ ] **O** `TST-MGT.13` **CI Speed & Coverage Quality:** Unit suite stays fast (< 60s target) and coverage reports are reviewed for missing assertions rather than vanity percentage targets
