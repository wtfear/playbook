---
title: "Accessibility Testing"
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

# Accessibility Testing

## 1. Purpose & Scope
Verify WCAG 2.2 Level AA compliance before client acceptance.

## 2. Roles & Handoffs
QA / Frontend Developer executes automated and manual accessibility checks.

## 3. When It Applies
All public sites and web apps.

## 4. Core Standards & Rules
- Combine automated checks (Lighthouse/axe) with manual keyboard-only navigation.
- Test modals, dropdowns, forms, and error announcements with keyboard focus.

## 5. Practical Steps
1. Run automated accessibility scan on key templates.
2. Tab through primary flows without a mouse and verify visible focus + screen-reader labels.

## 6. Verification Criteria
- [ ] Zero critical/serious automated violations and full keyboard operability on core flows.

## 7. Evidence & Artifacts
- Axe/Lighthouse export and keyboard test notes.

## 8. Common Pitfalls & Open Questions
- Relying solely on automated tools, which catch less than half of accessibility barriers.
