---
title: "Testing Playbook and Checklist Family"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "./testing-architecture-and-strategy.md"
  - "../../04-engineering-standards/testing-and-quality-engineering.md"
  - "../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
  - "./test-management-checklist.md"
  - "./functional-and-ux-testing-checklist.md"
  - "./non-functional-and-resilience-checklist.md"
  - "./specialty-testing-checklist.md"
---

# Testing Playbook & Checklist Family (`TST`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Rebuilt on the **12-part testing structure** and checked against **ISTQB CTFL v4.0**, **ISO/IEC 25010:2023**, **ISO/IEC/IEEE 29119-2/4**, and **OWASP Testing Guides**. Nothing here is approved agency policy until marked `status: approved`.

> [!IMPORTANT]
> **Full taxonomy & rationale:** Read [`testing-architecture-and-strategy.md`](./testing-architecture-and-strategy.md) for the complete 12-part analysis (test levels vs. quality attributes vs. change-related purposes vs. techniques, engagement-pattern rules, and 20-member team independence).

---

## 1. How to Perform Testing Across a Project (20-Member Agency Workflow)

1. **Strategy, Static Review & Targets (Before Code Runs):**
   - Tailor test scope by risk tier (`01-engineering-governance/project-risk-and-tailoring.md`) and engagement pattern (prototype, greenfield, legacy takeover, migration, maintenance).
   - Run **static testing**: requirements/acceptance-criteria clarity review, design/architecture review, and automated linting/typing/SAST/secret/IaC checks in PR CI.
   - Agree measurable targets per project (performance budgets, supported browsers/devices, AI pass criteria, recovery targets) and prepare synthetic/anonymised test data (`MOD-DB.12`).
2. **Shift-Left Levels & Techniques (During Implementation):**
   - Apply **ISO 29119-4 techniques** (equivalence partitioning, boundary values, state transitions, decision tables) to unit tests (critical logic) and integration tests (DB, queues, third-party sandboxes — noting sandbox vs. production differences).
   - Verify concurrency/race conditions, idempotency, time-zone/DST edge cases, and role-by-role authorization matrices.
3. **Change-Related, Quality Attributes & Staging Gates (Before Release):**
   - Run **confirmation (retest)** on every bug fix, **regression** across existing flows, **E2E** critical journeys, **exploratory** charters (by a second engineer across our 20-member team, or solo fallback for rare micro-engagements), **compatibility**, **localization**, and **accessibility** (WCAG 2.2 AA reference; Legal decides jurisdictional mandates).
   - Run **non-functional** gates: performance (load/stress/spike/endurance), split security checks (CVE/secret/SAST/DAST/authZ/privacy/pentest), **mandatory `C:DB` backup restore test**, migration rehearsal, and **specialty** gates (tenant isolation, mobile install/upgrade/offline, AI evals/red-team, automation shadow mode, data/ML pipeline checks, cloud IaC checks).
   - Complete **client UAT** on staging against exit criteria (`0` open `P0`/`P1` defects or written client waiver).
4. **Production Verification (At & After Release):**
   - Run **post-deploy smoke** checks immediately after cutover and trigger a controlled **observability alert test** confirming alerts fire to a real responder.

---

## 2. Project-Type & Engagement Matrix (Mapped to `M` / `C` / `O` / `—`)

Legend: **●** → **`M`** (Mandatory) | **◐** → **`C:FLAG`** (Mandatory when feature/risk flag active) | **○** → **`O`** (Optional) | **—** → **`N/A`**

| Test Area / Type | Web | Mobile | SaaS | AI / Chatbots | Automation | API / Data / ML | Cloud / Desktop |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Test Management (Plan, Data, Env, Exit, UAT)** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) |
| **Static Testing (Reviews, Lint, Types, SAST, Secrets)** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ◐ (`C:CUSTOMCODE`) | ● (`M`) | ● (`M`) |
| **Unit (Critical Logic & Techniques)** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ◐ (`C:CUSTOMCODE`) | ● (`M`) | ◐ (`C:CUSTOMCODE`) |
| **Integration & Third-Party Sandboxes** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) |
| **Contract & API** | ◐ (`C:PUBLICAPI`) | ◐ (`C:PUBLICAPI`) | ◐ (`C:PUBLICAPI`) | ○ (`O`) | ◐ (`C:EVENTDRIVEN`) | ● (`M`) | ○ (`O`) |
| **End-to-End Journeys** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ○ (`O`) | ● (`M`) |
| **Smoke, Sanity, Confirmation & Regression** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) |
| **Exploratory & Usability** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ◐ (`C:APPROVAL`) | ○ (`O`) | ● (`M`) |
| **Accessibility (WCAG 2.2 AA ref; Legal decides)** | ● (`M`) | ● (`M`) | ● (`M`) | ◐ (`C:CUSTOMERFACING`) | — | — | ◐ (`C:DESKTOP`) |
| **Compatibility & Localization** | ● (`M`) | ● (`M`) | ● (`M`) | ◐ (`C:MULTILANG`) | ◐ (`C:SCHEDULED`) | — | ● (`M`) |
| **Performance (Load, Stress, Spike, Endurance)** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ◐ (`C:FINANCIAL`) | ● (`M`) | ● (`M`) |
| **Security: CVE / Secret / SAST / AuthZ Matrix / Privacy** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) |
| **Security: DAST / Independent Penetration Test** | ○ (`O`) | ○ (`O`) | ◐ (`C:S3/REGULATED`) | ○ (`O`) | ○ (`O`) | ○ (`O`) | ◐ (`C:REGULATED`) |
| **Backup Restore Test (`C:DB`) & Dependency Failure Drill** | ◐ (`C:DB`) | ◐ (`C:DB`) | ● (`M`) | ◐ (`C:DB`) | ● (`M`) | ◐ (`C:DB`) | ● (`M`) |
| **Data, Migration & Pipeline Quality** | ◐ (`C:DB/MIGRATION`) | ◐ (`C:DB`) | ● (`M`) | ◐ (`C:RAG`) | ◐ (`C:RECORDS`) | ● (`M`) | ◐ (`C:MIGRATION`) |
| **Observability (Alert-Firing Verification)** | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) | ● (`M`) |
| **Specialty: Tenant Isolation** | — | — | ● (`M`) | ◐ (`C:MULTITENANT`) | ◐ (`C:MULTICLIENT`) | — | — |
| **Specialty: Mobile / Desktop Install, Upgrade, Offline** | — | ● (`M`) | — | — | — | — | ◐ (`C:DESKTOP`) |
| **Specialty: AI Evals, Red-Team, Multi-Run, Bias** | — | — | ◐ (`C:AI`) | ● (`M`) | ◐ (`C:AISTEP`) | ◐ (`C:ML`) | — |
| **Specialty: Automation Failure-Path & Shadow Mode** | — | — | — | ◐ (`C:WRITE`) | ● (`M`) | ◐ (`C:PIPELINE`) | — |
| **Specialty: Infrastructure / IaC / Drift / Cert Expiry** | — | — | ◐ (`C:SELFHOSTED`) | — | ◐ (`C:SELFHOSTED`) | — | ● (`M`) |

---

## 3. Checklist Files in This Folder
1. [`testing-architecture-and-strategy.md`](./testing-architecture-and-strategy.md) — 12-part testing taxonomy, standards alignment, and engagement-pattern guide.
2. [`test-management-checklist.md`](./test-management-checklist.md) (`TST-MGT`) — Strategy, static reviews, test data, environments, automation/flaky rules, defect triage, exit criteria, independence, and UAT.
3. [`functional-and-ux-testing-checklist.md`](./functional-and-ux-testing-checklist.md) (`TST-FNC`) — Test levels, ISO 29119-4 design techniques, change-related tests (smoke/sanity/confirmation/regression), concurrency/time/idempotency, compatibility, localization, and accessibility.
4. [`non-functional-and-resilience-checklist.md`](./non-functional-and-resilience-checklist.md) (`TST-NFR`) — Performance, split security verification (CVE/secret/SAST/DAST/AuthZ/privacy/pentest), `C:DB` restore drills, dependency failure drills, migration/upgrade tests, and observability alert tests.
5. [`specialty-testing-checklist.md`](./specialty-testing-checklist.md) (`TST-SPC`) — Tenant isolation, mobile/desktop install & offline, AI evals/red-team/multi-run/bias, automation failure-path/shadow mode, Data/ML pipelines, and Cloud/IaC drift checks.
