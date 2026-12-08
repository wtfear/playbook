---
title: "Scheduled Updates and Patching"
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

# Scheduled Updates and Patching

## 1. Purpose & Scope
Keep retained client sites secure and up to date without surprise breakages.

## 2. Roles & Handoffs
Maintenance Engineer applies and tests updates; QA/Lead spot-checks staging.

## 3. When It Applies
Retainer and maintenance clients.

## 4. Core Standards & Rules
- Test dependency/CMS updates on staging before applying to production.
- Prioritize critical security patches promptly.

## 5. Practical Steps
1. Review outdated packages/CVEs on agreed schedule.
2. Apply updates in staging, run smoke tests, then deploy to production.

## 6. Verification Criteria
- [ ] Updates verified in staging prior to production rollout.

## 7. Evidence & Artifacts
- Maintenance PR / patch log.

## 8. Common Pitfalls & Open Questions
- Running auto-updates directly in production without testing.

## Verification Checkbook (`WEB-MNT` — 9 items)

> **Agency Safeguard (`OVR-EXT.09` — No Unilateral Key/Asset Deletion):** At client exit, revoke ONLY agency IAM/repo/VPN access and NEVER unilaterally delete client-owned KMS/encryption keys or cloud assets. Any client data or key destruction requires written client authorization and execution by the client's infrastructure owner.

- [ ] **M** `WEB-MNT.01` Bug-fix intake and severity levels agreed for the support period. *Verify:* agreed note.
- [ ] **M** `WEB-MNT.02` Security and dependency updates on a schedule set per project. *Verify:* schedule and log.
- [ ] **M** `WEB-MNT.03` End-of-life dates tracked for the platform, framework, runtime, and plugins. *Verify:* register.
- [ ] **M** `WEB-MNT.04` Backups and restores re-verified on schedule. *Verify:* records.
- [ ] **M** `WEB-MNT.05` Renewals and certificates tracked. *Verify:* calendar.
- [ ] **M** `WEB-MNT.06` At the end of the engagement: agency access revoked, shared credentials rotated, final backup delivered. *Verify:* revocation record. *(Playbook `OVR-EXT.09`: revoke ONLY agency IAM/repo/VPN access on exit and NEVER unilaterally delete client-owned KMS/encryption keys or cloud assets; any client data/key destruction requires written client authorization and execution by the client's infrastructure owner.)*
- [ ] **C:PII** `WEB-MNT.07` Client data returned or deleted per the agreement, confirmed in writing (Legal decides terms). *Verify:* confirmation. *(Playbook `OVR-EXT.09`: revoke ONLY agency IAM/repo/VPN access on exit and NEVER unilaterally delete client-owned KMS/encryption keys or cloud assets; any client data/key destruction requires written client authorization and execution by the client's infrastructure owner.)*
- [ ] **O** `WEB-MNT.08` Periodic health report to the client. *Verify:* report.
- [ ] **O** `WEB-MNT.09` Technical-debt register reviewed. *Verify:* review notes.
