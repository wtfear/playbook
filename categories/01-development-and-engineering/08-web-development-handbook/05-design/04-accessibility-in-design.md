---
title: "Accessibility in Design"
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

# Accessibility in Design

## 1. Purpose & Scope
Bake WCAG 2.2 Level AA compliance into visual design before a single line of CSS is written.

## 2. Roles & Handoffs
Designer verifies contrast, text sizing, and non-color indicators; QA/Frontend double-checks.

## 3. When It Applies
All web designs.

## 4. Core Standards & Rules
- Meet WCAG 2.2 AA contrast ratios (4.5:1 normal text, 3:1 large text/UI components).
- Never rely on color alone to convey status or errors.
- Include visible focus rings in design specs.

## 5. Practical Steps
1. Run contrast checks on palette tokens.
2. Annotate heading hierarchy and landmark structure where non-obvious.

## 6. Verification Criteria
- [ ] Color palette and typography pass WCAG AA contrast checks.

## 7. Evidence & Artifacts
- Contrast check report / annotated design tokens.

## 8. Common Pitfalls & Open Questions
- Light grey placeholder text used as the only form field label.
