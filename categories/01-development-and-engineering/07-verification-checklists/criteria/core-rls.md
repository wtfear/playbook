---
title: "Criteria: Core Release and Deployment (CORE-RLS)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../03-delivery-lifecycle/09-release-readiness-and-deployment.md"
  - "../../04-engineering-standards/ci-cd-and-release-engineering.md"
---

# Criteria: Core Release and Deployment (`CORE-RLS`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-RLS.01`–`CORE-RLS.15`. Not approved agency policy until marked `status: approved`.

---

### CORE-RLS.01 - Release checklist run on staging first
- **Tag:** M — Catches missing migrations, env vars, or build issues on staging before touching production.
- **Satisfied when:** Full deployment steps, migrations, and smoke checks execute cleanly on staging from the release candidate commit prior to production deploy.
- **Evidence:** Green staging release run + pre-release check log.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `HIGH`.

### CORE-RLS.02 - Backup taken immediately before the release
- **Tag:** M — Guarantees point-in-time recovery if a deployment or schema migration corrupts production data.
- **Satisfied when:** Fresh snapshot/backup of production database and critical storage completes and is verified present immediately before applying the release (or N/A for stateless static sites).
- **Evidence:** Pre-release backup/snapshot ID and timestamp.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/backup-recovery-and-incident-engineering.md` (Sec 2) & `09-release-readiness-and-deployment.md`. Confidence: `HIGH`.

### CORE-RLS.03 - Migrations rehearsed on a copy of production data
- **Tag:** M — Catches table locks, constraint failures, or slow backfills on real data volumes before live cutover.
- **Satisfied when:** Schema/data migrations run cleanly on a non-production snapshot/staging DB before production execution (or N/A when release has zero DB migrations).
- **Evidence:** Staging/snapshot migration dry-run log.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2, "Migration"). Confidence: `HIGH`.

### CORE-RLS.04 - Rollback plan written and feasible within the release window
- **Tag:** M — Prevents scrambling during a failed deploy when forward fixes take too long.
- **Satisfied when:** Release ticket documents exact revert steps (previous image digest/tag, feature-flag toggle, and backward-compatible migration note) verified executable within the release window.
- **Evidence:** Written rollback steps + previous artifact tag/digest in release ticket.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 3–5). Confidence: `HIGH`.

### CORE-RLS.05 - Production configuration and secrets verified; test keys replaced by live keys (payments, email, analytics)
- **Tag:** M — Prevents launching production with Stripe/Razorpay test keys, sandbox webhooks, or staging analytics IDs.
- **Satisfied when:** Production env audit confirms every third-party key, webhook secret, callback URL, and analytics ID is switched from sandbox/test to live production values.
- **Evidence:** Pre-launch production env verification checklist (secret names/modes only, never raw values).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `HIGH`.

### CORE-RLS.06 - Debug and test modes off; indexing allowed on production and robots.txt correct
- **Tag:** M — Prevents launching with `DEBUG=true`, test banners, or accidental `noindex` / `Disallow: /` blocking search engines.
- **Satisfied when:** Production returns `robots.txt` allowing intended crawling (zero `noindex` / `Disallow: /` unless private app) and debug/test modes are confirmed disabled.
- **Evidence:** Production `robots.txt` + response header check + env flag confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2) & `CORE-SEC.10`. Confidence: `HIGH`.

### CORE-RLS.07 - Smoke tests on production straight after deploy (home page, forms, login, checkout where they apply)
- **Tag:** M — Verifies live DNS, TLS, routing, auth, and primary flows immediately after deploy.
- **Satisfied when:** Named engineer runs post-deploy smoke checks across primary routes/flows in production and logs pass results before announcing launch.
- **Evidence:** Timestamped post-deploy smoke-check log in release ticket.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-11-testing-in-production-and-operation.md` (`CORE-TPRD.01`). Confidence: `HIGH`.

### CORE-RLS.08 - Monitoring and alerts active before the launch is announced
- **Tag:** M — Ensures the team detects traffic-spike errors or downtime immediately when launch traffic arrives.
- **Satisfied when:** Uptime probes, error tracking, and alert notifications are verified firing to the active responder channel prior to public launch announcement.
- **Evidence:** Alert-channel test ping + active uptime monitor screenshot.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `HIGH`.

### CORE-RLS.09 - Release version tagged and change notes written
- **Tag:** M — Creates an exact code/artifact reference for rollback, support, and warranty tracking.
- **Satisfied when:** Production commit is tagged in Git (e.g., SemVer `vX.Y.Z`) with brief release/change notes summarizing shipped items.
- **Evidence:** Git release tag link + changelog/release notes.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/source-control-and-change-integration.md` (Sec 2, "SemVer Tags"). Confidence: `HIGH`.

### CORE-RLS.10 - A named person watching the site closely for the first days after launch
- **Tag:** M — Assigns clear post-launch ownership across the 20-member team during initial live traffic.
- **Satisfied when:** Release record names the primary engineer (and backup) monitoring error rates, logs, and alerts during the agreed post-launch watch window.
- **Evidence:** Named post-launch watch owner in release ticket/Delivery channel.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `HIGH`.

### CORE-RLS.11 - Redirect map live and verified; DNS cutover checked from several locations
- **Tag:** C:MIGRATION — Preserves search rankings and bookmarks after a domain/site migration.
- **Satisfied when:** Automated check confirms all mapped legacy URLs return `301`/`308` to their new targets and multi-region DNS checks resolve to the new production host.
- **Evidence:** Automated redirect-map verification output + DNS propagation check.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/modernization-and-migrations.md` (Sec 2) & `WEB-SEO.19`. Confidence: `HIGH`.

### CORE-RLS.12 - Release in a low-traffic window, with the client informed
- **Tag:** O — Minimizes user disruption during cutovers or schema-locking deploys.
- **Satisfied when:** Scheduled deploy window matches client-approved low-traffic hours with advance notice sent via Project Delivery.
- **Evidence:** Scheduled release notice in client/Delivery channel.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-RLS.13 - Canary or blue-green release, or feature flags
- **Tag:** O — Limits blast radius on high-traffic releases by shifting traffic or enabling features incrementally.
- **Satisfied when:** Release uses blue-green/canary traffic shifting or gated feature flags verified before full exposure.
- **Evidence:** Deployment/feature-flag rollout log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-RLS.14 - Automated deployment pipeline with one-step rollback
- **Tag:** O — Eliminates manual SSH/click-ops deploy mistakes and speeds emergency recovery.
- **Satisfied when:** CI/CD deploys immutable build artifacts automatically on tag/merge and supports single-command/single-click rollback to the prior artifact.
- **Evidence:** CI/CD workflow file + rollback job/step link.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2, "Immutable Builds"). Confidence: `HIGH`.

### CORE-RLS.15 - Cache purge and warm-up plan
- **Tag:** O — Prevents stale CDN assets or cold-cache latency spikes immediately after deploy.
- **Satisfied when:** Post-deploy step purges stale CDN/edge caches and warms critical landing/API routes.
- **Evidence:** Cache-purge script/step in deploy pipeline.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `MEDIUM`.
