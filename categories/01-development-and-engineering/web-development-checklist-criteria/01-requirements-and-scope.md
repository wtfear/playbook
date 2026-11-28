---
title: "Checklist Criteria 01: Requirements and Scope"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../web-development-checklist.md"
  - "../03-delivery-lifecycle/01-technical-intake-and-handoff.md"
  - "../03-delivery-lifecycle/02-discovery-and-requirements.md"
  - "../04-engineering-standards/validation-across-lifecycle.md"
  - "../coverage-matrix.md"
---

# Checklist Criteria 01: Requirements and Scope

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** This document contains proposed background criteria for evaluation. It does not constitute approved agency policy, mandatory instruction, or contractual commitment until formally reviewed and marked with `status: approved`.

---

### W01.01 - Business goal and success measures written in plain language
- **Tag:** M
- **Why required:** Without a clear business goal and measurable outcomes, developers optimize for technical guesses rather than client value, leading to finished software that fails to solve the client's actual problem.
- **Satisfied when:** A written project brief or discovery note contains (1) a 1-3 sentence problem/goal statement free of technical jargon and (2) at least one observable outcome metric, confirmed in writing by the client or Project Delivery lead.
- **Reference values:** none
- **Decide per project:** Specific target business metrics and success measures (owned by Sales and Project Delivery).
- **N/A when:** Purely internal exploratory spike with no client deliverable, or an emergency production hotfix where restoration of service is the sole goal.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2, "Elicitation of the core business problem"); `categories/01-development-and-engineering/coverage-matrix.md` (Section 1). Confidence: `REPO`.

### W01.02 - Users and roles identified, with their main journeys
- **Tag:** M
- **Why required:** Unidentified user roles cause missing permission boundaries, broken workflows for secondary users (such as admins or moderators), and late-stage authorization rewrites.
- **Satisfied when:** Every distinct user type (for example anonymous visitor, registered customer, staff editor, administrator) is listed in the discovery document alongside their primary end-to-end tasks, and no major feature lacks an assigned actor role.
- **Reference values:** none
- **Decide per project:** Exact role names and permission matrix per project (Product/Client with Project Delivery).
- **N/A when:** Backend-only system or single-purpose utility with no human user roles (only system-to-system actors, which are still listed as system consumers).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2, "intended user personas"); `categories/01-development-and-engineering/coverage-matrix.md` (Section 1). Confidence: `REPO`.

### W01.03 - Scope written as in-scope and out-of-scope lists, agreed with the client
- **Tag:** M
- **Why required:** Unstated exclusions lead clients to assume adjacent features (such as copywriting, data entry, or custom admin dashboards) are included in fixed-fee builds, causing unpaid scope creep and billing disputes.
- **Satisfied when:** A shared scope document or SOW addendum contains explicit bulleted "In Scope" and "Out of Scope" lists, with written client confirmation (email, signed SOW, or issue tracker sign-off) prior to build start.
- **Reference values:** none
- **Decide per project:** Exact feature inclusions and exclusions (owned by Sales and Project Delivery).
- **N/A when:** Never N/A for client-facing builds; only N/A for internal non-billable experiments.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2, "Explicit documentation of project assumptions, dependencies, and exclusions"); `categories/01-development-and-engineering/coverage-matrix.md` (Section 1). Confidence: `REPO`.

### W01.04 - Functional requirements listed as individual, testable items
- **Tag:** M
- **Why required:** Vague prose paragraphs hide conflicting expectations and make it impossible to estimate effort or verify whether a feature is complete at UAT.
- **Satisfied when:** Each feature is broken into discrete numbered items or backlog tickets, each describing one observable system behavior that can be demonstrated as pass/fail.
- **Reference values:** none
- **Decide per project:** Requirements format (Markdown spec vs. issue tracker tickets, tracked in `03-delivery-lifecycle/02-discovery-and-requirements.md` Section 5).
- **N/A when:** Exploratory throwaway prototypes where only a single hypothesis is tested (`05-engagement-patterns/prototypes-and-proofs-of-concept.md`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2, "Definition of functional requirements"). Confidence: `REPO`.

### W01.05 - Non-functional requirements stated: performance, security, accessibility, browser and device support, availability, SEO, languages
- **Tag:** M
- **Why required:** Ignoring quality attributes until launch forces expensive architectural rewrites (such as switching from client-side rendering to SSR for SEO, or retrofitting multi-language routing and accessibility).
- **Satisfied when:** The project specification has an explicit entry (target value or explicit "not required") for each of the seven listed dimensions: performance, security, accessibility, browser/device matrix, availability, SEO, and languages.
- **Reference values:** ISO/IEC 25010:2023 defines 9 software product quality characteristics including Performance Efficiency, Security, Interaction Capability (accessibility), and Reliability (`https://www.iso.org/standard/78176.html`, ISO, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Target page load/API latency, WCAG conformance level, supported browser/OS versions, uptime expectations, and supported locales (Development advises; Project Delivery and client agree).
- **N/A when:** Individual sub-dimensions may be marked N/A (for example SEO on an authenticated internal portal), but the overall NFR review is mandatory.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2); `research/rn-01-iso-25010-software-quality.md` (Section 3). Confidence: `REPO`.

### W01.06 - Acceptance criteria written for each major feature
- **Tag:** M
- **Why required:** Without pre-agreed pass/fail criteria, client UAT devolves into subjective aesthetic debates and endless unpaid revisions before final invoice sign-off.
- **Satisfied when:** Every major feature or milestone ticket has bulleted Given/When/Then or checklist conditions that a tester other than the developer can execute to get a deterministic pass or fail result.
- **Reference values:** none
- **Decide per project:** Acceptance criteria format (Gherkin vs. checklist, tracked in `coverage-matrix.md` Section 1) and feature-specific conditions (Project Delivery with client).
- **N/A when:** Exploratory throwaway prototypes (`05-engagement-patterns/prototypes-and-proofs-of-concept.md`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2, "Formulation of verifiable Acceptance Criteria"); `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Section 4). Confidence: `REPO`.

### W01.07 - Data to be collected or stored listed, with its sensitivity (personal, financial, confidential)
- **Tag:** M
- **Why required:** Failing to classify data upfront leads to storing sensitive personal or financial fields in plain logs, unencrypted backups, or non-compliant third-party tools, creating legal and breach liability.
- **Satisfied when:** A data inventory table lists every entity/field group collected or persisted by the system, tagged with its sensitivity class (public, internal/confidential, personal/PII, or financial/regulated), and linked to Legal/Security requirements where PII or financial data is present.
- **Reference values:** none
- **Decide per project:** Data classification mapping and statutory compliance obligations (Legal, Security & Risk in `12-legal-security-and-risk-management` decides compliance rules; Development documents technical fields).
- **N/A when:** Purely static brochure websites with zero forms, zero user accounts, and zero tracking/storage.
- **Basis:** `templates/foundation-document-template.md` (Section 8, "Data Classification & Lifecycle"); `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Section 1 & 7). Confidence: `REPO`.

### W01.08 - Third-party services and integrations the project needs listed
- **Tag:** M
- **Why required:** Undiscovered third-party APIs surface hidden subscription costs, vendor rate limits, or missing sandbox accounts mid-sprint, stalling delivery or forcing agency credit cards onto client infrastructure.
- **Satisfied when:** A written dependency list names every external service (payments, email, SMS, auth, maps, AI, analytics, storage), its purpose, who owns the billing account, and whether sandbox credentials exist.
- **Reference values:** none
- **Decide per project:** Specific vendor selections and account ownership (Client vs. Agency, tracked in `open-questions.md` `ENG-Q02`; Finance and Sales govern billing ownership).
- **N/A when:** Standalone applications with zero external APIs or third-party SaaS services.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Section 2, "Client vs. Agency Account Ownership"); `templates/foundation-document-template.md` (Section 7, "External Dependencies"). Confidence: `REPO`.

### W01.09 - Content inventory: what content exists, who supplies it, and by when
- **Tag:** M
- **Why required:** Waiting on missing client copy, product photos, or legal text at the end of a build delays launch, leaves placeholder text in production, or forces developers to do unpaid content entry.
- **Satisfied when:** A content inventory lists every page or content type, marks whether source material already exists or must be created, names the responsible party (client or Marketing), and states a due date.
- **Reference values:** none
- **Decide per project:** Content supply deadlines and responsibility (owned by Project Delivery and Marketing with client).
- **N/A when:** Pure backend API or internal developer tool with no editorial copy, marketing pages, or client-supplied media.
- **Basis:** `research/01-development-and-engineering/validation-log.md` (Scenario Walkthrough 1, line 33: "Content inventory gathered from client"). Confidence: `REPO`.

### W01.10 - Client-side dependencies listed (assets, access, approvals, content) with dates
- **Tag:** M
- **Why required:** Unrecorded client dependencies (such as DNS registrar access, Meta Business verification, or cloud IAM invites) silently stall engineering sprints while making the agency appear behind schedule.
- **Satisfied when:** A dependency checklist records every item required from the client (accounts, API keys, brand assets, legal copy, stakeholder approvals) with a named client contact and target delivery date, tracked in the project management tool.
- **Reference values:** none
- **Decide per project:** Specific dependency due dates and schedule buffer rules (owned by Project Delivery in `11-project-delivery-and-client-service`).
- **N/A when:** Internal agency projects with no external client.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/client-constraints-and-enterprise-access.md` (Section 7, "Accounts for client access provisioning lead times"); `03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2). Confidence: `REPO`.

### W01.11 - Constraints recorded: budget, deadline, existing systems, hosting rules, brand rules
- **Tag:** M
- **Why required:** Designing an architecture ignorant of hosting restrictions, fixed deadlines, or brand rules causes wasted design work that cannot be deployed or approved.
- **Satisfied when:** The project brief explicitly records hard delivery dates, budget/tier limits, mandatory existing systems to integrate or keep, hosting/region restrictions, and brand guidelines (or explicitly records "none" for any absent constraint).
- **Reference values:** none
- **Decide per project:** Budget, deadline, and commercial constraints (Sales and Project Delivery); hosting/compliance constraints (client and Legal).
- **N/A when:** Never N/A for client engagements.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/01-technical-intake-and-handoff.md` (Section 2, "Identification of non-standard client technical constraints"). Confidence: `REPO`.

### W01.12 - Assumptions written down and confirmed with the client; unconfirmed ones logged as risks
- **Tag:** M
- **Why required:** Unstated assumptions (such as assuming a legacy API supports webhooks or that the client has clean CSV exports) turn into surprise mid-project blockers and unbudgeted rework.
- **Satisfied when:** An "Assumptions & Risks" section in the discovery brief lists all technical and operational assumptions, marks each as confirmed by the client in writing or logged as an open risk with a mitigation/spike plan.
- **Reference values:** none
- **Decide per project:** Project-specific assumptions and risk tolerance (Development identifies technical assumptions; Sales/Project Delivery confirms with client).
- **N/A when:** Never N/A for scoped builds.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/01-technical-intake-and-handoff.md` (Section 2); `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2). Confidence: `REPO`.

### W01.13 - Priorities set (must / should / could) so cuts can be made when time runs short
- **Tag:** M
- **Why required:** When every feature is marked top priority, schedule pressure forces rushed testing or skipped security checks instead of orderly scope deferrals.
- **Satisfied when:** Every listed requirement or backlog epic carries a priority tag (such as Must / Should / Could or P1 / P2 / P3), and the client or Project Delivery has confirmed which items can be deferred if timeline pressure arises.
- **Reference values:** none
- **Decide per project:** Feature priority rankings and cut-line decisions (owned by Project Delivery and client).
- **N/A when:** Fixed single-feature micro-engagements or emergency hotfixes where only one atomic change exists.
- **Basis:** `GAP: repo is silent` (Prioritization frameworks such as MoSCoW are not yet documented in `03-delivery-lifecycle/02-discovery-and-requirements.md`). Confidence: `UNVERIFIED`.

### W01.14 - Requirements reviewed with the client before the build, using wireframes or a prototype where helpful (early validation)
- **Tag:** M
- **Why required:** Misunderstandings caught in wireframes or plain-language walkthroughs take hours to fix; caught after implementation, they take weeks of rework.
- **Satisfied when:** A recorded walkthrough or written client confirmation exists showing the client reviewed the requirements (and wireframes/prototype if UI-heavy) before implementation sprint 1 begins.
- **Reference values:** none
- **Decide per project:** Whether wireframes or clickable prototypes are included in discovery scope (Sales and Project Delivery).
- **N/A when:** Backend-only APIs or automated pipelines with no user interface (still requires written requirements walkthrough, just without wireframes).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Section 1, "Early Requirements Validation"); `categories/01-development-and-engineering/03-delivery-lifecycle/04-experience-and-solution-design.md` (Section 5). Confidence: `REPO`.

### W01.15 - Change handling agreed: how new requests are recorded and who decides (Project Delivery owns the process)
- **Tag:** M
- **Why required:** Without an agreed intake channel for new requests, clients message developers directly on chat apps with "quick tweaks", causing untracked scope creep and broken sprint commitments.
- **Satisfied when:** The project kickoff notes or SOW specify the single channel/form for change requests, state that Development assesses technical impact before implementation, and name the Project Delivery/client approver role.
- **Reference values:** none
- **Decide per project:** Change order approval thresholds and billing process (owned by Project Delivery in `11-project-delivery-and-client-service` and Sales).
- **N/A when:** Internal non-client experiments.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2 & 4, referencing `11-project-delivery-and-client-service/README.md`). Confidence: `REPO`.

### W01.16 - "Definition of done" agreed for the project
- **Tag:** M
- **Why required:** If "done" means "works on developer's laptop" to the engineer and "live on custom domain with analytics and training" to the client, handover stalls and final payment is delayed.
- **Satisfied when:** A written Definition of Done checklist is recorded in the project brief or repository README specifying required verification steps (testing, staging sign-off, deployment, handover docs) and agreed by Project Delivery and Engineering.
- **Reference values:** none
- **Decide per project:** Project-specific DoD gates based on risk tier (Engineering and Project Delivery).
- **N/A when:** Never N/A for client deliverables.
- **Basis:** `research/01-development-and-engineering/evidence-register.md` (EVD-04, GitLab Professional Services Delivery Methodology: "Enforces Definition of Ready (DoR) ... and Definition of Done (DoD)"); `research/rn-01-iso-25010-software-quality.md` (Section 5). Confidence: `REPO`.

### W01.17 - Existing site audited: URLs, content, integrations, traffic, ranking pages, forms, and what must be preserved
- **Tag:** C:MIGRATION
- **Why required:** Replacing a live site without auditing existing URLs, forms, and traffic sources destroys search rankings, breaks inbound leads, and drops hidden third-party integrations.
- **Satisfied when:** An audit spreadsheet or document exists containing (1) exported current URL inventory, (2) top landing/ranking pages from analytics or Search Console, (3) list of active forms and integrations, and (4) explicit list of URLs/assets to preserve or redirect.
- **Reference values:** none
- **Decide per project:** Which legacy pages/metrics must be preserved (Client and Marketing with Development).
- **N/A when:** `MIGRATION` flag is not ticked (greenfield build replacing no existing live site).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/03-existing-system-assessment.md` (Section 2); `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Section 2). Confidence: `REPO`.

### W01.18 - Privacy and legal needs identified early; Legal decides the rules (consent, retention, cross-border data)
- **Tag:** C:PII
- **Why required:** Discovering GDPR, DPDP Act, or regional data-residency mandates late in a build can invalidate the chosen hosting region, analytics tools, or database schema.
- **Satisfied when:** Legal/Security has reviewed the project's data inventory (`W01.07`) and target user regions, and documented applicable consent, retention, and data-residency requirements for Engineering to implement.
- **Reference values:** none
- **Decide per project:** Applicable privacy laws, consent rules, retention periods, and cross-border transfer rules (owned by Legal, Security & Risk in `12-legal-security-and-risk-management`).
- **N/A when:** `PII` flag is not ticked (system collects, processes, and stores zero personal data).
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (Section 3.2, "Foreign Clients and Cross-Border Data Privacy"); `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Section 7). Confidence: `REPO`.

### W01.19 - Each requirement traceable to the test that proves it
- **Tag:** O
- **Why worth doing:** Links every promised feature directly to a concrete test case, preventing critical requirements from being forgotten before UAT.
- **Do it when:** High-assurance or regulated Tier 3 engagements, or complex multi-milestone builds where formal audit proof is required.
- **Satisfied when:** A traceability table or linked issue matrix maps each functional requirement ID to at least one automated test path or manual UAT verification step.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Section 2 & 6, "Requirements Traceability Matrix"). Confidence: `REPO`.

### W01.20 - Competitor or reference sites reviewed for expected features
- **Tag:** O
- **Why worth doing:** Surfaces implicit domain expectations early (such as standard checkout filters or booking flows) that clients forget to mention verbally.
- **Do it when:** Greenfield builds or redesigns in unfamiliar client industries where user expectations are shaped by established competitors.
- **Satisfied when:** A brief discovery note lists 2–5 reference URLs with bulleted notes on features to adopt or avoid.
- **Basis:** `GAP: repo is silent`. Confidence: `UNVERIFIED`.

### W01.21 - Success measures have a baseline (current traffic, conversion, load time) to compare against
- **Tag:** O
- **Why worth doing:** Without a pre-launch baseline, neither the agency nor the client can objectively prove whether a redesign or performance optimization improved outcomes.
- **Do it when:** Redesigns, migrations (`MIGRATION`), or performance/conversion optimization engagements.
- **Satisfied when:** Current-state metrics (e.g., Lighthouse mobile score, monthly organic sessions, conversion rate) are recorded with measurement dates before build work alters the live site.
- **Basis:** `GAP: repo is silent`. Confidence: `UNVERIFIED`.
