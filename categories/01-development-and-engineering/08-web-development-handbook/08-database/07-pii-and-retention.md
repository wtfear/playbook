---
title: "PII and Retention"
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

# PII and Retention

## 1. Purpose & Scope
Limit exposure and support user deletion requests cleanly without breaking referential integrity.

## 2. Roles & Handoffs
Backend Developer implements deletion/anonymization paths; Delivery Lead confirms retention periods with client.

## 3. When It Applies
Any database storing user PII.

## 4. Core Standards & Rules
- Do not invent retention periods; record client-approved rules or mark `[Pending Founder Decision]`.
- Support account deletion or PII anonymization while preserving legally required financial/audit records.

## 5. Practical Steps
1. Tag PII columns in schema docs.
2. Implement and test user deletion/anonymization workflow.

## 6. Verification Criteria
- [ ] PII fields are inventoried and deletion/anonymization path is tested.

## 7. Evidence & Artifacts
- PII schema inventory and deletion test log.

## 8. Common Pitfalls & Open Questions
- Hard-deleting a user row and cascadingly wiping historical accounting invoices.
