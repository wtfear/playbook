---
title: "Criteria: Core Documentation and Handover (CORE-DOC)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/technical-documentation.md"
  - "../../03-delivery-lifecycle/10-handover-and-support-transition.md"
---

# Criteria: Core Documentation and Handover (`CORE-DOC`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-DOC.01`–`CORE-DOC.16` (Mandatory items apply on Tier 2–3; `CORE-DOC.01`–`03` apply on all tiers including Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-DOC.01 - Overview of how the system works (components, data flow, hosting)
- **Tag:** M — Enables any engineer on the 20-member team or client's future team to understand the system without tribal knowledge.
- **Satisfied when:** `ARCHITECTURE.md` (or `README.md` architecture section) explains main components, request/data flow, and hosting topology.
- **Evidence:** Versioned `ARCHITECTURE.md` or `README.md` architecture section in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2, "ARCHITECTURE"). Confidence: `HIGH`.

### CORE-DOC.02 - Setup, run, build, and deploy instructions that someone else has followed successfully
- **Tag:** M — Guarantees documentation is accurate and reproducible by another team member rather than written from memory.
- **Satisfied when:** A second engineer (not the primary author) follows `README.md` / `RUNBOOK.md` setup, build, and deploy steps on a clean checkout with zero undocumented steps.
- **Evidence:** Peer verification note/PR approval confirming clean-checkout reproduction.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2) & `CORE-ENV.09`. Confidence: `HIGH`.

### CORE-DOC.03 - Configuration reference: names and purposes of settings, never secret values
- **Tag:** M — Prevents broken deploys from missing or misunderstood environment variables.
- **Satisfied when:** `.env.example` and/or `README.md` lists every required and optional environment variable, its purpose, and format/example with zero real secret values.
- **Evidence:** `.env.example` + config table in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.04 - List of all accounts and services: purpose, owner, renewal and cost, where access is held
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents orphaned vendor subscriptions or unknown login locations after launch.
- **Satisfied when:** Handover inventory table lists every hosting, DNS, DB, and SaaS vendor account, its purpose, billing owner, renewal cadence, and vault location.
- **Evidence:** Handover accounts & services register.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.05 - Credentials transferred through a secure channel, then rotated after the transfer
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Eliminates plaintext password sharing in email/chat and ensures post-transfer credential hygiene.
- **Satisfied when:** Credentials pass via encrypted password-vault share or one-time secret link (never plaintext email/Slack) and shared/bootstrap keys are rotated after client receipt.
- **Evidence:** Vault transfer record + post-transfer rotation confirmation.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2, "Credential Rotation"). Confidence: `HIGH`.

### CORE-DOC.06 - Source code and repository access transferred as agreed
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Delivers agreed IP ownership and repository admin rights to the client.
- **Satisfied when:** Client Git organization owns the repository (or client admin access is verified active) matching SOW terms (`CORE-ENV.11`).
- **Evidence:** Repo ownership/collaborator screenshot or transfer confirmation.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.07 - Backup and restore procedure documented
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures operators know where backups live and how to execute a restore under pressure.
- **Satisfied when:** `RUNBOOK.md` documents backup location, schedule, encryption/key notes, and step-by-step restore commands tested during `CORE-OPS.03`.
- **Evidence:** Restore section in `RUNBOOK.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.08 - Known issues, limitations, and technical debt listed
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Sets transparent expectations on deferred items and known constraints at handover.
- **Satisfied when:** Handover doc or issue tracker lists any accepted non-blocking bugs, architectural limits, and deferred backlog items.
- **Evidence:** Known-issues / deferred-debt list in handover doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.09 - Key technical decisions recorded
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents future engineers from accidentally reversing intentional architectural trade-offs.
- **Satisfied when:** Major stack, database, auth, and integration decisions are recorded as short ADRs or decision notes in the repo.
- **Evidence:** ADR files or decision log in `ARCHITECTURE.md`.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/engineering-decisions.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.10 - Admin or user guide covering the client's day-to-day tasks
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Enables client staff to manage content, users, and routine admin tasks without developer intervention.
- **Satisfied when:** Client-facing guide covers routine admin workflows (content edits, user/order management, exports) using screenshots or step-by-step instructions.
- **Evidence:** Client admin guide doc or link shared at handover.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.11 - What support is included after launch stated (Project Delivery owns the terms)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents unpaid post-launch scope confusion by aligning Engineering and client on Delivery-owned support boundaries.
- **Satisfied when:** Handover pack links or states the Project Delivery / Sales-defined post-launch support boundary, channels, and transition to maintenance retainer.
- **Evidence:** Support-boundary section in handover pack confirmed by Project Delivery.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2) & `open-questions.md` (`ENG-Q04`). Confidence: `HIGH`.

### CORE-DOC.12 - Handover session held and sign-off recorded
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Confirms the client team received walkthrough training and accepted handover artifacts.
- **Satisfied when:** Live handover walkthrough is completed with the client and written handover sign-off is archived with Project Delivery.
- **Evidence:** Handover meeting notes/recording + written client sign-off.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/review-gates-and-evidence.md` (Sec 2, Gate 4). Confidence: `HIGH`.

### CORE-DOC.13 - Short video walkthrough
- **Tag:** O — Provides an asynchronous reference for client staff who missed the live handover call.
- **Satisfied when:** Recorded walkthrough video covering admin workflows and ops basics is shared in the handover folder.
- **Evidence:** Handover video link.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-DOC.14 - Architecture diagram kept in the repository
- **Tag:** O — Keeps system topology visually clear alongside code changes.
- **Satisfied when:** Mermaid or image architecture diagram lives in `ARCHITECTURE.md` / `docs/` and matches deployed components.
- **Evidence:** Diagram path in repository.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.15 - Troubleshooting guide for common issues
- **Tag:** O — Speeds first-line triage for recurring operational issues.
- **Satisfied when:** `RUNBOOK.md` includes symptom -> check -> fix entries for common failure modes (queue stalls, auth errors, webhook retries).
- **Evidence:** Troubleshooting section in `RUNBOOK.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `HIGH`.

### CORE-DOC.16 - List of open-source licences in use (Legal owns licensing decisions)
- **Tag:** O — Supports enterprise IP due diligence when clients audit third-party package licenses.
- **Satisfied when:** Automated license export lists direct/transitive package licenses and flags any copyleft licenses for Legal review.
- **Evidence:** Generated license inventory report + Legal review note if flagged.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `HIGH`.
