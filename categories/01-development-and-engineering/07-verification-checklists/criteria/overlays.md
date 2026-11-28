---
title: "Criteria: Situational Overlays (OVR)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../overlays/README.md"
  - "../overlays/hotfix.md"
  - "../overlays/prototype.md"
  - "../overlays/takeover.md"
  - "../overlays/client-exit.md"
---

# Criteria: Situational Overlays (`OVR`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for all `58` overlay items across `OVR-HFX` (`13`), `OVR-PRO` (`13`), `OVR-TKV` (`16`), and `OVR-EXT` (`16`). Not approved agency policy until marked `status: approved`.

---

## Overlay 1: Emergency Production Hotfix (`OVR-HFX`)

### OVR-HFX.01 - Incident ticket logged with observed customer impact, severity, and reproduction steps
- **Tag:** M — Establishes shared incident context before anyone edits production code.
- **Satisfied when:** An incident issue/ticket exists with severity (`P0`/`P1`), observed symptoms, affected endpoints/users, and reproduction or log evidence before merge.
- **Evidence:** Incident ticket link + error/log excerpt.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 1–2). Confidence: `REPO`.

### OVR-HFX.02 - Rollback vs. roll-forward evaluated first (prefer reverting bad deploy when a recent release caused the outage)
- **Tag:** M — Prevents compounding a bad deploy with an unreviewed rushed patch.
- **Satisfied when:** The incident log records whether a recent deploy caused the issue and documents why a roll-forward hotfix was chosen over reverting to the last known good digest.
- **Evidence:** One-line rollback-vs-roll-forward note in incident ticket or hotfix PR.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 3, "Prefer Rollback Over Roll-Forward"). Confidence: `REPO`.

### OVR-HFX.03 - Dedicated hotfix branch (`hotfix/<issue-slug>`) cut directly from the current production release tag, never from an active feature branch
- **Tag:** M — Guarantees unreleased feature work is not accidentally shipped to production during an outage.
- **Satisfied when:** `git log` / PR base confirms the branch was created from the active production tag/commit and contains zero unrelated feature commits.
- **Evidence:** Hotfix PR diff/branch base check.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 2). Confidence: `REPO`.

### OVR-HFX.04 - Diff strictly scoped to the minimal fix (zero unrelated refactors, formatting sweeps, or unreleased features)
- **Tag:** M — Keeps blast radius small and speeds up emergency review.
- **Satisfied when:** Reviewer confirms every changed line in the PR directly addresses the incident root cause with zero unrelated edits.
- **Evidence:** PR diff inspection + reviewer approval.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 2, "Strict Minimal Diff Scope"). Confidence: `REPO`.

### OVR-HFX.05 - Fast-track peer review completed by a second engineer or Technical Lead focusing on side effects and blast radius
- **Tag:** M — Prevents single-engineer tunnel vision under production pressure.
- **Satisfied when:** At least one engineer or Technical Lead who did not author the diff approves the PR after checking side effects and blast radius.
- **Evidence:** PR approval record from a second team member.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 3, "Fast-Track Peer Review"). Confidence: `REPO`.

### OVR-HFX.06 - Secret and security sanity check passed (no hardcoded credentials, auth bypasses, or unsafe debug flags introduced)
- **Tag:** M — Stops emergency workarounds from opening security holes.
- **Satisfied when:** Secret scan / diff check confirms zero hardcoded keys, disabled auth checks, or verbose debug flags are present in the hotfix diff.
- **Evidence:** CI secret scan pass or reviewer security check note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-HFX.07 - Targeted regression test added or verified alongside automated CI build/test pass before deploy (unless Technical Lead signs an explicit CI waiver)
- **Tag:** M — Confirms the fix resolves the bug without breaking core paths.
- **Satisfied when:** CI test/build pipeline passes (or a signed Technical Lead waiver is logged for broken CI infra) and a test or reproduction script verifies the fixed path.
- **Evidence:** Passing CI run link + targeted test result (or written Tech Lead waiver).
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 2, "CI Verification Before Production"). Confidence: `REPO`.

### OVR-HFX.08 - Explicit rollback command or artifact digest confirmed before pushing the hotfix
- **Tag:** M — Guarantees immediate recovery if the hotfix worsens production.
- **Satisfied when:** The previous production image digest, release tag, or revert command is pasted in the incident ticket before deployment starts.
- **Evidence:** Rollback digest/command recorded in incident ticket.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-HFX.09 - Any schema or data-repair script tested on a non-production snapshot with a pre-execution backup taken
- **Tag:** C:DB — Prevents irreversible data corruption during emergency DB fixes.
- **Satisfied when:** A fresh DB snapshot/backup completes before running any hotfix migration/script, and the script executes cleanly on a non-prod copy first.
- **Evidence:** Backup timestamp/ID + staging dry-run log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-HFX.10 - Post-deploy production smoke check verifies the broken user journey works and error rates stabilize
- **Tag:** M — Confirms production actually recovered after deploy.
- **Satisfied when:** The previously failing endpoint/journey returns expected status in production and error-rate/latency metrics return to normal baseline.
- **Evidence:** Smoke-check result + post-deploy error/monitoring screenshot or log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `REPO`.

### OVR-HFX.11 - Incident status communicated to Project Delivery and affected client stakeholders
- **Tag:** M — Keeps Delivery and clients informed during and at resolution of an outage.
- **Satisfied when:** Status updates and final resolution notice are posted to Project Delivery / client channel per incident severity.
- **Evidence:** Timestamped status message / client notice link.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 3). Confidence: `REPO`.

### OVR-HFX.12 - Hotfix merged back into `main` and active staging branches immediately after production deploy
- **Tag:** M — Prevents the next normal release from re-introducing the fixed bug.
- **Satisfied when:** Follow-up merge PRs (or cherry-picks) land the exact hotfix commit into `main` and active staging branches with zero conflicts left unresolved.
- **Evidence:** Merged PR links into `main` and staging.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 2, "Mandatory Dual-Merge Back"). Confidence: `REPO`.

### OVR-HFX.13 - Follow-up ticket created for blameless post-incident review and any deferred test/hardening work
- **Tag:** M — Captures root cause and preventative fixes once production pressure subsides.
- **Satisfied when:** A follow-up ticket is created in the tracker scheduling the post-incident review and any deferred tests or cleanup.
- **Evidence:** Follow-up issue link.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 3, "Post-Mortem Requirement"). Confidence: `REPO`.

---

## Overlay 2: Prototype and Proof of Concept (`OVR-PRO`)

### OVR-PRO.01 - Single hypothesis or technical question to validate is written down with time-boxed scope
- **Tag:** M — Keeps prototypes focused on proving feasibility rather than drifting into unhardened production builds.
- **Satisfied when:** A brief PoC brief states the hypothesis, success/fail criteria, and agreed end date before coding starts.
- **Evidence:** PoC hypothesis brief in repo or ticket.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 2 & 6). Confidence: `REPO`.

### OVR-PRO.02 - Visible "Prototype / Not for Production" label or banner shown in the UI and repository `README`
- **Tag:** M — Prevents stakeholders from mistaking a demo for production-ready software.
- **Satisfied when:** Both the repo `README.md` and any demo UI header/footer display an explicit "Prototype — Not for Production Use" notice.
- **Evidence:** `README.md` header + UI screenshot.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 2 & 6). Confidence: `REPO`.

### OVR-PRO.03 - Zero real customer PII or production database dumps used (synthetic or mock data only)
- **Tag:** M — Eliminates privacy breach risk in unhardened prototype environments.
- **Satisfied when:** Seed/test datasets contain only synthetic/anonymized records, with zero real client customer records imported.
- **Evidence:** Seed script inspection / mock data confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/data-databases-and-test-data.md` (Sec 2, "Synthetic Data"). Confidence: `REPO`.

### OVR-PRO.04 - Zero production credentials or shared client secrets embedded; prototype runs in an isolated sandbox or ephemeral environment
- **Tag:** M — Contains any security flaw inside the throwaway environment.
- **Satisfied when:** Prototype uses dedicated sandbox/test API keys and isolated non-production hosting/DB instances with zero production credentials.
- **Evidence:** Env var inventory showing sandbox-only keys/targets.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2) & `open-questions.md` (`ENG-Q18`). Confidence: `REPO`.

### OVR-PRO.05 - Publicly reachable PoC demos are access-gated (basic auth, IP allow-list, or invite-only login) so unauthenticated users cannot abuse endpoints
- **Tag:** M — Prevents bots or crawlers from hitting unhardened endpoints or burning API credits.
- **Satisfied when:** Unauthenticated requests to any deployed PoC URL are blocked by basic auth, IP allow-list, or invite-only auth.
- **Evidence:** `curl` / browser check returning `401`/`403` without credentials.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-PRO.06 - Hard monthly/per-run spend cap and usage alerts set on AI provider dashboards (`ENG-Q21`)
- **Tag:** C:AI — Prevents runaway prototype loops from generating uncapped AI API bills.
- **Satisfied when:** Provider billing dashboard shows an active hard monthly spend cap and alert threshold before any live AI demo runs.
- **Evidence:** Provider billing limit screenshot or config confirmation.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q21`). Confidence: `REPO`.

### OVR-PRO.07 - Source code committed to a dedicated repo/branch with `.env.example` and no committed secrets
- **Tag:** M — Preserves PoC artifacts cleanly without leaking credentials into Git.
- **Satisfied when:** Code lives in a dedicated repo/branch with `.env.example` and passes secret scanning with zero committed keys.
- **Evidence:** Repo link + secret scan pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `REPO`.

### OVR-PRO.08 - Minimal `README` documents local setup, required env vars, and how to run the demo
- **Tag:** M — Lets another engineer on the 20-member team run or evaluate the PoC without the original author.
- **Satisfied when:** Following `README.md` commands on a clean machine starts and runs the prototype demo.
- **Evidence:** `README.md` verified by a second engineer.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `REPO`.

### OVR-PRO.09 - Core hypothesis walkthrough demonstrated and recorded against the agreed validation goal
- **Tag:** M — Proves whether the technical hypothesis passed or failed.
- **Satisfied when:** Live demo or recorded walkthrough tests the hypothesis against `OVR-PRO.01` criteria and logs the outcome.
- **Evidence:** Demo recording / validation summary note.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 2). Confidence: `REPO`.

### OVR-PRO.10 - Explicit post-PoC recommendation recorded: discard, refactor, or rebuild cleanly from scratch
- **Tag:** M — Stops throwaway code from quietly becoming production tech debt.
- **Satisfied when:** Evaluation report explicitly recommends discard, targeted refactor, or clean rebuild with rationale.
- **Evidence:** Prototype Evaluation & Recommendation Report.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 2 & 6). Confidence: `REPO`.

### OVR-PRO.11 - Written client acknowledgment confirms skipped production hardening (security, scale, availability, compliance) before demo handover
- **Tag:** M — Protects the agency if a client asks for prototype code or deploys it independently.
- **Satisfied when:** Written message/SOW note from client/Delivery confirms the PoC is unhardened and not licensed/warranted for production traffic.
- **Evidence:** Written client/Delivery acknowledgment.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 5 & 7). Confidence: `REPO`.

### OVR-PRO.12 - Ephemeral demo hosting scheduled for teardown or archive once evaluation concludes
- **Tag:** O — Prevents orphaned cloud instances and ongoing demo spend.
- **Satisfied when:** A calendar/ticket reminder or auto-expire rule schedules teardown after the agreed evaluation window.
- **Evidence:** Teardown ticket / TTL setting.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/prototypes-and-proofs-of-concept.md` (Sec 2). Confidence: `REPO`.

### OVR-PRO.13 - Key technical learnings captured as a brief note or ADR if transitioning to a full build
- **Tag:** O — Transfers architectural findings cleanly to the production build team.
- **Satisfied when:** Findings on API limits, latency, or library quirks are summarized in the project ADR or PoC report.
- **Evidence:** ADR / PoC learnings section.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/architecture-and-technical-decisions.md` (Sec 2). Confidence: `REPO`.

---

## Overlay 3: Existing Project Takeover (`OVR-TKV`)

### OVR-TKV.01 - Full custody inventory completed: repositories, cloud accounts, domains/DNS, CI/CD, and third-party vendor consoles
- **Tag:** M — Surfaces missing access or stranded vendor accounts before development starts.
- **Satisfied when:** Inventory table lists every repo, cloud account, DNS host, CI runner, and external service with current owner/billing status.
- **Evidence:** Takeover Custody Inventory table.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/03-existing-system-assessment.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.02 - Verified baseline backup of production database, storage, and env config captured *before* making any code or infra edits
- **Tag:** M — Guarantees clean recovery if fragile legacy infra breaks during initial inspection.
- **Satisfied when:** Fresh backup/snapshot of production DB, object storage, and encrypted env config is completed and checksum/restore-verified prior to first edit.
- **Evidence:** Backup ID + restore-verification log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.03 - Previous agency/contractor access revoked and all shared admin passwords, DB credentials, and API keys rotated
- **Tag:** M — Eliminates lingering third-party access to production systems (`ENG-Q22`).
- **Satisfied when:** Former vendor/contractor accounts are removed from Git, cloud IAM, and vendor consoles, and shared DB/API secrets are rotated.
- **Evidence:** Access audit diff + credential rotation confirmation log.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 2 & 6) & `open-questions.md` (`ENG-Q22`). Confidence: `REPO`.

### OVR-TKV.04 - Git history and working tree scanned for leaked secrets; any exposed keys rotated immediately
- **Tag:** M — Catches credentials committed by prior teams before the agency assumes maintenance.
- **Satisfied when:** Automated secret scanner (e.g., Gitleaks — candidate example) scans full Git history and every detected live credential is rotated and documented.
- **Evidence:** Secret-scan report + rotation confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2) & `open-questions.md` (`ENG-Q10`). Confidence: `REPO`.

### OVR-TKV.05 - Dependency, runtime EOL, and CVE vulnerability audit executed and critical exposures flagged
- **Tag:** M — Identifies unsupported runtimes and known critical CVEs inherited from the prior build.
- **Satisfied when:** Package audit (`npm audit`/`pip-audit`/OSV — candidate examples) and runtime version check run against the repo and all critical/EOL findings are logged.
- **Evidence:** Dependency/CVE audit output + EOL summary.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.06 - Reproducible local/containerized dev environment documented so any engineer on the 20-member team can build and run the app
- **Tag:** M — Eliminates single-developer setup bottlenecks on legacy codebases.
- **Satisfied when:** `README.md` + container/compose config enables a second engineer to boot and run the app locally from scratch.
- **Evidence:** Clean-machine setup verified by a second engineer.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.07 - Separate staging environment verified with zero shared credentials or live customer data bleed from production (`ENG-Q18`)
- **Tag:** M — Stops legacy bug fixes from corrupting production data during testing.
- **Satisfied when:** Staging runs on isolated DB/storage instances with distinct non-prod credentials and anonymized/synthetic data.
- **Evidence:** Staging env config comparison confirming isolated DB/bucket/keys.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q18`). Confidence: `REPO`.

### OVR-TKV.08 - Automated CI pipeline established (at minimum build, lint, and existing/smoke test execution on PRs)
- **Tag:** M — Prevents blind deployments into fragile legacy code.
- **Satisfied when:** CI workflow runs automatically on pull requests and blocks merge when build, lint, or smoke tests fail.
- **Evidence:** CI workflow file + passing PR run link.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.09 - Characterization / smoke tests added around critical business journeys before refactoring (`CORE-TDES.05`)
- **Tag:** M — Locks down existing behavior before any legacy code is modified.
- **Satisfied when:** Automated characterization/smoke tests cover primary login, checkout, or core API flows and pass against the baseline build.
- **Evidence:** Characterization test suite + green CI run.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-07-test-design-techniques.md` (`CORE-TDES.05`). Confidence: `REPO`.

### OVR-TKV.10 - Current deploy and rollback procedure tested in staging (or documented from live infra)
- **Tag:** M — Ensures the team can safely deploy and revert before touching production.
- **Satisfied when:** Deployment and rollback steps are documented in `RUNBOOK.md` and executed at least once on staging.
- **Evidence:** `RUNBOOK.md` deploy section + staging deploy/rollback log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.11 - Personal data storage, logging, and third-party data flows audited for obvious exposure gaps
- **Tag:** C:PII — Surfaces unencrypted PII, public buckets, or PII-leaking logs inherited from prior authors.
- **Satisfied when:** Inspection verifies storage buckets are private, DB/backups are encrypted, and logs do not dump raw PII or tokens.
- **Evidence:** PII/storage inspection checklist note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### OVR-TKV.12 - Pre-existing defects, security gaps, and tech debt baselined in a dated Takeover Assessment Report
- **Tag:** M — Creates an objective baseline separating inherited flaws from new agency work.
- **Satisfied when:** Dated assessment report catalogs discovered bugs, CVEs, architectural risks, and missing tests prior to feature sprint start.
- **Evidence:** Dated Takeover Assessment Report link.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 2 & 6). Confidence: `REPO`.

### OVR-TKV.13 - Sales and Legal notified of pre-existing defects/vulnerabilities for SOW liability boundary alignment (`ENG-Q05`)
- **Tag:** M — Protects the agency from unwarranted liability for third-party legacy defects.
- **Satisfied when:** Takeover Assessment Report summary is shared with Sales/Legal and linked to the SOW/liability addendum before feature work.
- **Evidence:** Written handoff confirmation to Sales/Legal.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q05`) & `existing-project-takeovers.md` (Sec 4 & 7). Confidence: `REPO`.

### OVR-TKV.14 - Phased stabilization vs. new-feature backlog agreed with client and Project Delivery
- **Tag:** M — Aligns expectations on urgent stabilization fixes vs. new feature velocity.
- **Satisfied when:** Prioritized remediation backlog is reviewed and approved with client and Project Delivery.
- **Evidence:** Approved stabilization backlog / sprint plan.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 2 & 6). Confidence: `REPO`.

### OVR-TKV.15 - Rewrite-vs-remediate recommendation documented when architecture or EOL debt blocks safe maintenance
- **Tag:** O — Prevents sunk-cost patching on unsalvageable codebases.
- **Satisfied when:** Where EOL/structural debt prevents safe patching, a brief cost-vs-risk comparison recommends targeted rewrite vs. incremental remediation.
- **Evidence:** Rewrite-vs-remediate ADR/note.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/existing-project-takeovers.md` (Sec 5). Confidence: `REPO`.

### OVR-TKV.16 - Basic uptime/error monitoring verified or added if the inherited system had none
- **Tag:** O — Gives visibility into legacy stability during stabilization.
- **Satisfied when:** Health endpoint probe and error tracker report live alerts to the team channel.
- **Evidence:** Monitoring/alert test confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `REPO`.

---

## Overlay 4: Client Exit and Retirement (`OVR-EXT`)

### OVR-EXT.01 - Written offboarding or decommissioning authorization obtained from both Technical Owner and Client Representative
- **Tag:** M — Prevents accidental or unauthorized teardown or offboarding.
- **Satisfied when:** Signed/written exit or decommissioning approval from both the Technical Owner and Client Representative is archived before executing exit steps.
- **Evidence:** Written authorization record.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 2 Caution). Confidence: `REPO`.

### OVR-EXT.02 - Consumer/user advance retirement notice sent and acknowledged (for product sunsets)
- **Tag:** O — Gives active users notice before retiring live services.
- **Satisfied when:** Broadcast notice log and client acknowledgment confirm retirement dates were communicated ahead of shutdown.
- **Evidence:** Notification log + client acknowledgment (`Gate G1`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 3, Gate G1). Confidence: `REPO`.

### OVR-EXT.03 - Complete repository, infrastructure-as-code, architecture, and runbook handover inventory delivered to client
- **Tag:** M — Ensures the client retains full operational knowledge after agency exit.
- **Satisfied when:** Client receives and confirms access to all source repos, IaC definitions, architecture docs, and `RUNBOOK.md`.
- **Evidence:** Handover asset checklist signed/confirmed by client.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `REPO`.

### OVR-EXT.04 - Complete data export generated with SHA-256 checksums and client receipt confirmed
- **Tag:** M — Guarantees complete, verifiable data transfer at engagement end.
- **Satisfied when:** Exported DB/storage archive is delivered to client-designated storage with matching SHA-256 checksums and written client receipt.
- **Evidence:** SHA-256 checksum log + client delivery receipt (`Gate G3`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 3 Gate G3 & Sec 4). Confidence: `REPO`.

### OVR-EXT.05 - Client-owned billing, cloud accounts, domains, DNS, and third-party vendor custody confirmed
- **Tag:** M — Eliminates stranded agency credit cards or domain lockouts post-exit.
- **Satisfied when:** Account audit confirms zero remaining agency payment methods or primary ownership on client domains, cloud orgs, or SaaS vendors.
- **Evidence:** Billing/ownership confirmation list.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2) & `open-questions.md` (`ENG-Q02`, `ENG-Q09`). Confidence: `REPO`.

### OVR-EXT.06 - Active traffic cutover or cessation verified before any teardown or access removal
- **Tag:** M — Prevents disconnecting live client operations prematurely.
- **Satisfied when:** Monitoring/DNS confirms cutover is complete or business traffic has ceased, with written client go-ahead via Project Delivery.
- **Evidence:** Traffic/cutover verification + Delivery sign-off (`Gate G2`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 3, Gate G2). Confidence: `REPO`.

### OVR-EXT.07 - DNS TTLs lowered and redirect or HTTP `410 Gone` tombstone configured (for retired public endpoints)
- **Tag:** O — Prevents stale DNS caches and cleanly signals retired URLs.
- **Satisfied when:** DNS TTL is lowered prior to cutover and retired endpoints return HTTP `301` or `410 Gone`.
- **Evidence:** DNS/HTTP status query output (`Gate G4`).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 3, Gate G4). Confidence: `REPO`.

### OVR-EXT.08 - **Scoped agency revocation only:** revoke/delete ONLY agency IAM users, roles, repo seats, VPN access, and CI tokens
- **Tag:** M — Removes agency access cleanly without disrupting client-owned users or services.
- **Satisfied when:** Audit log confirms every agency engineer IAM user, cross-account role, repo collaborator seat, and CI deploy token has been revoked while client owner accounts remain intact.
- **Evidence:** IAM/Git member audit showing zero agency seats remaining.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4.2, "Scoped Agency Access Revocation"). Confidence: `REPO`.

### OVR-EXT.09 - **No unilateral key/asset deletion:** zero agency-initiated deletion of client-owned KMS master keys, shared encryption keys, or live client cloud assets
- **Tag:** M — Prevents irreversible cryptographic lockouts or accidental destruction of client property.
- **Satisfied when:** Exit review confirms zero agency actions deleted client KMS keys, encryption keys, or non-agency cloud resources.
- **Evidence:** CloudTrail/audit check + peer exit verification.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4.2–4.3). Confidence: `REPO`.

### OVR-EXT.10 - Any client-account cryptographic purge or resource teardown executed or explicitly authorized in writing by the client's infra owner
- **Tag:** M — Ensures irreversible destruction in client accounts is strictly client-executed or client-authorized.
- **Satisfied when:** Either the client's infra owner executes the purge directly, or signed written authorization specifies the exact resource IDs to delete.
- **Evidence:** Signed client authorization or client-executed confirmation.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4.3). Confidence: `REPO`.

### OVR-EXT.11 - Agency-hosted temporary staging databases, backups, and local engineer copies sanitized/removed (NIST SP 800-88 aligned)
- **Tag:** M — Ensures no client data lingers on agency servers or developer machines after exit.
- **Satisfied when:** Agency-managed staging DBs/buckets are deleted with provider deletion logs archived, and engineers confirm local repo/DB dump cleanup.
- **Evidence:** Provider deletion log + team cleanup confirmation.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 4.4, NIST SP 800-88). Confidence: `REPO`.

### OVR-EXT.12 - Agency-side secrets/vault entries for the client archived or rotated/purged per retention rules
- **Tag:** M — Prevents stale client credentials from sitting in the agency password vault.
- **Satisfied when:** Agency vault folder for the client is purged (or access-locked/archived per Legal retention notice) after client rotates keys.
- **Evidence:** Vault cleanup log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/client-constraints-and-enterprise-access.md` (Sec 2). Confidence: `REPO`.

### OVR-EXT.13 - Outbound webhooks, cron jobs, and third-party integrations pointing to agency endpoints disconnected
- **Tag:** M — Stops orphan webhook traffic or failing scheduled jobs after offboarding.
- **Satisfied when:** All client-to-agency webhooks, shared Slack/alert hooks, and agency-hosted cron triggers are disabled or repointed to client endpoints.
- **Evidence:** Integration/webhook disconnect verification.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 5). Confidence: `REPO`.

### OVR-EXT.14 - Agency monitoring, PagerDuty/alerting, and error-tracking projects silenced or transferred to client
- **Tag:** O — Prevents phantom alerts to agency on-call after handover.
- **Satisfied when:** Error trackers, uptime monitors, and alert rules are transferred to client ownership or archived.
- **Evidence:** Monitoring transfer/archive confirmation.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 5). Confidence: `REPO`.

### OVR-EXT.15 - Billing audit confirms agency-side cloud/vendor spend for the client drops to `$0.00` after exit
- **Tag:** M — Prevents unnoticed post-exit cloud charges on agency accounts.
- **Satisfied when:** Post-exit billing console check (e.g., 48 hours after teardown) confirms `$0.00` daily run rate on agency-owned resources for the project.
- **Evidence:** Billing console check / `$0.00` confirmation.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 5, "Billing Audit"). Confidence: `REPO`.

### OVR-EXT.16 - Formal written offboarding sign-off archived via Project Delivery and Legal/Risk
- **Tag:** M — Closes contractual and technical responsibility cleanly.
- **Satisfied when:** Written closure sign-off from Project Delivery (and Legal/Risk if statutory retention applies) is archived in the project record.
- **Evidence:** Signed offboarding confirmation (`Gate G5` / closure record).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/12-retirement-and-client-exit.md` (Sec 3 Gate G5). Confidence: `REPO`.
