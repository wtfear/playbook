---
title: "Privacy and DSAR"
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

# Privacy and DSAR

## 1. Purpose & Scope
Ensure teams know how to fulfill user privacy requests (access, export, delete) quickly.

## 2. Roles & Handoffs
Backend Developer builds export/delete capability; Delivery/Client confirms operational owner.

## 3. When It Applies
Apps storing user accounts or personal data.

## 4. Core Standards & Rules
- Document how user data export and deletion requests are executed.
- Verify deletion removes or anonymizes PII across primary DB, search indexes, and backups/logs policy.

## 5. Practical Steps
1. Implement self-serve or admin-assisted export and delete workflows.
2. Test deletion on a staging account.

## 6. Verification Criteria
- [ ] Data export and deletion/anonymization workflow documented and tested.

## 7. Evidence & Artifacts
- Staging deletion/export test log.

## 8. Common Pitfalls & Open Questions
- Deleting the user from the DB while leaving their PII in a third-party CRM or analytics tool.

## Verification Checkbook (`WEB-PRV` — 12 items)

> **Ownership Boundary:** Legal/Client owns consent rules, data retention periods, breach-notification timelines, and regulated-data mandates; record project-specific values in the project decisions table.

- [ ] **C:PII** `WEB-PRV.01` Data inventory: what personal data, where, why, how long. *Verify:* inventory.
- [ ] **C:PII** `WEB-PRV.02` Non-essential cookies and trackers load only after consent where required (Legal decides). *Verify:* clean-browser test.
- [ ] **C:PII** `WEB-PRV.03` Cookie declaration matches the cookies actually set. *Verify:* cookie scan.
- [ ] **C:PII** `WEB-PRV.04` Consent choice recorded and changeable. *Verify:* test.
- [ ] **C:PII** `WEB-PRV.05` No personal data sent to analytics or advertising tools unless approved. *Verify:* network inspection.
- [ ] **C:PII** `WEB-PRV.06` Logs, error reports, and traces free of personal data. *Verify:* log sample.
- [ ] **C:PII** `WEB-PRV.07` Access and deletion requests have a technical procedure that reaches backups' expiry, analytics, and email lists (Legal defines the process). *Verify:* test request.
- [ ] **C:PII** `WEB-PRV.08` Retention periods set and automatic clean-up in place (Legal decides periods). *Verify:* job record.
- [ ] **C:PII** `WEB-PRV.09` List of outside services that receive personal data, with data location. *Verify:* register.
- [ ] **C:PII** `WEB-PRV.10` Privacy notice matches real data use (Legal writes). *Verify:* Legal sign-off.
- [ ] **C:PII** `WEB-PRV.11` Breach-notification steps ready (Legal owns the duty). *Verify:* procedure.
- [ ] **C:REGULATED** `WEB-PRV.12` Regulated data types and extra controls agreed with Legal before design is final. *Verify:* Legal note.
