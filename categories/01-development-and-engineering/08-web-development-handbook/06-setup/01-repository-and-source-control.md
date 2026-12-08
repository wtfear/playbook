---
title: "Repository and Source Control"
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

# Repository and Source Control

## 1. Purpose & Scope
Keep codebases clean, auditable, and protected from accidental pushes or committed build artifacts.

## 2. Roles & Handoffs
Tech Lead initializes repo and branch rules; All Developers follow branching workflow.

## 3. When It Applies
Every project repository.

## 4. Core Standards & Rules
- Protect `main` branch (PR required, CI checks required). [Pending Founder Decision]
- Configure `.gitignore` for `.env*`, `node_modules`, build outputs, and OS files before first commit.
- Verify client vs agency repository ownership early.

## 5. Practical Steps
1. Initialize repo with `README.md`, `.gitignore`, and branch protection.
2. Set up PR template and issue/commit conventions.

## 6. Verification Criteria
- [ ] Branch protection enabled on `main` and `.gitignore` verified.

## 7. Evidence & Artifacts
- Repository settings screenshot / `.gitignore` file.

## 8. Common Pitfalls & Open Questions
- Committing `.env` or `dist/` on day one and leaving secrets in git history.
