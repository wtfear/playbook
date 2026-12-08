---
title: "10 — Testing"
document_type: index
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../00-start-here/README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# 10 — Testing

Right-sized test strategy, static analysis, unit/integration, E2E/device matrix, accessibility, performance, regression, security pointer, test data, CI flakiness, exploratory smoke, and exit criteria.

## Topics in This Section

| Topic | Focus |
| --- | --- |
| [Test Strategy and Minimum Test Set](./01-test-strategy-and-minimum-test-set.md) | Risk-based testing tailored to project tier. |
| [Static Testing and Reviews](./02-static-testing-and-reviews.md) | Typechecking, linting, link checking, and peer code review. |
| [Unit and Integration Testing](./03-unit-and-integration-testing.md) | Verifying business rules, DB queries, and API contracts. |
| [E2E and Browser/Device Matrix](./04-e2e-and-browser-device-matrix.md) | Cross-browser, mobile viewport, and critical-path verification. |
| [Accessibility Testing](./05-accessibility-testing.md) | Automated scans + keyboard and screen-reader verification. |
| [Performance and Load Testing](./06-performance-and-load-testing.md) | Core Web Vitals audits and backend concurrency checks. |
| [Regression and Change Testing](./07-regression-and-change-testing.md) | Verifying fixes and late changes do not break existing flows. |
| [Security Testing](./08-security-testing.md) | Canonical security testing guidance lives in Phase 09. |
| [Test Data and Environments](./09-test-data-and-environments.md) | Safe, realistic seed data without production PII. |
| [CI Automation and Flakiness](./10-ci-automation-and-flakiness.md) | Keeping automated suites fast, deterministic, and trustworthy. |
| [Exploratory and Production Smoke](./11-exploratory-and-production-smoke.md) | Human QA exploration and post-deploy sanity checks. |
| [Defects and Exit Criteria](./12-defects-and-exit-criteria.md) | Severity triage and objective QA sign-off. |
