---
title: "Web Development Engineering Handbook"
document_type: index
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./00-start-here/README.md"
  - "./16-project-variants/README.md"
  - "./17-templates/README.md"
  - "./18-research-and-decisions/README.md"
  - "./19-go-live-gate/README.md"
---

# Web Development Engineering Handbook

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.** Designed for a **20-member tech agency** with standard peer review, QA/reviewer roles, and clear Engineering ↔ Project Delivery ↔ Sales/Legal/Finance/Marketing handoffs. Derived from and aligned with the agency operating system (`wtfear/playbook`).

---

## How `00`–`19` Connect

This handbook is organized linearly from project kickoff (`00`–`05`), engineering setup & build (`06`–`09`), verification & launch (`10`–`12`), operations & handover (`13`–`15`), and reusable variants, templates, research, and go-live gates (`16`–`19`).

| Folder | Phase / Purpose | Entrypoint |
| :--- | :--- | :--- |
| `00-start-here/` | Onboarding, Risk Tiers (1–3), Flags, Tags, Glossary | [`00-start-here/README.md`](./00-start-here/README.md) |
| `01-standards/` | Cross-cutting engineering, WCAG, CWV, SEO, security baselines | [`01-standards/README.md`](./01-standards/README.md) |
| `02-requirements/` | Intake, goals, roles, scope, NFRs, privacy, migration audits | [`02-requirements/README.md`](./02-requirements/README.md) |
| `03-planning/` | Feasibility spikes, 3-point estimation, milestones, risk register | [`03-planning/README.md`](./03-planning/README.md) |
| `04-architecture/` | Right-sizing, stack/rendering, hosting, auth/tenancy, design review | [`04-architecture/README.md`](./04-architecture/README.md) |
| `05-design/` | IA/flows, responsive breakpoints, UI states, a11y, legal/consent UX | [`05-design/README.md`](./05-design/README.md) |
| `06-setup/` | Git, environments, secrets, lockfiles, CI/CD previews, onboarding | [`06-setup/README.md`](./06-setup/README.md) |
| `07-implementation/` | Frontend, validation, APIs, auth, CMS, SEO, analytics, payments, AI | [`07-implementation/README.md`](./07-implementation/README.md) |
| `08-database/` | DB selection, constraints, money/dates, migrations, backups, tenancy | [`08-database/README.md`](./08-database/README.md) |
| `09-security/` | Threat modeling, OWASP Top 10, headers/TLS, SSRF, DSAR, security gate | [`09-security/README.md`](./09-security/README.md) |
| `10-testing/` | Strategy, static, unit/integration, E2E matrix, a11y, load, exit criteria | [`10-testing/README.md`](./10-testing/README.md) |
| `11-acceptance/` | Client staging review, feedback triage, change requests, sign-off | [`11-acceptance/README.md`](./11-acceptance/README.md) |
| `12-release/` | Release readiness, DNS/SSL cutover, backups/rollback, launch watch | [`12-release/README.md`](./12-release/README.md) |
| `13-operations/` | Monitoring/alerts, logging, backups/incidents, renewals & upkeep | [`13-operations/README.md`](./13-operations/README.md) |
| `14-handover/` | Docs pack, credential transfer & rotation, training, handover sign-off | [`14-handover/README.md`](./14-handover/README.md) |
| `15-maintenance-and-closure/` | Warranty/retainer intake, patching, retrospectives, client exit | [`15-maintenance-and-closure/README.md`](./15-maintenance-and-closure/README.md) |
| `16-project-variants/` | Tailored overlays (Marketing site, E-commerce, Web App/SaaS, CMS, Migration, AI/BaaS) | [`16-project-variants/README.md`](./16-project-variants/README.md) |
| `17-templates/` | Copy-ready templates & project checklist copy | [`17-templates/README.md`](./17-templates/README.md) |
| `18-research-and-decisions/` | Standards research index, ADRs, and open founder decisions | [`18-research-and-decisions/README.md`](./18-research-and-decisions/README.md) |
| `19-go-live-gate/` | Master roll-up of mandatory `M` + active `C` items and completion summary | [`19-go-live-gate/README.md`](./19-go-live-gate/README.md) |

---

## Validation

Run `node scripts/validate-docs.js` locally before committing to verify `0` broken relative links, strict uppercase `README.md` naming, and `100%` YAML frontmatter compliance.
