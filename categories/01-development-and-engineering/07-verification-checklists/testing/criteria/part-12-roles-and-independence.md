---
title: "Criteria: Part 12 — Roles and Independence (CORE-TROL)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/code-quality-and-review.md"
  - "../../../04-engineering-standards/ai-assisted-development.md"
  - "../../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
---

# Criteria: Part 12 — Roles and Independence (`CORE-TROL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TROL.01`–`CORE-TROL.04`, calibrated for our **20-member team** (with solo-engagement fallback). Not approved agency policy until marked `status: approved`.

---

### CORE-TROL.01 - Second-person peer review and pre-release exploratory/QA checks performed by a squad member other than the author (or via documented solo-engagement fallback)
- **Tag:** M — Mitigates author blind spots where the person who wrote a bug makes the same assumption while testing it.
- **Why required:** Self-testing misses misunderstood requirements and untested edge cases; across our 20-member team, cross-author peer review and exploratory QA catch defects before client UAT (`code-quality-and-review.md` Sec 2; `testing-and-quality-engineering.md`).
- **Satisfied when:** Git PR history shows approval by a second engineer (`CORE-TSTA.04`) and staging exploratory QA (`CORE-TDES.04`) is signed by a team member other than the primary author (or, for rare single-developer micro-engagements, the approved self-review fallback + client UAT is documented).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `04-engineering-standards/code-quality-and-review.md` (Sec 2).
- **Decide per project:** Named reviewer/QA buddy within the squad, or solo-engagement fallback approval (Development with Project Delivery).
- **N/A when:** Never N/A for production deliverables.
- **See also:** Connects to `CORE-TSTA.04` and `CORE-TDES.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/code-quality-and-review.md` (Sec 2). Confidence: `REPO`.

### CORE-TROL.02 - Client executes and signs off acceptance testing (UAT) against agreed business scenarios
- **Tag:** M — Confirms business fitness and prevents post-launch disputes over subjective expectations.
- **Why required:** Only the client can validate that implemented workflows match their real operational processes (`08-verification-and-client-acceptance.md` Sec 2).
- **Satisfied when:** Client (or designated business owner) completes staging UAT using agreed scenarios (`CORE-TLVL.06`) and records written sign-off before production launch.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2).
- **Decide per project:** Client UAT owner and review window (Project Delivery and Client).
- **N/A when:** Internal non-client tools with no external stakeholder sign-off.
- **See also:** Connects to `CORE-TLVL.06` and `CORE-TDEF.02`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `REPO`.

### CORE-TROL.03 - AI-generated tests reviewed by an engineer to ensure they verify requirements (not tautological code mirroring) with zero client data pasted into AI tools
- **Tag:** M — Prevents low-value AI-generated tests that only mirror buggy implementation logic and blocks client data leaks (`ENG-Q06`).
- **Why required:** LLM coding assistants often generate tests that assert whatever the current code happens to return rather than requirements, and pasting client data/secrets into unapproved AI tools violates privacy (`ai-assisted-development.md` Sec 2).
- **Satisfied when:** PR review confirms AI-assisted tests assert requirement invariants/edge cases (not mocked-out tautologies) and only approved AI tools (`ENG-Q06`) were used with zero client PII or secrets.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `04-engineering-standards/ai-assisted-development.md` (Sec 2); `open-questions.md` (`ENG-Q06`).
- **Decide per project:** Approved AI coding tools for the client engagement (Founders / Legal, `ENG-Q06`).
- **N/A when:** Zero AI coding tools used on the project.
- **See also:** Connects to `CORE-TSTA.04` and `CORE-TAUT.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ai-assisted-development.md` (Sec 2); `open-questions.md` (`ENG-Q06`). Confidence: `REPO`.

### CORE-TROL.04 - External specialists engaged for high-risk security, formal accessibility, or large-scale performance audits, and team testing skills refreshed
- **Tag:** O — Brings independent domain depth when regulatory, security, or scale risk exceeds internal squad capacity.
- **Why worth doing:** High-risk fintech/healthcare pen tests, formal WCAG-EM compliance audits, or extreme-scale load engineering benefit from dedicated specialists.
- **Do it when:** High-risk/enterprise/regulated projects (`REGULATED`) or when internal retrospectives identify recurring testing skill gaps.
- **Satisfied when:** Specialist audit scope/sign-off is recorded in project docs, or squad retrospective actions track testing skill refreshers.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **See also:** `CORE-TQLT.06` (pen test) and `CORE-TQLT.03` (accessibility).
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/project-risk-and-tailoring.md` (Sec 2); `06-engineering-improvement/retrospective-and-root-cause-learning.md`. Confidence: `REPO`.
