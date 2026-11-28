---
title: "Overlay: Existing Project Takeover (OVR-TKV)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../README.md"
  - "../core.md"
  - "../criteria/overlays.md"
  - "../../05-engagement-patterns/existing-project-takeovers.md"
  - "../../03-delivery-lifecycle/03-existing-system-assessment.md"
---

# Overlay: Existing Project Takeover (`OVR-TKV`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed Stage 03 stabilization gate for inherited/legacy codebases. Not approved policy until marked `status: approved`.

> [!IMPORTANT]
> **Overlay Scope:** When `TAKEOVER` is active, complete **this 16-item overlay first during Stage 03 Assessment** before applying standard `core.md` + `types/` gates to new feature work.

**Source playbooks:** [`existing-project-takeovers.md`](../../05-engagement-patterns/existing-project-takeovers.md) (Sec 2–6), [`03-existing-system-assessment.md`](../../03-delivery-lifecycle/03-existing-system-assessment.md), [`open-questions.md`](../../open-questions.md) (`ENG-Q05`).

## Legacy & Takeover Stabilization Gate (`OVR-TKV`)

- [ ] **M** `OVR-TKV.01` Full custody inventory completed: repositories, cloud accounts, domains/DNS, CI/CD, and third-party vendor consoles - [criteria](../criteria/overlays.md#ovr-tkv01)
- [ ] **M** `OVR-TKV.02` Verified baseline backup of production database, storage, and env config captured *before* making any code or infra edits - [criteria](../criteria/overlays.md#ovr-tkv02)
- [ ] **M** `OVR-TKV.03` Previous agency/contractor access revoked and all shared admin passwords, DB credentials, and API keys rotated - [criteria](../criteria/overlays.md#ovr-tkv03)
- [ ] **M** `OVR-TKV.04` Git history and working tree scanned for leaked secrets; any exposed keys rotated immediately - [criteria](../criteria/overlays.md#ovr-tkv04)
- [ ] **M** `OVR-TKV.05` Dependency, runtime EOL, and CVE vulnerability audit executed and critical exposures flagged - [criteria](../criteria/overlays.md#ovr-tkv05)
- [ ] **M** `OVR-TKV.06` Reproducible local/containerized dev environment documented so any engineer on the 20-member team can build and run the app - [criteria](../criteria/overlays.md#ovr-tkv06)
- [ ] **M** `OVR-TKV.07` Separate staging environment verified with zero shared credentials or live customer data bleed from production (`ENG-Q18`) - [criteria](../criteria/overlays.md#ovr-tkv07)
- [ ] **M** `OVR-TKV.08` Automated CI pipeline established (at minimum build, lint, and existing/smoke test execution on PRs) - [criteria](../criteria/overlays.md#ovr-tkv08)
- [ ] **M** `OVR-TKV.09` Characterization / smoke tests added around critical business journeys before refactoring (`CORE-TDES.05`) - [criteria](../criteria/overlays.md#ovr-tkv09)
- [ ] **M** `OVR-TKV.10` Current deploy and rollback procedure tested in staging (or documented from live infra) - [criteria](../criteria/overlays.md#ovr-tkv10)
- [ ] **C:PII** `OVR-TKV.11` Personal data storage, logging, and third-party data flows audited for obvious exposure gaps - [criteria](../criteria/overlays.md#ovr-tkv11)
- [ ] **M** `OVR-TKV.12` Pre-existing defects, security gaps, and tech debt baselined in a dated Takeover Assessment Report - [criteria](../criteria/overlays.md#ovr-tkv12)
- [ ] **M** `OVR-TKV.13` Sales and Legal notified of pre-existing defects/vulnerabilities for SOW liability boundary alignment (`ENG-Q05`) - [criteria](../criteria/overlays.md#ovr-tkv13)
- [ ] **M** `OVR-TKV.14` Phased stabilization vs. new-feature backlog agreed with client and Project Delivery - [criteria](../criteria/overlays.md#ovr-tkv14)
- [ ] **O** `OVR-TKV.15` Rewrite-vs-remediate recommendation documented when architecture or EOL debt blocks safe maintenance - [criteria](../criteria/overlays.md#ovr-tkv15)
- [ ] **O** `OVR-TKV.16` Basic uptime/error monitoring verified or added if the inherited system had none - [criteria](../criteria/overlays.md#ovr-tkv16)
