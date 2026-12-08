---
title: "Secrets and Access Control"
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

# Secrets and Access Control

## 1. Purpose & Scope
Ensure secrets stay out of repos/bundles and users only access authorized resources.

## 2. Roles & Handoffs
Tech Lead manages least-privilege IAM; Developers enforce server-side RBAC.

## 3. When It Applies
All projects.

## 4. Core Standards & Rules
- Zero secrets in git, client bundles, or error logs.
- Apply least privilege to DB users, cloud IAM roles, and third-party API keys.
- Enforce resource ownership and role checks server-side on every action.

## 5. Practical Steps
1. Run secret scan on git history and built frontend bundles.
2. Test unauthorized/cross-user API calls.

## 6. Verification Criteria
- [ ] Secret scan clean and authorization negative tests pass.

## 7. Evidence & Artifacts
- Secret scan report and RBAC/IDOR test log.

## 8. Common Pitfalls & Open Questions
- Using a single root/admin cloud key for application runtime.
