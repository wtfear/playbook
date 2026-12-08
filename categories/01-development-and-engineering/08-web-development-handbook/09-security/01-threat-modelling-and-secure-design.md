---
title: "Threat Modelling and Secure Design"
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

# Threat Modelling and Secure Design

## 1. Purpose & Scope
Identify high-impact abuse paths early without heavy enterprise security bureaucracy.

## 2. Roles & Handoffs
Tech Lead facilitates short threat review; Backend/Security Reviewer challenges trust boundaries.

## 3. When It Applies
All Tier 2/3 apps and any project handling payments, PII, or auth.

## 4. Core Standards & Rules
- Map trust boundaries (browser, public API, webhooks, admin, third parties) before implementation.
- Focus mitigations on realistic abuse cases (IDOR, payment bypass, privilege escalation, SSRF).

## 5. Practical Steps
1. Walk through data-flow diagram asking: who can spoof, tamper, leak, or exhaust resources?
2. Convert top findings into backlog tasks and test cases.

## 6. Verification Criteria
- [ ] Trust boundaries and top threat mitigations documented for Tier 2/3 projects.

## 7. Evidence & Artifacts
- Threat notes in architecture doc / Decision Record.

## 8. Common Pitfalls & Open Questions
- Treating security purely as a final-day checklist instead of a design input.
