---
title: "Dependencies and Lockfiles"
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

# Dependencies and Lockfiles

## 1. Purpose & Scope
Guarantee reproducible builds and catch known vulnerable packages early.

## 2. Roles & Handoffs
Developers commit lockfiles; CI runs audit checks.

## 3. When It Applies
All repositories with package managers.

## 4. Core Standards & Rules
- Always commit the lockfile (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, etc.).
- Evaluate license, maintenance health, and bundle size before adding new dependencies.

## 5. Practical Steps
1. Use deterministic install commands in CI (e.g., `npm ci`, `pnpm install --frozen-lockfile`).
2. Enable automated dependency vulnerability alerts.

## 6. Verification Criteria
- [ ] Lockfile committed and CI uses frozen/deterministic install.

## 7. Evidence & Artifacts
- CI config and committed lockfile.

## 8. Common Pitfalls & Open Questions
- Deleting lockfiles to "fix" a build error and introducing silent breaking upgrades.
