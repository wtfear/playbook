---
title: "Non-Functional Requirements"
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

# Non-Functional Requirements

## 1. Purpose & Scope
Capture operational constraints that shape architecture, hosting, and testing.

## 2. Roles & Handoffs
Tech Lead & Delivery Lead elicit constraints with client; Operations/QA verify targets.

## 3. When It Applies
All projects; critical for Tier 2 and Tier 3 systems.

## 4. Core Standards & Rules
- Do not invent SLAs or uptime guarantees; record client-agreed targets or mark `[Pending Founder Decision]`.
- Document expected traffic, peak events, browser/device support, and compliance needs.

## 5. Practical Steps
1. Review traffic expectations, regional residency, accessibility level, and security constraints.
2. Record agreed targets in the project decisions table.

## 6. Verification Criteria
- [ ] Non-functional targets (or explicit "agency default" notes) are documented.

## 7. Evidence & Artifacts
- NFR section in Requirements Template.

## 8. Common Pitfalls & Open Questions
- Discovering a strict data-residency or SOC 2 requirement after provisioning US hosting.
