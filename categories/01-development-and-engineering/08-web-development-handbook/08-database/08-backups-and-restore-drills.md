---
title: "Backups and Restore Drills"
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

# Backups and Restore Drills

## 1. Purpose & Scope
Ensure backups actually restore cleanly when an incident happens.

## 2. Roles & Handoffs
DevOps/Tech Lead configures backups and runs restore test; Delivery Lead confirms retention/RPO with client.

## 3. When It Applies
All production databases and stateful storage.

## 4. Core Standards & Rules
- Enable automated daily backups (and PITR where supported) before go-live.
- A backup is not verified until a restore has been tested into an isolated environment.

## 5. Practical Steps
1. Verify automated backup schedule and encryption.
2. Perform a test restore to staging/scratch DB and verify app boot.

## 6. Verification Criteria
- [ ] Automated backups active and at least one test restore verified.

## 7. Evidence & Artifacts
- Backup config screenshot and restore drill log.

## 8. Common Pitfalls & Open Questions
- Discovering after an outage that backups were disabled or corrupted.

## Verification Checkbook (`WEB-BDR` — 10 items)

- [ ] **M** `WEB-BDR.01` Recovery targets (acceptable data loss and outage) agreed with the client. *Verify:* agreed note.
- [ ] **C:DB** `WEB-BDR.02` Automated database backups, with point-in-time recovery where the targets need it. *Verify:* provider settings.
- [ ] **M** `WEB-BDR.03` Backups stored separately from the live system, encrypted, and access-limited. *Verify:* storage settings.
- [ ] **M** `WEB-BDR.04` Files and uploaded content included in backups. *Verify:* backup contents.
- [ ] **M** `WEB-BDR.05` Restore tested at least once before launch and on a schedule set per project. *Verify:* restore record. *(Schedule and retention cadence remain per-project in the project decisions table.)*
- [ ] **M** `WEB-BDR.06` Written steps to rebuild the whole system from scratch, tried once. *Verify:* rebuild record.
- [ ] **M** `WEB-BDR.07` Configuration and secrets recoverable without the original developer. *Verify:* recovery test.
- [ ] **M** `WEB-BDR.08` Restoring one customer's data without affecting others is possible or documented. *Verify:* procedure (C:MULTITENANT).
- [ ] **C:HIGHTRAFFIC** `WEB-BDR.09` Failure drill: lose a server or zone and observe. *Verify:* drill record. *(Gated on `C:HIGHTRAFFIC` or explicitly contracted SOW scope.)*
- [ ] **O** `WEB-BDR.10` Backup copies in a second location or account. *Verify:* settings.
