---
title: "E2E and Browser/Device Matrix"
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

# E2E and Browser/Device Matrix

## 1. Purpose & Scope
Confirm real users can complete core journeys on real browsers and mobile devices.

## 2. Roles & Handoffs
QA / Frontend Developer runs E2E and cross-device checks.

## 3. When It Applies
All web projects.

## 4. Core Standards & Rules
- Define supported browser/device matrix in the Test Plan (desktop + mobile iOS/Android viewports).
- Test critical end-to-end flows (navigation, forms, auth, checkout) on staging.

## 5. Practical Steps
1. Run automated E2E suite (where present) plus manual mobile/desktop browser pass.
2. Verify responsive layout, touch targets, and console cleanliness.

## 6. Verification Criteria
- [ ] All critical journeys pass across supported desktop and mobile browsers.

## 7. Evidence & Artifacts
- E2E test report and browser/device check matrix.

## 8. Common Pitfalls & Open Questions
- Testing only in Chrome desktop with DevTools device emulation and missing iOS Safari bugs.
