---
title: "Criteria: Part 2 — Static Testing (CORE-TSTA)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core-testing-checklist.md"
  - "../../../04-engineering-standards/code-quality-and-review.md"
  - "../../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../../04-engineering-standards/dependencies-and-software-supply-chain.md"
---

# Criteria: Part 2 — Static Testing (`CORE-TSTA`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `CORE-TSTA.01`–`CORE-TSTA.06`. Not approved agency policy until marked `status: approved`.

---

### CORE-TSTA.01 - Requirements, acceptance criteria, and architecture/design reviewed before implementation starts
- **Tag:** M — Catches ambiguous scope, missing NFRs, and architectural flaws before code is written.
- **Why required:** Requirements and design defects found during static review cost far less to fix than reworking implemented code (`ISTQB CTFL v4.0` Ch. 3).
- **Satisfied when:** Acceptance criteria and design/ADR notes record a pre-build review by a second engineer or tech lead confirming testability and NFR coverage (`04-experience-and-solution-design.md`).
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** ISTQB CTFL v4.0 Ch. 3 Static Testing (`https://www.istqb.org/`, ISTQB, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Formality of design review (lightweight PR/ADR vs. structured walkthrough) per risk tier (Development).
- **N/A when:** Throwaway exploratory spikes with zero production deliverable.
- **See also:** Connects to `CORE-TSTR.05` and `01-engineering-governance/review-gates-and-evidence.md`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/04-experience-and-solution-design.md` (Sec 2); `04-engineering-standards/architecture-and-technical-decisions.md`. Confidence: `REPO`.

### CORE-TSTA.02 - Formatting, strict linting, and static type checking pass in CI before merge
- **Tag:** M — Eliminates syntax, type-mismatch, and style defects automatically before human code review.
- **Why required:** Automated static analysis catches null-dereference bugs, type errors, and dead code without consuming reviewer time (`code-quality-and-review.md` Sec 2).
- **Satisfied when:** PR CI executes formatter check, linter, and static type checker (e.g., `tsc --noEmit`, `mypy`, `go vet` — candidate examples, not decisions) with zero unwaived errors before merge.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** NIST SP 800-218 SSDF `PW.7` (`https://csrc.nist.gov/`, NIST, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Language-specific linter/type-checker ruleset (Development).
- **N/A when:** Purely no-code configurations with zero source code files.
- **See also:** Connects to `CORE-TAUT.02` and `code-quality-and-review.md` (Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/code-quality-and-review.md` (Sec 2). Confidence: `REPO`.

### CORE-TSTA.03 - Dependency CVE scan, secret scan (including Git history), and SAST run with critical findings resolved or waived
- **Tag:** M — Blocks known vulnerable packages, leaked credentials, and static security anti-patterns from shipping.
- **Why required:** Third-party CVEs, committed API keys, and injection patterns are the fastest-exploited defects in modern web/cloud apps (`dependencies-and-software-supply-chain.md` Sec 2; `NIST SSDF PW.7`).
- **Satisfied when:** CI/pre-release scans run dependency CVE audit, secret scanner (including full Git history before handover), and SAST with zero unresolved Critical/High findings (or formal documented exception waiver).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** NIST SP 800-218 SSDF `PW.7` (`https://csrc.nist.gov/`, NIST, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Severity threshold blocking PR merge vs. pre-release gate (Development).
- **N/A when:** Never N/A for repositories containing code or dependencies.
- **See also:** Connects to `04-engineering-standards/security-and-privacy-engineering.md` (Sec 2) and `environments-configuration-and-secrets.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2); `environments-configuration-and-secrets.md`. Confidence: `REPO`.

### CORE-TSTA.04 - Peer code review completed by a second engineer before merge (or documented solo-engagement fallback)
- **Tag:** M — Catches logic flaws, security oversights, and maintainability issues that automated linters miss.
- **Why required:** Across our 20-member team, a second pair of eyes verifies architectural alignment, edge-case coverage, and test quality before code lands on main (`code-quality-and-review.md` Sec 2).
- **Satisfied when:** Every PR into protected default branches has at least one peer approval recorded in Git (or, for rare single-engineer micro-engagements, green CI + completed author self-review checklist per `code-quality-and-review.md`).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** NIST SP 800-218 SSDF `PW.7.1`–`7.2` (`https://csrc.nist.gov/`, NIST, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether solo-engagement fallback is authorized for a micro-engagement (Development with Project Delivery).
- **N/A when:** Never N/A for production repositories.
- **See also:** Connects to `CORE-TROL.01` and `CORE-TAUT.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/code-quality-and-review.md` (Sec 2). Confidence: `REPO`.

### CORE-TSTA.05 - Infrastructure-as-code and container image static security scans pass
- **Tag:** C:CLOUD — Prevents public S3 buckets, overly broad IAM wildcards, and vulnerable base images from deploying.
- **Why required:** IaC and Dockerfile misconfigurations create immediate cloud exposure even when application code is clean (`cloud-and-platform-engineering.md`).
- **Satisfied when:** IaC templates (Terraform/Bicep/Pulumi/Helm) and container images pass static security/misconfiguration scanning in CI with zero unwaived Critical/High findings.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Reference values:** none
- **Decide per project:** Approved IaC/container scanner and policy ruleset (Development).
- **N/A when:** `CLOUD` flag is off (managed PaaS/SaaS with zero custom IaC or container images).
- **See also:** Connects to `CORE-TDOM.06`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/cloud-and-platform-engineering.md` (Sec 2); `dependencies-and-software-supply-chain.md`. Confidence: `REPO`.

### CORE-TSTA.06 - Static accessibility linting and technical documentation review completed prior to release
- **Tag:** O — Catches missing `alt` attributes, unlabeled inputs, and outdated README/runbook steps early.
- **Why worth doing:** Automated JSX/HTML accessibility linters catch common WCAG syntax errors in the editor before staging QA.
- **Do it when:** Web/UI projects and handover-ready repositories.
- **Satisfied when:** Static accessibility lint rules run in CI and a second engineer verifies README/runbook setup steps against a clean checkout.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `CORE-TQLT.03` (runtime accessibility) and `04-engineering-standards/technical-documentation.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ux-ui-and-accessibility.md` (Sec 2); `technical-documentation.md`. Confidence: `REPO`.
