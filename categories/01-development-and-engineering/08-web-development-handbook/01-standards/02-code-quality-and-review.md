---
title: "Code Quality and Review"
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

# Code Quality and Review

## 1. Purpose & Scope
Ensure readable, consistent code and catch defects early through automated checks and lightweight peer review.

## 2. Roles & Handoffs
Author prepares small, focused PRs; Peer Reviewer checks correctness, readability, and security; QA verifies behavior.

## 3. When It Applies
All repositories with application or infrastructure code.

## 4. Core Standards & Rules
- Automated formatting and linting run locally and in CI before human review.
- No direct pushes to the protected main branch without review. [Pending Founder Decision]
- Keep PRs small enough to review thoroughly in one sitting.

## 5. Practical Steps
1. Configure linter, formatter, and type-checker in project setup.
2. Open PR with clear summary, test notes, and screenshots for UI changes.
3. Address review feedback and confirm green CI before merging.

## 6. Verification Criteria
- [ ] CI lint, format, and type checks pass with zero errors.
- [ ] At least one peer reviewer has approved the PR before merge.

## 7. Evidence & Artifacts
- CI workflow run logs.
- Approved PR link with review comments resolved.

## 8. Common Pitfalls & Open Questions
- Rubber-stamping giant 2,000-line PRs at the end of a sprint.
- Open question: Should Tier 1 brochure sites require 1 or 2 reviewers for launch PRs?
