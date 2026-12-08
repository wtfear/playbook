---
title: "Injection and XSS Prevention"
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

# Injection and XSS Prevention

## 1. Purpose & Scope
Eliminate SQL/NoSQL/command injection and stored/reflected XSS.

## 2. Roles & Handoffs
Developers use parameterized APIs and safe rendering; Peer Reviewer flags raw queries/HTML.

## 3. When It Applies
All web applications and websites.

## 4. Core Standards & Rules
- Always use parameterized queries/ORM bindings; never concatenate user input into SQL or shell commands.
- Use framework auto-escaping; sanitize any user/CMS HTML with a vetted sanitizer (e.g., DOMPurify).

## 5. Practical Steps
1. Audit codebase for raw SQL, `exec`/`spawn`, `eval`, and `dangerouslySetInnerHTML`/`v-html`.
2. Test forms and search inputs with XSS/quote payloads.

## 6. Verification Criteria
- [ ] Zero unparameterized SQL/command queries or unsanitized HTML sinks.

## 7. Evidence & Artifacts
- Code search / SAST scan and manual input-escaping test.

## 8. Common Pitfalls & Open Questions
- Allowing `javascript:` URLs in user-provided link fields (`<a href={userUrl}>`).
