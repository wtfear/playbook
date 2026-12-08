---
title: "Tags, Statuses and Evidence Legend"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./project-profile-and-flags.md"
  - "../19-go-live-gate/README.md"
---

# Tags, Statuses and Evidence Legend

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

## 1. Priority Tags
- **`M` (Mandatory):** Must be `Done`, or marked `N/A` with a one-line reason. Items marked `[Pending Founder Decision]` await formal adoption in `18-research-and-decisions/open-questions.md`.
- **`C:FLAG` (Conditional):** Mandatory when that flag is ticked for the project; otherwise skip without paperwork.
- **`O` (Optional / Recommended):** Apply when the project warrants it; skipping requires no justification.

## 2. Document Statuses
`proposed` → `draft` → `in-review` → `approved` (or `superseded`). Every document in this handbook starts as `proposed` with `owner: null` and `last_reviewed: null`.

## 3. 4-Field Criteria & Evidence Rules
Every verification item is backed by 4 objective fields:
1. **`Satisfied when:`** Observable pass condition (no vague terms like "sensible" or "appropriate").
2. **`Evidence:`** Concrete artifact attached to the project record (PR link, CI log, config check, signed email).
3. **`Basis:`** Internal playbook standard or external reference (`REPO` / `EXTERNAL`).
4. **`Confidence:`** `HIGH`, `MEDIUM`, or `TIME-SENSITIVE` (e.g., external Core Web Vitals thresholds).
