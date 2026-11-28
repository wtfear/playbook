---
title: "Criteria: Core Feasibility and Estimation (CORE-EST)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../03-delivery-lifecycle/05-feasibility-estimation-and-planning.md"
  - "../../05-engagement-patterns/prototypes-and-proofs-of-concept.md"
---

# Criteria: Core Feasibility and Estimation (`CORE-EST`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-EST.01`–`CORE-EST.09` (Mandatory on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-EST.01 - Technical risks and unknowns listed
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Surfaces integration, performance, and legacy unknowns before fixed-scope commitments.
- **Satisfied when:** Technical scoping doc lists known engineering risks, unknowns, and proposed mitigations before Sales finalizes the proposal.
- **Evidence:** Risk & unknowns table in estimation/scoping doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2). Confidence: `HIGH`.

### CORE-EST.02 - Uncertain parts proven with a small spike or prototype before committing
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents promising infeasible third-party integrations or AI capabilities without testing them.
- **Satisfied when:** High-uncertainty integrations or technical unknowns are time-boxed into a pre-build spike/PoC with recorded findings before full build commitment.
- **Evidence:** Spike summary note or PoC branch link.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 2). Confidence: `HIGH`.

### CORE-EST.03 - Effort estimated as a range with stated assumptions, not a single number
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Communicates estimation uncertainty honestly to Sales, Delivery, and clients.
- **Satisfied when:** Engineering estimate provides best/likely/worst-case (or three-point) ranges per work package alongside explicit scope assumptions.
- **Evidence:** WBS estimation sheet with range and assumptions.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2, "3-point"). Confidence: `HIGH`.

### CORE-EST.04 - Third-party limits checked: API quotas, rate limits, plan restrictions, pricing
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents selecting a SaaS/API plan whose rate limits or webhooks require an expensive enterprise tier.
- **Satisfied when:** Estimation notes verify vendor rate limits, webhook/API availability, and pricing tiers against expected project volume.
- **Evidence:** Vendor plan/limit check note in scoping doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2). Confidence: `HIGH`.

### CORE-EST.05 - Skills needed identified and gaps named (People and Operations handle staffing)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Alerts Operations early when specialized skills (mobile native, ML, DevOps) are needed across the 20-member team.
- **Satisfied when:** Technical scoping lists required stack/domain skills and flags any staffing or reviewer gaps to Operations/Delivery before kickoff.
- **Evidence:** Skill-requirement note shared with Delivery/Operations.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/roles-and-ownership.md` (Sec 2). Confidence: `HIGH`.

### CORE-EST.06 - Running costs of infrastructure and services estimated and passed to Finance and Sales
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents post-launch client shock over cloud, database, ESP, or AI token bills.
- **Satisfied when:** Estimated monthly hosting, DB, third-party SaaS, and AI usage cost ranges are documented and handed off to Sales/Finance for client alignment.
- **Evidence:** Monthly infra/vendor cost estimate shared with Sales/Finance.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2, "Cloud Cost"). Confidence: `HIGH`.

### CORE-EST.07 - Work split into milestones with technical dependencies visible
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures critical-path blockers (auth, DB schema, client sandbox keys) are sequenced ahead of dependent UI work.
- **Satisfied when:** Delivery plan breaks work into sequential milestones showing blocking technical and client dependencies.
- **Evidence:** Milestone plan / dependency list in tracker.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/05-feasibility-estimation-and-planning.md` (Sec 2). Confidence: `HIGH`.

### CORE-EST.08 - Build-vs-buy compared for large components (CMS, auth, search, payments)
- **Tag:** O — Prevents custom-building commodities like auth, billing, or search when managed services fit better.
- **Satisfied when:** Scoping ADR compares custom build vs. managed/open-source off-the-shelf options on cost, maintenance, and lock-in.
- **Evidence:** Build-vs-buy comparison table in ADR/scoping doc.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2). Confidence: `HIGH`.

### CORE-EST.09 - Estimate compared with actuals from a similar past project
- **Tag:** O — Calibrates new estimates using historical agency delivery data.
- **Satisfied when:** Scoping notes reference actual hours/timeline from a comparable completed project to sanity-check the estimate.
- **Evidence:** Historical calibration note in estimation sheet.
- **Basis:** `categories/01-development-and-engineering/06-engineering-improvement/README.md` (Retrospectives). Confidence: `MEDIUM`.
