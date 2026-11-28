---
title: "Criteria: Core Requirements and Scope (CORE-REQ)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../03-delivery-lifecycle/01-technical-intake-and-handoff.md"
  - "../../03-delivery-lifecycle/02-discovery-and-requirements.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
---

# Criteria: Core Requirements and Scope (`CORE-REQ`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-REQ.01`–`CORE-REQ.21`. Not approved agency policy until marked `status: approved`.

---

### CORE-REQ.01 - Business goal and success measures written in plain language
- **Tag:** M — Anchors technical trade-offs to measurable client outcomes rather than feature checklists.
- **Satisfied when:** Project brief or kickoff doc states the client's primary business objective and measurable success indicator(s) in plain language before build begins.
- **Evidence:** Discovery brief or kickoff doc section signed/confirmed with Project Delivery.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.02 - Users and roles identified, with their main journeys
- **Tag:** M — Prevents late permission or UX rework when hidden user roles (admin, reviewer, guest) surface mid-sprint.
- **Satisfied when:** Requirements doc enumerates every user persona/role and their primary end-to-end journeys.
- **Evidence:** Role & user-journey table in discovery/requirements doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.03 - Scope written as in-scope and out-of-scope lists, agreed with the client
- **Tag:** M — Prevents SOW scope creep and post-launch disputes over implied deliverables.
- **Satisfied when:** Discovery/SOW brief explicitly lists both included deliverables and excluded out-of-scope items, confirmed with the client via Project Delivery.
- **Evidence:** Written in-scope/out-of-scope list confirmed by client/Delivery.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.04 - Functional requirements listed as individual, testable items
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Makes requirements unambiguous for engineers and QA to implement and test.
- **Satisfied when:** Functional requirements are broken into discrete, numbered/ticketed items that can each be verified pass/fail.
- **Evidence:** Ticket backlog or numbered functional specification.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 1). Confidence: `HIGH`.

### CORE-REQ.05 - Non-functional requirements stated: performance, security, accessibility, browser and device support, availability, SEO, languages
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Surfaces cross-cutting constraints before architecture and hosting choices lock them out.
- **Satisfied when:** Requirements doc records explicit targets or explicit N/A for performance, security tier, accessibility level, browser/device matrix, availability, SEO, and languages.
- **Evidence:** NFR section in project requirements or Solution Design doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.06 - Acceptance criteria written for each major feature
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Eliminates subjective "done" debates during staging review and client UAT.
- **Satisfied when:** Every major epic/feature ticket includes concrete Given/When/Then or bulleted pass/fail acceptance criteria prior to engineering start.
- **Evidence:** Feature tickets / stories with written acceptance criteria.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 1). Confidence: `HIGH`.

### CORE-REQ.07 - Data to be collected or stored listed, with its sensitivity (personal, financial, confidential)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Triggers `PII`, encryption, and Legal review early rather than after database tables ship.
- **Satisfied when:** Data inventory lists collected entities/fields tagged by sensitivity class (public, internal, PII, financial, regulated).
- **Evidence:** Data inventory table in discovery/design doc.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/project-risk-and-tailoring.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.08 - Third-party services and integrations the project needs listed
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Surfaces vendor billing ownership (`ENG-Q02`), sandboxes, and Legal ToS checks upfront.
- **Satisfied when:** All required external APIs, SaaS vendors, and webhooks are listed with purpose and owner before build starts.
- **Evidence:** Third-party dependency list in discovery/architecture doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/01-technical-intake-and-handoff.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.09 - Content inventory: what content exists, who supplies it, and by when
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents launch delays caused by missing client copy, legal pages, or media assets.
- **Satisfied when:** Content tracker lists required pages/assets, whether agency or client supplies each, and target delivery dates.
- **Evidence:** Content inventory / client dependency tracker.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-REQ.10 - Client-side dependencies listed (assets, access, approvals, content) with dates
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Makes schedule impacts visible when client DNS, vendor accounts, or approvals slip.
- **Satisfied when:** Client dependency log names each required access, credential, asset, or sign-off with target due dates shared with Project Delivery.
- **Evidence:** Client dependency list in kickoff doc/tracker.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/01-technical-intake-and-handoff.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.11 - Constraints recorded: budget, deadline, existing systems, hosting rules, brand rules
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents proposing architectures that violate client IT, hosting, or budget limits.
- **Satisfied when:** Technical intake notes record hard deadlines, budget ceiling, mandated stacks/clouds, and brand/legal constraints.
- **Evidence:** Intake/discovery constraints summary.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/01-technical-intake-and-handoff.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.12 - Assumptions written down and confirmed with the client; unconfirmed ones logged as risks
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Exposes silent assumptions (API stability, clean import data, single currency) before fixed-scope build.
- **Satisfied when:** Explicit assumptions list is reviewed with the client and any unverified items are logged in the project risk register.
- **Evidence:** Confirmed assumptions & risk log in discovery doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.13 - Priorities set (must / should / could) so cuts can be made when time runs short
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Enables clean scope trade-offs instead of cutting testing or security near launch.
- **Satisfied when:** Backlog items carry explicit priority tiers (`Must`/`Should`/`Could` or `P0`/`P1`/`P2`) agreed with Project Delivery/client.
- **Evidence:** Prioritized backlog in project tracker.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.14 - Requirements reviewed with the client before the build, using wireframes or a prototype where helpful (early validation)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Catches UX and workflow misunderstandings on cheap wireframes instead of built code.
- **Satisfied when:** Client and Project Delivery confirm requirements and key wireframes/flows before sprint implementation begins.
- **Evidence:** Sign-off note / meeting summary approving discovery & wireframes.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 1). Confidence: `HIGH`.

### CORE-REQ.15 - Change handling agreed: how new requests are recorded and who decides (Project Delivery owns the process)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents unbudgeted mid-sprint scope additions from derailing delivery timelines.
- **Satisfied when:** Project kickoff records that new/changed requirements route through Project Delivery for impact/cost approval before entering active sprints.
- **Evidence:** Kickoff/SOW change-control note.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.16 - "Definition of done" agreed for the project
- **Tag:** M — Aligns engineering, QA, and Project Delivery on what completes a ticket or milestone.
- **Satisfied when:** Project `README` or tracker records the active DoD (code review, CI checks, staging verification, and active checklist items).
- **Evidence:** Documented DoD in repo `README` or project board.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/review-gates-and-evidence.md` (Sec 2). Confidence: `HIGH`.

### CORE-REQ.17 - Existing site audited: URLs, content, integrations, traffic, ranking pages, forms, and what must be preserved
- **Tag:** C:MIGRATION — Prevents dropping high-traffic URLs, form leads, or legacy integrations during a rebuild.
- **Satisfied when:** Pre-migration crawl/audit inventories existing URLs, top-traffic/ranking pages, forms, and integrations with a preserve/redirect disposition for each.
- **Evidence:** Migration URL & integration audit sheet.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/modernization-and-migrations.md` (Sec 2) & `03-existing-system-assessment.md`. Confidence: `HIGH`.

### CORE-REQ.18 - Privacy and legal needs identified early; Legal decides the rules (consent, retention, cross-border data)
- **Tag:** C:PII — Ensures GDPR/DPDP/regulatory rules are scoped with Legal before database schemas and analytics ship.
- **Satisfied when:** Collected PII and target user regions are flagged to Legal (Category 12) and Legal's consent/retention/residency instructions are recorded.
- **Evidence:** Written Legal/Risk requirements confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) & `open-questions.md` (Sec 3.2). Confidence: `HIGH`.

### CORE-REQ.19 - Each requirement traceable to the test that proves it
- **Tag:** O — Provides end-to-end auditability on high-assurance or regulated engagements.
- **Satisfied when:** Traceability table/links map each requirement ID to its automated test or UAT test case ID.
- **Evidence:** Requirement-to-test traceability matrix.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 1). Confidence: `HIGH`.

### CORE-REQ.20 - Competitor or reference sites reviewed for expected features
- **Tag:** O — Surfaces implicit industry UX expectations early in discovery.
- **Satisfied when:** Discovery notes summarize benchmarked reference products and any adopted/rejected patterns.
- **Evidence:** Reference benchmark notes in discovery doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-REQ.21 - Success measures have a baseline (current traffic, conversion, load time) to compare against
- **Tag:** O — Enables objective post-launch impact measurement against pre-project numbers.
- **Satisfied when:** Pre-launch baseline metrics (traffic, conversion rate, Core Web Vitals, or task time) are recorded prior to cutover.
- **Evidence:** Pre-launch baseline metrics snapshot.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2). Confidence: `MEDIUM`.
