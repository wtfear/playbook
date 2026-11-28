---
title: "Criteria: Core Architecture and System Design (CORE-ARC)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/architecture-and-technical-decisions.md"
  - "../../04-engineering-standards/system-architecture-styles-and-patterns.md"
  - "../../03-delivery-lifecycle/04-experience-and-solution-design.md"
---

# Criteria: Core Architecture and System Design (`CORE-ARC`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-ARC.01`–`CORE-ARC.15` (Mandatory on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-ARC.01 - Architecture is the simplest one that meets the requirements, with a one-line reason (right-sized)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents unnecessary microservices or distributed complexity on small/medium client builds.
- **Satisfied when:** `ARCHITECTURE.md` (or design note) justifies why the chosen architecture (e.g., modular monolith vs. separated services) is the simplest fit for requirements.
- **Evidence:** `ARCHITECTURE.md` / ADR rationale line.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/system-architecture-styles-and-patterns.md` (Sec 2). Confidence: `HIGH`.

### CORE-ARC.02 - Technology stack chosen and the reasons recorded in a decision note
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Records why specific languages, frameworks, and DBs were selected (`ENG-Q01`).
- **Satisfied when:** An ADR or `ARCHITECTURE.md` section names the chosen languages, frameworks, and datastores with rationale against team skills and NFRs.
- **Evidence:** Stack ADR / `ARCHITECTURE.md` section.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2) & `open-questions.md` (`ENG-Q01`). Confidence: `HIGH`.

### CORE-ARC.03 - Rendering approach chosen (static, server-rendered, client-rendered, or mixed), with SEO and performance effects considered
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents shipping client-only SPAs for SEO-critical public sites.
- **Satisfied when:** Design doc specifies SSG, SSR, CSR, or hybrid rendering per route group and notes SEO crawlability and TTFB/CWV implications (or N/A for pure APIs).
- **Evidence:** Rendering decision note in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `HIGH`.

### CORE-ARC.04 - Hosting approach chosen and documented
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Aligns runtime model (serverless, containers, PaaS, static edge) with client ownership (`ENG-Q02`) and ops capacity.
- **Satisfied when:** Hosting target, scaling model, and billing/account ownership (`client-owned` vs. `agency-managed`) are documented prior to setup.
- **Evidence:** Hosting decision section in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/cloud-and-platform-engineering.md` (Sec 2) & `open-questions.md` (`ENG-Q02`). Confidence: `HIGH`.

### CORE-ARC.05 - Major components and their responsibilities described
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Gives any engineer on the 20-member team a clear mental map of system boundaries.
- **Satisfied when:** `ARCHITECTURE.md` lists each major service/module, its responsibilities, and how components communicate.
- **Evidence:** Component inventory in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `HIGH`.

### CORE-ARC.06 - Data model drafted and reviewed against the requirements
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Catches missing relationships, tenant keys, and audit fields before migrations are written.
- **Satisfied when:** Draft ERD or schema model covers all core entities and is peer-reviewed against functional/NFR requirements before build.
- **Evidence:** ERD/schema draft + PR or peer review note.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/04-experience-and-solution-design.md` (Sec 2, "ERD"). Confidence: `HIGH`.

### CORE-ARC.07 - Authentication and authorization approach decided, if any
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents ad-hoc session or JWT implementations later in the build.
- **Satisfied when:** Design doc states whether auth is required and names the session/JWT/IdP mechanism and RBAC/ABAC authorization model.
- **Evidence:** Auth design section in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-ARC.08 - Third-party boundaries defined: what happens when each service is slow or down
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents external vendor outages from crashing core user flows.
- **Satisfied when:** For each external dependency, design doc specifies timeout, retry/queueing, and degraded/fallback behavior during outage.
- **Evidence:** Dependency failure-mode table in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/reliability-and-resilience.md` (Sec 2–3). Confidence: `HIGH`.

### CORE-ARC.09 - Environments planned (development, staging, production)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures isolated client staging (`ENG-Q18`) and clear promotion paths before deploy.
- **Satisfied when:** Environment plan defines local dev, isolated staging, and production environments with data/secret isolation boundaries.
- **Evidence:** Environment topology table in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/06-project-engineering-setup.md` (Sec 2) & `open-questions.md` (`ENG-Q18`). Confidence: `HIGH`.

### CORE-ARC.10 - The client's ability to maintain the result considered (skills, platform popularity, documentation)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents handing over obscure frameworks a client's future team cannot hire for or maintain.
- **Satisfied when:** Architecture note confirms stack/CMS choices match the client's post-handover operational capacity and staffing reality.
- **Evidence:** Maintainability note in stack ADR / handover plan.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-ARC.11 - Vendor lock-in and data export routes noted
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures clients know how to export data and migrate off proprietary BaaS/SaaS dependencies.
- **Satisfied when:** `ARCHITECTURE.md` documents primary data-export mechanisms and portability risks for managed databases, CMSs, or auth providers.
- **Evidence:** Portability & export note in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/low-code-and-cms-platforms.md` (Sec 2, "Export") & `12-retirement-and-client-exit.md`. Confidence: `HIGH`.

### CORE-ARC.12 - Simple architecture diagram
- **Tag:** O — Accelerates onboarding for new engineers and reviewers on the 20-member team.
- **Satisfied when:** A C4 Context/Container or Mermaid diagram in `ARCHITECTURE.md` depicts users, app components, datastores, and external APIs.
- **Evidence:** Diagram embedded or linked in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2, "C4"). Confidence: `HIGH`.

### CORE-ARC.13 - Lightweight design review by a second person before the build
- **Tag:** O — Catches architectural blind spots before code is written.
- **Satisfied when:** A peer engineer or Technical Lead reviews the design doc/ADR and logs approval or comments prior to implementation.
- **Evidence:** PR approval or design-review comment link.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/review-gates-and-evidence.md` (Sec 2). Confidence: `HIGH`.

### CORE-ARC.14 - Reuse of an existing reference architecture or starter project
- **Tag:** O — Speeds delivery and inherits proven CI/lint/security defaults.
- **Satisfied when:** Design doc notes whether an existing agency starter/template was used and any project-specific deviations.
- **Evidence:** Starter template reference in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/06-engineering-improvement/README.md` (Reuse). Confidence: `HIGH`.

### CORE-ARC.15 - Expected growth noted, with the point where the design would need to change
- **Tag:** O — Documents scaling inflection points (e.g., single DB -> read replica or worker queue) without premature optimization.
- **Satisfied when:** `ARCHITECTURE.md` notes expected initial scale and the bottleneck/threshold where architectural changes would become necessary.
- **Evidence:** Scaling-threshold note in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.
