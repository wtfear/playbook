---
title: "Responsive and Breakpoints"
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

# Responsive and Breakpoints

## 1. Purpose & Scope
Ensure layouts adapt cleanly from small mobile screens to wide desktop monitors without horizontal overflow.

## 2. Roles & Handoffs
Designer defines key breakpoints; Frontend Developer implements fluid responsive behavior.

## 3. When It Applies
All web UIs.

## 4. Core Standards & Rules
- Design at minimum mobile and desktop views for core templates (tablet where layout shifts).
- Avoid fixed pixel widths that break on 320px–375px screens.

## 5. Practical Steps
1. Agree on breakpoint tokens before component design.
2. Inspect responsive behavior for tables, nav menus, and forms.

## 6. Verification Criteria
- [ ] Key templates have mobile and desktop specs with no horizontal scroll.

## 7. Evidence & Artifacts
- Design specs for mobile and desktop viewports.

## 8. Common Pitfalls & Open Questions
- Designing only 1440px desktop mocks and leaving mobile to guesswork.
