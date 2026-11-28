---
title: "Checklist-to-Playbook Traceability Map"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./core.md"
  - "../coverage-matrix.md"
---

# Checklist-to-Playbook Traceability Map

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Maps Category 01 playbook documents and headings to verification checklist areas/IDs. Populated as a Stage 1 skeleton; item-level GAP audit and unmapped-topic verification will be completed alongside Stage 2–4 criteria.

---

## 1. Playbook Files to Checklist Areas

| Category 01 File | Relevant Section / Heading | Mapped Checklist Area(s) |
| :--- | :--- | :--- |
| `01-engineering-governance/project-risk-and-tailoring.md` | Sec 2: Risk tiers & tailoring | `CORE-REQ`, `CORE-EST`, `CORE-SEC` |
| `01-engineering-governance/review-gates-and-evidence.md` | Sec 2: Gates 1–4 | `CORE-ARC`, `CORE-ENV`, `CORE-UAT`, `CORE-RLS`, `CORE-DOC` |
| `01-engineering-governance/roles-and-ownership.md` | Sec 2: Code ownership & admin rights | `CORE-ENV`, `CORE-SEC` |
| `01-engineering-governance/exceptions-and-escalation.md` | Sec 2: Exception waivers | `CORE-SEC`, `CORE-RLS` |
| `01-engineering-governance/engineering-decisions.md` | Sec 2: Project ADRs | `CORE-ARC`, `CORE-DOC` |
| `02-service-specialties/web-applications-and-websites.md` | Sec 2–5: Browser, CWV, SEO, Consent | `types/web.md` (`WEB-UX`, `WEB-FE`, `WEB-SEO`, `WEB-ANL`, `WEB-PRF`), [`types/saas.md`](./types/saas.md) (`SAAS-*` for multi-tenant SaaS products) |
| `02-service-specialties/e-commerce-and-transactional-web.md` | Sec 2–5: PCI SAQ-A, webhooks, inventory | `MOD-PAY` |
| `02-service-specialties/low-code-and-cms-platforms.md` | Sec 2–5: CMS rubric, export, roles | `WEB-CMS`, `MOD-DB` |
| `02-service-specialties/messaging-bots-and-conversational-agents.md` | Sec 2–5: Webhooks, dedup, HITL, rate limits | `MOD-MSG`, `MOD-API` |
| `02-service-specialties/ai-applications-and-agents.md` | Sec 2–5: Prompt injection, HITL, evals | `MOD-AI`, [`types/ai-applications-and-agents.md`](./types/ai-applications-and-agents.md) (`AIA-*`) |
| `02-service-specialties/backend-apis-and-integrations.md` | Sec 2–5: Versioning, queues, webhooks | `MOD-API`, `MOD-INT`, [`types/backend-and-apis.md`](./types/backend-and-apis.md) (`BAPI-*`) |
| `02-service-specialties/mobile-applications.md` | Sec 2–5: Signing, store review, offline | [`types/mobile.md`](./types/mobile.md) (`MOB-*`) |
| `02-service-specialties/automation-and-business-systems.md` | Sec 2–5: Credentials, alerts, rate limits | [`types/automation-and-business-systems.md`](./types/automation-and-business-systems.md) (`AUT-*`) |
| `02-service-specialties/data-engineering-and-analytics.md` | Sec 2–5: Data tests, lineage, scheduling | `types/data-engineering-and-analytics.md` *(Stage 3)* |
| `02-service-specialties/cloud-and-platform-engineering.md` | Sec 2–5: IaC, IAM, client custody, budgets | `CORE-HST`, `types/cloud-and-platform-engineering.md` *(Stage 3)* |
| `02-service-specialties/desktop-applications.md` | Sec 2–5: Signing, installers, auto-update | `types/desktop-applications.md` *(Stage 3)* |
| `03-delivery-lifecycle/01-technical-intake-and-handoff.md` | Sec 2: Qualification & constraints | `CORE-REQ` |
| `03-delivery-lifecycle/02-discovery-and-requirements.md` | Sec 2: Functional, NFR, AC, change | `CORE-REQ` |
| `03-delivery-lifecycle/03-existing-system-assessment.md` | Sec 2: Legacy code/dependency audit | `CORE-REQ` (`MIGRATION`) |
| `03-delivery-lifecycle/04-experience-and-solution-design.md` | Sec 2: UX, ERD, architecture, threat model | `CORE-ARC`, `WEB-UX` |
| `03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` | Sec 2: WBS, 3-point, cloud cost | `CORE-EST` |
| `03-delivery-lifecycle/06-project-engineering-setup.md` | Sec 2: Repo, branch protection, CI, staging | `CORE-ENV` |
| `03-delivery-lifecycle/07-iterative-implementation.md` | Sec 2: PRs, code review, AI safeguards | `CORE-ENV`, `CORE-AID` |
| `03-delivery-lifecycle/08-verification-and-client-acceptance.md` | Sec 2: UAT, defect triage, accessibility | `CORE-TST`, `CORE-UAT` |
| `03-delivery-lifecycle/09-release-readiness-and-deployment.md` | Sec 2: Release gate, migration, rollback | `CORE-RLS`, `MOD-DB` |
| `03-delivery-lifecycle/10-handover-and-support-transition.md` | Sec 2: Docs, transfer, credential rotation | `CORE-DOC`, `CORE-MNT` |
| `03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` | Sec 2–5: Maintenance, monitoring, DR | `CORE-OPS`, `CORE-MNT` |
| `03-delivery-lifecycle/12-retirement-and-client-exit.md` | Sec 2–5: Exit gates, export, revocation | `CORE-MNT`, `MOD-DB`, [`overlays/client-exit.md`](./overlays/client-exit.md) (`OVR-EXT`) |
| `04-engineering-standards/architecture-and-technical-decisions.md` | Sec 2: C4, ADRs, build-vs-buy | `CORE-ARC`, `CORE-EST` |
| `04-engineering-standards/system-architecture-styles-and-patterns.md` | Sec 2: Modular monolith, stateless, queues | `CORE-ARC` |
| `04-engineering-standards/ux-ui-and-accessibility.md` | Sec 2: WCAG 2.2 AA, contrast, keyboard | `WEB-UX` |
| `04-engineering-standards/code-quality-and-review.md` | Sec 2: Linting, typing, PR review, solo fallback | `CORE-ENV` |
| `04-engineering-standards/source-control-and-change-integration.md` | Sec 2: Branching, SemVer tags, protection | `CORE-ENV`, `CORE-RLS` |
| `04-engineering-standards/environments-configuration-and-secrets.md` | Sec 2: Env vars, `.env.example`, zero leaks | `CORE-ENV`, `CORE-SEC` |
| `04-engineering-standards/dependencies-and-software-supply-chain.md` | Sec 2: Lockfiles, CVE scans, licenses | `CORE-ENV`, `CORE-SEC`, `CORE-DOC` |
| `04-engineering-standards/api-and-integration-engineering.md` | Sec 2–3: OpenAPI, RFC 7807, webhooks, presigned | `MOD-API`, `MOD-INT`, `MOD-UPL` |
| `04-engineering-standards/data-databases-and-test-data.md` | Sec 2–3: Isolation, migrations, synthetic data | `MOD-DB`, `MOD-MTN` |
| `04-engineering-standards/security-and-privacy-engineering.md` | Sec 2–3: OWASP, crypto, headers, GDPR/DPDP | `CORE-SEC`, `MOD-AUTH`, `MOD-DB` |
| `04-engineering-standards/validation-across-lifecycle.md` | Sec 2–3: Requirements, server validation, uploads | `CORE-REQ`, `CORE-VAL`, `MOD-UPL`, `CORE-UAT` |
| `04-engineering-standards/testing-and-quality-engineering.md` | Sec 2: Pyramid, triage rubric, determinism | `CORE-TST` |
| `04-engineering-standards/reliability-and-resilience.md` | Sec 2–3: Timeouts, jitter, idempotency, DLQ | `CORE-REL`, `MOD-API` |
| `04-engineering-standards/performance-and-capacity.md` | Sec 2–3: Pagination, CWV, N+1, cost caps | `WEB-PRF`, `MOD-API`, `MOD-DB`, `MOD-AI` |
| `04-engineering-standards/ci-cd-and-release-engineering.md` | Sec 2–5: Fast PR CI, immutable builds, rollback | `CORE-ENV`, `CORE-RLS` |
| `04-engineering-standards/observability-and-operational-readiness.md` | Sec 2–5: JSON logs, RED/USE, probes, events | `CORE-OPS`, `WEB-ANL` |
| `04-engineering-standards/backup-recovery-and-incident-engineering.md` | Sec 2: RTO/RPO, backups, incident tiers | `CORE-OPS`, `MOD-DB` |
| `04-engineering-standards/technical-documentation.md` | Sec 2: README, ARCHITECTURE, RUNBOOK | `CORE-DOC` |
| `04-engineering-standards/ai-assisted-development.md` | Sec 2: Secrets ban, review, package checks | `CORE-AID` |
| `04-engineering-standards/technical-seo-and-web-discoverability.md` | Sec 2: SSR/SSG, sitemap, robots, Schema.org | `WEB-SEO` |
| `04-engineering-standards/rag-and-retrieval-systems.md` | Sec 2: Chunking, tenant vector isolation, evals | `MOD-AI` |
| `04-engineering-standards/llmops-and-model-governance.md` | Sec 2: Prompt versioning, gateway, spend caps | `MOD-AI` |
| `04-engineering-standards/client-constraints-and-enterprise-access.md` | Sec 2: Least privilege, offboarding, vaults | `CORE-SEC`, `CORE-MNT` |
| `05-engagement-patterns/*.md` | Situational tailoring & overlays | [`overlays/hotfix.md`](./overlays/hotfix.md) (`OVR-HFX`), [`overlays/prototype.md`](./overlays/prototype.md) (`OVR-PRO`), [`overlays/takeover.md`](./overlays/takeover.md) (`OVR-TKV`), & `CORE` Risk Tiers |
| `06-engineering-improvement/*.md` | Retrospectives, debt, reuse | `CORE-MNT` (`CORE-MNT.10`) |

---

## 2. Checklist Items with No Playbook Basis (GAPs — To Complete in Stages 2–4)
- *(Skeleton — item-level GAP list will be finalized once all criteria files are authored in Stages 2–4. Pilot GAPs from Sections 1, 7, and 9 are already tracked in [`findings.md`](./findings.md).)*

## 3. Playbook Topics with No Checklist Item (To Complete in Stage 4)
- *(Skeleton — full audit of unverified playbook topics will be completed after Stage 3 type checklists are written.)*
