---
title: "Feasibility and Spikes"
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

# Feasibility and Spikes

## 1. Purpose & Scope
De-risk unfamiliar APIs, legacy codebases, or complex requirements before full-scale estimation.

## 2. Roles & Handoffs
Tech Lead defines spike question; Assigned Developer runs time-boxed investigation.

## 3. When It Applies
Projects with unverified third-party integrations, migrations, or novel technical requirements.

## 4. Core Standards & Rules
- Every spike has a clear question to answer and a strict time-box.
- Spike code is throwaway proof; production code follows normal review standards.

## 5. Practical Steps
1. Write down the specific unknown and success criteria for the spike.
2. Run the time-boxed spike and document findings + recommendation.

## 6. Verification Criteria
- [ ] Spike findings documented with a go/no-go or architectural recommendation.

## 7. Evidence & Artifacts
- Spike summary note or Decision Record.

## 8. Common Pitfalls & Open Questions
- Turning a quick spike directly into messy production code.
