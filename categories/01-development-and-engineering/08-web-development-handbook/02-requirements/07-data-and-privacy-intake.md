---
title: "Data and Privacy Intake"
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

# Data and Privacy Intake

## 1. Purpose & Scope
Identify all personal, financial, or regulated data early so privacy and security are built in.

## 2. Roles & Handoffs
Tech Lead & Delivery Lead map data flows; Client confirms legal/privacy obligations.

## 3. When It Applies
Any project collecting user data, payments, analytics, or forms.

## 4. Core Standards & Rules
- List every personal data field collected, where it is stored, and which third parties receive it.
- Confirm retention/deletion requirements with the client before schema design.

## 5. Practical Steps
1. Inventory forms, auth fields, analytics, and third-party integrations.
2. Flag high-risk data (payments, health, children, government IDs) immediately.

## 6. Verification Criteria
- [ ] Data inventory and third-party sub-processor list documented.

## 7. Evidence & Artifacts
- Data & privacy intake table.

## 8. Common Pitfalls & Open Questions
- Storing sensitive form attachments indefinitely in unencrypted email inboxes.
