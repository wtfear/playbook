---
title: "Overlay: Emergency Production Hotfix (OVR-HFX)"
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
  - "../../05-engagement-patterns/emergency-fixes.md"
  - "../../04-engineering-standards/source-control-and-change-integration.md"
  - "../../04-engineering-standards/backup-recovery-and-incident-engineering.md"
---

# Overlay: Emergency Production Hotfix (`OVR-HFX`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed fast-track overlay for emergency production fixes. Not approved policy until marked `status: approved`.

> [!IMPORTANT]
> **Override Scope:** During an active P0/P1 production incident (`HOTFIX` flag active), **this 13-item overlay replaces the full `core.md` and `testing/core-testing-checklist.md` gates** so engineers can restore service safely without completing 180+ build-time items.

**Source playbooks:** [`emergency-fixes.md`](../../05-engagement-patterns/emergency-fixes.md) (Sec 2–3), [`source-control-and-change-integration.md`](../../04-engineering-standards/source-control-and-change-integration.md), [`backup-recovery-and-incident-engineering.md`](../../04-engineering-standards/backup-recovery-and-incident-engineering.md).

## Hotfix Fast-Track Gate (`OVR-HFX`)

- [ ] **M** `OVR-HFX.01` Incident ticket logged with observed customer impact, severity, and reproduction steps - [criteria](../criteria/overlays.md#ovr-hfx01)
- [ ] **M** `OVR-HFX.02` Rollback vs. roll-forward evaluated first (prefer reverting bad deploy when a recent release caused the outage) - [criteria](../criteria/overlays.md#ovr-hfx02)
- [ ] **M** `OVR-HFX.03` Dedicated hotfix branch (`hotfix/<issue-slug>`) cut directly from the current production release tag, never from an active feature branch - [criteria](../criteria/overlays.md#ovr-hfx03)
- [ ] **M** `OVR-HFX.04` Diff strictly scoped to the minimal fix (zero unrelated refactors, formatting sweeps, or unreleased features) - [criteria](../criteria/overlays.md#ovr-hfx04)
- [ ] **M** `OVR-HFX.05` Fast-track peer review completed by a second engineer or Technical Lead focusing on side effects and blast radius - [criteria](../criteria/overlays.md#ovr-hfx05)
- [ ] **M** `OVR-HFX.06` Secret and security sanity check passed (no hardcoded credentials, auth bypasses, or unsafe debug flags introduced) - [criteria](../criteria/overlays.md#ovr-hfx06)
- [ ] **M** `OVR-HFX.07` Targeted regression test added or verified alongside automated CI build/test pass before deploy (unless Technical Lead signs an explicit CI waiver) - [criteria](../criteria/overlays.md#ovr-hfx07)
- [ ] **M** `OVR-HFX.08` Explicit rollback command or artifact digest confirmed before pushing the hotfix - [criteria](../criteria/overlays.md#ovr-hfx08)
- [ ] **C:DB** `OVR-HFX.09` Any schema or data-repair script tested on a non-production snapshot with a pre-execution backup taken - [criteria](../criteria/overlays.md#ovr-hfx09)
- [ ] **M** `OVR-HFX.10` Post-deploy production smoke check verifies the broken user journey works and error rates stabilize - [criteria](../criteria/overlays.md#ovr-hfx10)
- [ ] **M** `OVR-HFX.11` Incident status communicated to Project Delivery and affected client stakeholders - [criteria](../criteria/overlays.md#ovr-hfx11)
- [ ] **M** `OVR-HFX.12` Hotfix merged back into `main` and active staging branches immediately after production deploy - [criteria](../criteria/overlays.md#ovr-hfx12)
- [ ] **M** `OVR-HFX.13` Follow-up ticket created for blameless post-incident review and any deferred test/hardening work - [criteria](../criteria/overlays.md#ovr-hfx13)
