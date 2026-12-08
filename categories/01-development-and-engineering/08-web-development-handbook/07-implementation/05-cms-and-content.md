---
title: "CMS and Content"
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

# CMS and Content

## 1. Purpose & Scope
Give client editors a clean, safe publishing experience without breaking site layout or security.

## 2. Roles & Handoffs
Developer models schemas and preview mode; Delivery/Client tests editorial workflow.

## 3. When It Applies
CMS-powered websites and editorial platforms.

## 4. Core Standards & Rules
- Separate draft/preview content from published production content.
- Sanitize or safely render rich-text/HTML fields to prevent stored XSS.
- Constrain image aspect ratios/sizes and provide alt-text fields.

## 5. Practical Steps
1. Design modular content types with clear field validations.
2. Test draft preview, publish, and unpublish workflows with non-technical editors.

## 6. Verification Criteria
- [ ] Editors can preview drafts without exposing unpublished content to public users.
- [ ] Required alt-text and SEO fields are enforced in CMS schema.

## 7. Evidence & Artifacts
- CMS schema export/docs and editorial UAT sign-off.

## 8. Common Pitfalls & Open Questions
- Using `dangerouslySetInnerHTML` on unsanitized CMS rich text.
