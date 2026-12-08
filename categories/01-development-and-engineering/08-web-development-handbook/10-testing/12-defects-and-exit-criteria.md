---
title: "Defects and Exit Criteria"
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

# Defects and Exit Criteria

## 1. Purpose & Scope
Create a shared, objective definition of "ready for UAT / ready for launch".

## 2. Roles & Handoffs
QA triages defects; Tech Lead & Delivery Lead agree severity and release readiness.

## 3. When It Applies
All projects.

## 4. Core Standards & Rules
- Classify defects clearly (Critical/Blocker, High, Medium, Low).
- Zero open Critical/Blocker defects allowed at launch; any deferred High/Medium issues require written client/lead agreement.

## 5. Practical Steps
1. Log reproducible steps, expected vs actual behavior, and screenshots/logs for every bug.
2. Verify all exit criteria before declaring QA complete.

## 6. Verification Criteria
- [ ] Zero open Blocker/Critical bugs and all deferred defects documented.

## 7. Evidence & Artifacts
- Issue tracker filter / QA sign-off note.

## 8. Common Pitfalls & Open Questions
- Launching with known broken checkout flows hoping nobody notices.
