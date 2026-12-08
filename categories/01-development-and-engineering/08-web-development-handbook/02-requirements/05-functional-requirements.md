---
title: "Functional Requirements"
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

# Functional Requirements

## 1. Purpose & Scope
Define what the system must do in clear, testable terms before design and build.

## 2. Roles & Handoffs
Delivery Lead / BA writes requirements; Tech Lead reviews feasibility; QA uses them for test planning.

## 3. When It Applies
All projects with custom logic, forms, CMS models, or workflows.

## 4. Core Standards & Rules
- Write requirements with clear acceptance criteria, not vague wishes.
- Specify validation rules, error messages, and notification triggers.

## 5. Practical Steps
1. Group functional requirements by feature/module.
2. Attach acceptance criteria and edge cases to each feature.

## 6. Verification Criteria
- [ ] All in-scope features have written acceptance criteria.

## 7. Evidence & Artifacts
- Requirements spec / issue tracker backlog.

## 8. Common Pitfalls & Open Questions
- Writing "user can manage profile" without specifying editable fields or email-change verification.

## Verification Checkbook (`WEB-REQ` — 19 items)

- [ ] **M** `WEB-REQ.01` Business goal and success measures written in plain language. *Verify:* document link.
- [ ] **M** `WEB-REQ.02` Users and roles listed with main journeys. *Verify:* document link.
- [ ] **M** `WEB-REQ.03` In-scope and out-of-scope lists agreed with the client. *Verify:* client acknowledgement.
- [ ] **M** `WEB-REQ.04` Functional requirements written as individual testable items. *Verify:* list reviewed by client.
- [ ] **M** `WEB-REQ.05` Non-functional requirements stated: speed, security, accessibility, support list, availability, SEO, languages. *Verify:* document link.
- [ ] **M** `WEB-REQ.06` Acceptance criteria written for each main feature. *Verify:* each feature has criteria.
- [ ] **M** `WEB-REQ.07` Data to be collected or stored listed with sensitivity. *Verify:* data inventory.
- [ ] **M** `WEB-REQ.08` Third-party services and integrations listed. *Verify:* register.
- [ ] **M** `WEB-REQ.09` Content inventory with supplier and due dates. *Verify:* inventory.
- [ ] **M** `WEB-REQ.10` Assumptions and constraints written and confirmed; unconfirmed ones logged as risks. *Verify:* log.
- [ ] **M** `WEB-REQ.11` Priorities set (must, should, could). *Verify:* list.
- [ ] **M** `WEB-REQ.12` Requirements checked with the client early using wireframes or a prototype. *Verify:* review record.
- [ ] **M** `WEB-REQ.13` Change-handling route agreed (Project Delivery owns the process). *Verify:* agreed note.
- [ ] **M** `WEB-REQ.14` "Done" defined for the project. *Verify:* agreed note.
- [ ] **M** `WEB-REQ.15` Expected load and growth described (visitors, peaks, data volume), with the basis noted. *Verify:* load profile.
- [ ] **M** `WEB-REQ.16` Availability and recovery expectations agreed in plain terms (Sales and Project Delivery own any promise). *Verify:* agreed note.
- [ ] **C:MIGRATION** `WEB-REQ.17` Existing site audited: URLs, content, integrations, forms, ranking pages. *Verify:* audit document.
- [ ] **C:PII** `WEB-REQ.18` Privacy and legal needs identified with Legal before design is final. *Verify:* Legal note.
- [ ] **O** `WEB-REQ.19` Each requirement traceable to its test. *Verify:* traceability table.
