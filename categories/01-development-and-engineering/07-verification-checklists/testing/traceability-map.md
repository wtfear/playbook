---
title: "Core Testing Traceability Map"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./core-testing-checklist.md"
  - "./testing-reference.md"
  - "./findings.md"
---

# Core Testing Traceability Map

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Maps Category 01 playbooks to `CORE-T*` checklist items, lists GAPs, unverified playbook topics, and recommended backlinks (playbook files were not edited under Safety Rule 2).

---

## 1. Playbook Files & Headings to `CORE-T*` Items

| Category 01 Playbook File | Section / Heading | Mapped `CORE-T*` Items |
| :--- | :--- | :--- |
| `01-engineering-governance/project-risk-and-tailoring.md` | Sec 2: Risk tiers & tailoring | `CORE-TSTR.01`, `CORE-TROL.04` |
| `01-engineering-governance/review-gates-and-evidence.md` | Sec 2: Gates 1–4 | `CORE-TSTR.03`, `CORE-TSTA.01` |
| `01-engineering-governance/exceptions-and-escalation.md` | Sec 2: Exception waivers | `CORE-TSTR.04` |
| `03-delivery-lifecycle/02-discovery-and-requirements.md` | Sec 2: Acceptance criteria traceability | `CORE-TSTR.05` |
| `03-delivery-lifecycle/04-experience-and-solution-design.md` | Sec 2: Design review | `CORE-TSTA.01` |
| `03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` | Sec 2: Estimation & WBS | `CORE-TSTR.02` |
| `03-delivery-lifecycle/08-verification-and-client-acceptance.md` | Sec 2: UAT, defect triage, sign-off | `CORE-TLVL.06`, `CORE-TDEF.02`, `CORE-TROL.02` |
| `03-delivery-lifecycle/09-release-readiness-and-deployment.md` | Sec 2: Migration rehearsal, rollback, smoke | `CORE-TCHG.01`, `CORE-TCHG.05`, `CORE-TPRD.01`–`02` |
| `04-engineering-standards/testing-and-quality-engineering.md` | Sec 2: Pyramid, coverage, determinism, triage | `CORE-TSTR.01`, `CORE-TLVL.01`, `.03`, `.05`, `CORE-TDES.04`, `CORE-TAUT.01`, `.03`, `.05`, `CORE-TDEF.01`–`02`, `.04` |
| `04-engineering-standards/code-quality-and-review.md` | Sec 2: Linting, typing, PR review, solo fallback | `CORE-TSTA.02`, `CORE-TSTA.04`, `CORE-TAUT.04`, `CORE-TROL.01` |
| `04-engineering-standards/dependencies-and-software-supply-chain.md` | Sec 2: CVE scans, upgrade testing | `CORE-TSTA.03`, `CORE-TCHG.04` |
| `04-engineering-standards/environments-configuration-and-secrets.md` | Sec 2: Env parity, secrets isolation | `CORE-TSTA.03`, `CORE-TQLT.09`, `CORE-TDAT.02`–`03` |
| `04-engineering-standards/data-databases-and-test-data.md` | Sec 2: Synthetic data, isolation, migrations | `CORE-TDAT.01`, `CORE-TDOM.02`, `CORE-TCHG.05` |
| `04-engineering-standards/security-and-privacy-engineering.md` | Sec 2: OWASP, AuthZ, privacy, pen test | `CORE-TQLT.05`–`07` |
| `04-engineering-standards/performance-and-capacity.md` | Sec 2: CWV, load, cost caps | `CORE-TQLT.01`, `CORE-TQLT.11` |
| `04-engineering-standards/ux-ui-and-accessibility.md` | Sec 2: WCAG 2.2 AA, keyboard/SR | `CORE-TSTA.06`, `CORE-TQLT.03` |
| `04-engineering-standards/api-and-integration-engineering.md` | Sec 2: Contract/schema, versioning | `CORE-TLVL.04`, `CORE-TCHG.07` |
| `04-engineering-standards/reliability-and-resilience.md` | Sec 2: Idempotency, retries | `CORE-TDES.03` |
| `04-engineering-standards/observability-and-operational-readiness.md` | Sec 2: Alert verification | `CORE-TQLT.10`, `CORE-TPRD.03` |
| `04-engineering-standards/backup-recovery-and-incident-engineering.md` | Sec 2: Backup restore test | `CORE-TQLT.04` |
| `04-engineering-standards/ci-cd-and-release-engineering.md` | Sec 2–5: CI gates, smoke, canary/flags | `CORE-TAUT.02`, `CORE-TCHG.01`, `CORE-TDAT.05`, `CORE-TPRD.04` |
| `04-engineering-standards/ai-assisted-development.md` | Sec 2: AI test review, no client data | `CORE-TROL.03` |
| `05-engagement-patterns/existing-project-takeovers.md` | Sec 2: Legacy baseline | `CORE-TDES.05`, `CORE-TSTR.06` |
| `05-engagement-patterns/emergency-fixes.md` | Sec 2: Hotfix sanity & dual-merge | `CORE-TCHG.03` |
| `06-engineering-improvement/retrospective-and-root-cause-learning.md` | Sec 2: Escape post-mortems | `CORE-TDEF.03` |
| `02-service-specialties/*.md` | Domain specialty testing sections | `CORE-TDOM.01`–`07`, `CORE-TQLT.02` |

---

## 2. Checklist Items with No Playbook Basis (GAPs)
- `CORE-TLVL.02` (Component-level UI/service testing): `GAP: repo is silent` (verified via ISTQB CTFL v4.0).
- `CORE-TQLT.08` (Localization & RTL layout testing mechanics): `GAP: repo is silent` on RTL testing (verified via ISO/IEC 25010:2023).
- `CORE-TCHG.06` (Mobile/desktop in-place upgrade testing without local data loss): `GAP: repo is silent` (verified via ISO/IEC 25010:2023 *Installability*).
- `CORE-TDES.02` (Explicit state-transition testing): `GAP: repo is silent` (verified via ISO/IEC/IEEE 29119-4).
- `CORE-TDES.06` (Pairwise combinatorial, property-based, and mutation testing): `GAP: repo is silent` (`reasoning (not sourced)`).

## 3. Testing-Related Playbook Topics with No Dedicated `CORE-T*` Item
- `04-engineering-standards/testing-and-quality-engineering.md` (Sec 5): **Default Testing Framework Selection** (`Vitest`, `Jest`, `Pytest`, `Playwright`) — open founder decision, intentionally not enforced as a checklist item.
- `03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 2): **Cryptographic erasure & access revocation verification** — covered in `testing-matrix.md` Sec 3 (`Client Exit`), not broken out as a separate `CORE-T*` item beyond exit verification.

## 4. Recommended Backlinks to Add to Playbook Files Later
*(Playbook files were not edited under Safety Rule 2.)*
- `04-engineering-standards/testing-and-quality-engineering.md`: Add link in Sec 4 to `../core-testing-checklist/README.md`, `testing-reference.md`, `testing-matrix.md`, and `core-testing-checklist.md`.
- `03-delivery-lifecycle/08-verification-and-client-acceptance.md`: Add link to `../core-testing-checklist/criteria/part-10-defects-measures-and-exit-criteria.md`.
