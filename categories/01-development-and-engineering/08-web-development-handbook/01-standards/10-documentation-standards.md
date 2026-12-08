---
title: "Documentation Standards"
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

# Documentation Standards

## 1. Purpose & Scope
Ensure any developer or client team can understand, run, and deploy the project without tribal knowledge.

## 2. Roles & Handoffs
Developers maintain `README.md` and Decision Records; Delivery Lead ensures client handover docs are complete.

## 3. When It Applies
Every repository and client engagement.

## 4. Core Standards & Rules
- Every repo has an accurate `README.md` with setup, env vars, test commands, and deploy steps.
- Store docs close to code in Markdown; avoid stale external wikis where possible.
- Record non-obvious architectural choices in concise Decision Records.

## 5. Practical Steps
1. Initialize `README.md` and `.env.example` during Phase 06 setup.
2. Update docs in the same PR whenever setup, env vars, or architecture changes.
3. Review documentation completeness during Phase 14 handover.

## 6. Verification Criteria
- [ ] A new developer can run the project locally using only `README.md` and `.env.example`.
- [ ] All required environment variables are documented without secret values.

## 7. Evidence & Artifacts
- Updated `README.md` and `.env.example` in repo.
- Onboarding smoke test confirmation.

## 8. Common Pitfalls & Open Questions
- Writing docs only on the last day before handover.
- Committing real secrets into `.env.example`.
