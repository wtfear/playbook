---
title: "Criteria: Core Environments, Source Control, Secrets and Dependencies (CORE-ENV)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/source-control-and-change-integration.md"
  - "../../04-engineering-standards/environments-configuration-and-secrets.md"
  - "../../04-engineering-standards/dependencies-and-software-supply-chain.md"
  - "../../04-engineering-standards/code-quality-and-review.md"
---

# Criteria: Core Environments, Source Control, Secrets and Dependencies (`CORE-ENV`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-ENV.01`–`CORE-ENV.16`. Not approved agency policy until marked `status: approved`.

---

### CORE-ENV.01 - Separate development, staging, and production environments
- **Tag:** M — Prevents unverified changes from hitting live users and protects production data (`ENG-Q18`).
- **Satisfied when:** Distinct local/dev, staging, and production runtimes, databases, and storage buckets exist with zero shared production credentials in non-prod.
- **Evidence:** Environment inventory showing isolated staging vs. production targets.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/06-project-engineering-setup.md` (Sec 2) & `open-questions.md` (`ENG-Q18`). Confidence: `HIGH`.

### CORE-ENV.02 - Production differs from staging only by configuration
- **Tag:** M — Eliminates "worked in staging, broke in prod" surprises caused by divergent code or build artifacts.
- **Satisfied when:** Staging and production deploy from the same Git codebase/build pipeline differing only by environment variables and sizing.
- **Evidence:** CI/CD deploy workflow showing identical build steps for staging and prod.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.03 - All code in version control, with a README that explains setup
- **Tag:** M — Ensures any engineer on the 20-member team can inspect history and boot the project locally.
- **Satisfied when:** Complete application/infra source lives in Git with a `README.md` documenting runtime prerequisites, env setup, dev server, and test commands.
- **Evidence:** Git repository link + `README.md`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.04 - Secrets held in environment variables or a secret manager; .env files and keys never committed
- **Tag:** M — Prevents credential leaks via source repositories or build logs.
- **Satisfied when:** `.gitignore` ignores `.env*` (except `.env.example`), `.env.example` lists required keys with dummy values, and secret scan passes with zero committed secrets.
- **Evidence:** `.gitignore` + `.env.example` + secret-scan pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.05 - Repository history scanned for secrets before handover
- **Tag:** M — Catches accidentally committed credentials that were deleted in later commits.
- **Satisfied when:** Full Git history scan (e.g., Gitleaks/TruffleHog — candidate examples) completes with zero unrotated live secrets prior to handover.
- **Evidence:** Secret-history scan output attached to handover gate.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2) & `open-questions.md` (`ENG-Q10`). Confidence: `HIGH`.

### CORE-ENV.06 - Individual access for each person, no shared logins, and access removed when people leave
- **Tag:** M — Maintains individual auditability and prevents lingering contractor/ex-staff access (`ENG-Q22`).
- **Satisfied when:** Every contributor uses an individual org-managed account with 2FA, zero shared logins exist, and offboarding checklist revokes repo/cloud access immediately.
- **Evidence:** Repo/cloud member audit confirming individual 2FA accounts.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/roles-and-ownership.md` (Sec 2) & `open-questions.md` (`ENG-Q22`). Confidence: `HIGH`.

### CORE-ENV.07 - Dependency versions locked (lockfile committed)
- **Tag:** M — Ensures deterministic installs across developer laptops, CI, and production builds.
- **Satisfied when:** Package manager lockfile (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `poetry.lock`, etc.) is committed and CI installs using frozen-lockfile mode.
- **Evidence:** Committed lockfile + CI install step using frozen lockfile.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.08 - Dependencies reviewed for licence and maintenance status; unneeded ones removed
- **Tag:** M — Prevents shipping GPL/incompatible-license packages or abandoned libraries into client IP.
- **Satisfied when:** Direct dependencies are audited for license compatibility and active maintenance, with unused/dead packages pruned before release.
- **Evidence:** License/dependency audit output + pruned manifest PR.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.09 - Reproducible build: a clean checkout builds and runs from the README steps
- **Tag:** M — Proves the project has zero undocumented local setup dependencies.
- **Satisfied when:** Cloning into a fresh directory and following `README.md` steps installs, builds, and starts the app cleanly.
- **Evidence:** Clean-checkout build verification by a second engineer or CI runner.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.10 - Every change reviewed before reaching production (a second person, or a self-review checklist when working alone)
- **Tag:** M — Catches bugs, security flaws, and scope drift before merge (`code-quality-and-review.md`).
- **Satisfied when:** Pull requests targeting `main`/release require peer approval from a second engineer on the 20-member team (or a documented self-review checklist on rare solo micro-engagements per `ENG-Q03`).
- **Evidence:** Git PR approval history or documented self-review note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/code-quality-and-review.md` (Sec 2) & `open-questions.md` (`ENG-Q03`). Confidence: `HIGH`.

### CORE-ENV.11 - Repository ownership decided, with the client's access or transfer plan recorded
- **Tag:** M — Prevents IP custody disputes at project handover.
- **Satisfied when:** Project docs record whether the repo lives in the client's Git organization or agency org with a scheduled transfer plan at handover.
- **Evidence:** Repo ownership/transfer note in kickoff or handover doc.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.12 - Automated checks on every change (lint, tests, build)
- **Tag:** O — Catches syntax, type, lint, and test regressions before code review.
- **Satisfied when:** CI runs lint, typecheck, unit/integration tests, and production build on every pull request.
- **Evidence:** CI workflow file + green PR check run.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.13 - Branch protection
- **Tag:** O — Blocks direct unreviewed force-pushes to `main`/production branches.
- **Satisfied when:** Repository settings require PRs and passing CI status checks before merging to `main`, and disable force pushes.
- **Evidence:** Branch-protection rules screenshot or repo settings export.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/source-control-and-change-integration.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.14 - Automated dependency update tool
- **Tag:** O — Surfaces security patches and minor dependency updates continuously.
- **Satisfied when:** Dependabot, Renovate, or equivalent is enabled to open PRs for security advisories and dependency updates.
- **Evidence:** `.github/dependabot.yml` or Renovate config in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `HIGH`.

### CORE-ENV.15 - Pre-commit hooks for secrets and formatting
- **Tag:** O — Stops formatting drift and accidental secret commits before code leaves developer machines.
- **Satisfied when:** Repo provides pre-commit config running formatter/linter and secret checks (e.g., Gitleaks — candidate example, `ENG-Q10`).
- **Evidence:** `.pre-commit-config.yaml` / Husky config in repo.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q10`). Confidence: `HIGH`.

### CORE-ENV.16 - Preview deployments for each change
- **Tag:** O — Lets PMs, QA, and clients review PR changes on live URLs before merge.
- **Satisfied when:** Pull requests automatically deploy an isolated ephemeral preview URL with non-prod data.
- **Evidence:** PR preview-deployment bot comment/link.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `HIGH`.
