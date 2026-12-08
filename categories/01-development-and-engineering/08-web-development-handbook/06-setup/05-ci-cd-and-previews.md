---
title: "CI/CD and Previews"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# CI/CD and Previews

## 1. Purpose & Scope
Catch broken builds, failing tests, and visual regressions automatically on every PR.

## 2. Roles & Handoffs
Tech Lead sets up CI/CD pipeline; Team maintains green builds.

## 3. When It Applies
All projects.

## 4. Core Standards & Rules
- CI runs lint, typecheck, build, and automated tests on every PR.
- Use preview deployments for UI review when supported by hosting.

## 5. Practical Steps
1. Create CI workflow in `.github/workflows/` (or platform equivalent).
2. Verify preview URLs require auth or `noindex` so search engines do not index them.

## 6. Verification Criteria
- [ ] CI pipeline runs automatically on PRs and blocks merge on failure.

## 7. Evidence & Artifacts
- Passing CI workflow run on a PR.

## 8. Common Pitfalls & Open Questions
- Disabling failing tests in CI just to ship faster.

## Verification Checkbook (`WEB-CIC` — 16 items)

- [ ] **M** `WEB-CIC.01` Clean checkout builds and runs from the README. *Verify:* someone else follows it.
- [ ] **M** `WEB-CIC.02` Pipeline runs build, tests, and scans on every change, and failure blocks release. *Verify:* pipeline configuration and a failing run.
- [ ] **M** `WEB-CIC.03` The same built artifact moves from staging to production. *Verify:* build identifiers.
- [ ] **M** `WEB-CIC.04` Releases versioned and tagged with change notes. *Verify:* tag and notes.
- [ ] **M** `WEB-CIC.05` Release checklist run on staging first. *Verify:* completed checklist.
- [ ] **M** `WEB-CIC.06` Backup taken immediately before release. *Verify:* backup record.
- [ ] **M** `WEB-CIC.07` Migrations rehearsed on a copy of production data. *Verify:* rehearsal record.
- [ ] **M** `WEB-CIC.08` Rollback plan written and rehearsed within the release window. *Verify:* rehearsal record.
- [ ] **M** `WEB-CIC.09` Production configuration verified; test keys replaced by live keys. *Verify:* configuration review.
- [ ] **M** `WEB-CIC.10` Debug off; indexing allowed; robots.txt correct. *Verify:* production check.
- [ ] **M** `WEB-CIC.11` Smoke tests pass on production straight after deploy. *Verify:* results.
- [ ] **M** `WEB-CIC.12` Monitoring and alerts live before the launch is announced. *Verify:* alert test.
- [ ] **M** `WEB-CIC.13` Release approved by a named person on the agency side and the client. *Verify:* approval record.
- [ ] **C:SEO** `WEB-CIC.14` Sitemap submitted and canonical host verified. *Verify:* search console.
- [ ] **C:MIGRATION** `WEB-CIC.15` Redirect map live; cutover checked from several locations. *Verify:* test results.
- [ ] **O** `WEB-CIC.16` Feature flags for risky changes; canary or blue-green release; automatic rollback on error rise. *Verify:* configuration.
