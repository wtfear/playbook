---
title: "AI-Assisted Coding Rules"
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

# AI-Assisted Coding Rules

## 1. Purpose & Scope
Capture productivity gains from AI coding assistants without introducing leaked secrets, license risks, or unreviewed bloat.

## 2. Roles & Handoffs
All Developers follow usage rules; Peer Reviewers scrutinize AI-generated PRs with normal rigor.

## 3. When It Applies
All projects where developers use AI coding assistants.

## 4. Core Standards & Rules
- Never paste client secrets, PII, or private credentials into unapproved external AI prompts.
- Developers remain 100% accountable for every line of AI-assisted code they submit.
- Verify all generated dependencies, APIs, and security checks actually exist and pass tests.

## 5. Practical Steps
1. Use AI tools only within approved workspace/privacy settings.
2. Read, simplify, and test generated code before opening a PR.

## 6. Verification Criteria
- [ ] PRs containing AI-assisted code pass all lint, type, security, and peer-review standards.

## 7. Evidence & Artifacts
- Clean PR diff and passing CI.

## 8. Common Pitfalls & Open Questions
- Committing hallucinated package names or subtle auth bypasses without reading the diff.

## Verification Checkbook (`WEB-AIG` — 6 items)

- [ ] **C:AIGEN** `WEB-AIG.01` Generated code reviewed by a person who understands it. *Verify:* review record.
- [ ] **C:AIGEN** `WEB-AIG.02` Secret, dependency, and static-analysis scans run before launch. *Verify:* reports.
- [ ] **C:AIGEN** `WEB-AIG.03` Database rules, storage permissions, and route protection tested from outside. *Verify:* anonymous requests fail.
- [ ] **C:AIGEN** `WEB-AIG.04` Code and content export confirmed; lock-in noted. *Verify:* export test.
- [ ] **C:AIGEN** `WEB-AIG.05` Placeholder and sample content removed. *Verify:* crawl.
- [ ] **C:AIGEN** `WEB-AIG.06` Packages suggested by the tool exist and are the intended ones. *Verify:* dependency review. *(Playbook `CORE-AID.02` anti-slopsquatting: verify every AI-suggested package exists in the official registry with legitimate maintainers before installing.)*
