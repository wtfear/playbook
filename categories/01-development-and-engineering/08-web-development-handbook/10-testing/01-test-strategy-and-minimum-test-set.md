---
title: "Test Strategy and Minimum Test Set"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# Test Strategy and Minimum Test Set

## 1. Purpose & Scope
Focus QA and engineering effort on the highest-risk journeys without pointless coverage theater.

## 2. Roles & Handoffs
QA / Tech Lead defines test plan; Developers write automated tests; QA executes exploratory/E2E.

## 3. When It Applies
All projects (scaled by Risk Tier 1/2/3).

## 4. Core Standards & Rules
- Do not invent arbitrary agency-wide percentage coverage mandates; test critical business logic and journeys.
- Every project defines its minimum test set in the Test Plan Template before build completes.

## 5. Practical Steps
1. Classify project risk tier and list critical journeys.
2. Assign each journey to unit, integration, E2E, or manual verification.

## 6. Verification Criteria
- [ ] Test Plan created and approved before feature freeze.

## 7. Evidence & Artifacts
- Completed Test Plan from template.

## 8. Common Pitfalls & Open Questions
- Writing 95% unit-test coverage on trivial getters while zero tests cover checkout.

## Verification Checkbook (`WEB-TST` — 19 items)

- [ ] **M** `WEB-TST.01` Test plan derived from acceptance criteria and risks. *Verify:* plan.
- [ ] **M** `WEB-TST.02` Critical logic covered by automated unit tests (pricing, permissions, payments, dates). *Verify:* test run.
- [ ] **M** `WEB-TST.03` Component integration tested, including database and outside services. *Verify:* test run.
- [ ] **M** `WEB-TST.04` Critical journeys tested end to end. *Verify:* test run.
- [ ] **M** `WEB-TST.05` Browser, device, and screen-size testing on the agreed list. *Verify:* matrix.
- [ ] **M** `WEB-TST.06` Forms tested with valid, invalid, empty, long, and unexpected input. *Verify:* results.
- [ ] **M** `WEB-TST.07` Accessibility tests: automated scan plus keyboard walkthrough. *Verify:* reports.
- [ ] **M** `WEB-TST.08` Redirect, 404, and error pages tested. *Verify:* results.
- [ ] **M** `WEB-TST.09` Security checks run (dependency, secret, header, access-control tests). *Verify:* reports.
- [ ] **M** `WEB-TST.10` Smoke tests defined for use after each deploy. *Verify:* smoke list.
- [ ] **M** `WEB-TST.11` Regression run before each release. *Verify:* results.
- [ ] **M** `WEB-TST.12` Test data synthetic or anonymised; test environment matches production. *Verify:* data and configuration review.
- [ ] **M** `WEB-TST.13` Bugs recorded with severity; known issues accepted by the client in writing. *Verify:* issue list.
- [ ] **C:ACCOUNTS** `WEB-TST.14` Permission tests for each role, including ID tampering. *Verify:* results.
- [ ] **C:PAY** `WEB-TST.15` Payment scenarios tested, including repeats and webhook replay. *Verify:* results.
- [ ] **C:MULTITENANT** `WEB-TST.16` Cross-tenant tests. *Verify:* results.
- [ ] **C:EMAIL** `WEB-TST.17` Email delivery tested in major mail clients and spam folders. *Verify:* results.
- [ ] **C:MIGRATION** `WEB-TST.18` Redirect map and content parity tested against the old site. *Verify:* results.
- [ ] **O** `WEB-TST.19` Automated end-to-end suite in the pipeline; visual regression; exploratory session by someone who did not build it. *Verify:* pipeline and notes.
