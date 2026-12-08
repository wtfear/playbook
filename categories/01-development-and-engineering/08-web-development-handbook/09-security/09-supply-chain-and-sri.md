---
title: "Supply Chain and SRI"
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

# Supply Chain and SRI

## 1. Purpose & Scope
Reduce risk from compromised npm/PyPI packages or third-party CDN scripts.

## 2. Roles & Handoffs
Developers vet packages and pin versions; Frontend sets SRI on static external assets.

## 3. When It Applies
All projects using external packages or third-party CDN scripts.

## 4. Core Standards & Rules
- Install dependencies strictly from committed lockfiles.
- Use Subresource Integrity (`integrity="..."`) for static third-party CDN scripts/styles where supported.

## 5. Practical Steps
1. Audit third-party scripts and remove unused trackers/libraries.
2. Verify SRI hashes on static external script/link tags.

## 6. Verification Criteria
- [ ] Lockfiles committed and external static CDN assets pinned with SRI where applicable.

## 7. Evidence & Artifacts
- Lockfile diff and HTML tag inspection.

## 8. Common Pitfalls & Open Questions
- Loading `latest` unpinned third-party scripts from random CDNs.

## Verification Checkbook (`WEB-SUP` — 15 items)

> **Agency Safeguards (`ENG-Q20` & `ENG-Q22`):** Enforce daily remote git push + shared agency secret vault continuity (`ENG-Q20`) and organization-managed contractor seats with mandatory 2FA and same-day offboarding audits (`ENG-Q22`).

- [ ] **M** `WEB-SUP.01` Separate development, staging, and production, differing only by configuration. *Verify:* configuration diff.
- [ ] **M** `WEB-SUP.02` Secrets in a secret store; none in code, history, tickets, or chat. *Verify:* history scan.
- [ ] **M** `WEB-SUP.03` Secret rotation procedure exists and was exercised once. *Verify:* rotation record.
- [ ] **M** `WEB-SUP.04` Dependency versions locked; lockfile committed. *Verify:* repository.
- [ ] **M** `WEB-SUP.05` Dependencies scanned for known vulnerabilities on every change; fix timelines set per project. *Verify:* scan report.
- [ ] **M** `WEB-SUP.06` Packages checked for existence, maintenance, licence, and look-alike names. *Verify:* dependency review.
- [ ] **M** `WEB-SUP.07` Build and pipeline actions pinned to exact versions. *Verify:* pipeline file.
- [ ] **M** `WEB-SUP.08` Repository branch protection and multi-factor on code hosting accounts. *Verify:* settings.
- [ ] **M** `WEB-SUP.09` Individual access for each person; no shared logins. *Verify:* access list. *(Playbook `ENG-Q22`: organization-managed contractor seats + mandatory 2FA + same-day offboarding audit.)*
- [ ] **M** `WEB-SUP.10` Access reviewed on a schedule set per project; leavers' access removed promptly. *Verify:* review record. *(Playbook `ENG-Q22`: revoke organization-managed contractor seats and audit access on the same day of offboarding.)*
- [ ] **M** `WEB-SUP.11` Emergency access defined and logged. *Verify:* procedure.
- [ ] **M** `WEB-SUP.12` Register of third-party services with terms, outage plan, and exit route. *Verify:* register.
- [ ] **M** `WEB-SUP.13` Every change reviewed by a second person, or a self-review checklist when alone. *Verify:* review records.
- [ ] **O** `WEB-SUP.14` Automated dependency updates. *Verify:* configuration.
- [ ] **O** `WEB-SUP.15` Signed commits or build provenance. *Verify:* settings.
