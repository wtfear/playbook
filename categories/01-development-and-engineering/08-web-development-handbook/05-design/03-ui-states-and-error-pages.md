---
title: "UI States and Error Pages"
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

# UI States and Error Pages

## 1. Purpose & Scope
Eliminate broken or confusing screens when data is loading, missing, or failing.

## 2. Roles & Handoffs
Designer specifies states; Frontend Developer implements all states consistently.

## 3. When It Applies
All web apps and websites.

## 4. Core Standards & Rules
- Design interactive components with default, hover, focus, active, disabled, loading, empty, and error states.
- Include custom `404` and `500` error pages matching site branding.

## 5. Practical Steps
1. Checklist every data-driven view for empty, loading, and error states.
2. Include `404` and error-boundary designs in handoff.

## 6. Verification Criteria
- [ ] Loading, empty, error, and `404` states are designed and implemented.

## 7. Evidence & Artifacts
- Design file state sheet and staging screenshots.

## 8. Common Pitfalls & Open Questions
- Showing a blank white screen when an API returns an empty array `[]`.
