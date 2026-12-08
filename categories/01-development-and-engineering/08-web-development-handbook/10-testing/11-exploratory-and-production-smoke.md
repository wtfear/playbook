---
title: "Exploratory and Production Smoke"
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

# Exploratory and Production Smoke

## 1. Purpose & Scope
Catch weird UX/edge-case issues automation misses and verify live production right after deploy.

## 2. Roles & Handoffs
QA / Delivery Lead runs exploratory pass; Tech Lead + QA run post-deploy smoke.

## 3. When It Applies
Every release.

## 4. Core Standards & Rules
- Run time-boxed exploratory testing on staging before client UAT.
- Run a live production smoke test immediately after every production deployment.

## 5. Practical Steps
1. Explore edge cases (back button, rapid clicks, slow network, weird inputs).
2. After prod deploy, verify homepage, login, form/checkout, and error logs.

## 6. Verification Criteria
- [ ] Exploratory session completed and production smoke checklist passed post-launch.

## 7. Evidence & Artifacts
- Completed production smoke log.

## 8. Common Pitfalls & Open Questions
- Deploying to production at 5pm Friday and closing the laptop without checking live pages.
