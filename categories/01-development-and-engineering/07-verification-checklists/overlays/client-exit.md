---
title: "Overlay: Client Exit and Retirement (OVR-EXT)"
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
  - "../../03-delivery-lifecycle/12-retirement-and-client-exit.md"
---

# Overlay: Client Exit and Retirement (`OVR-EXT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed Stage 12 verification gate for client offboarding and system retirement. Not approved policy until marked `status: approved`.

> [!IMPORTANT]
> **Overlay Scope:** When `CLIENT-EXIT` is active (engagement closure or product sunset), **this 16-item overlay replaces build/release gates** and enforces safe handover, scoped agency access revocation, and strict protection of client-owned keys and cloud assets.

**Source playbooks:** [`12-retirement-and-client-exit.md`](../../03-delivery-lifecycle/12-retirement-and-client-exit.md) (Sec 2–5), [`10-handover-and-support-transition.md`](../../03-delivery-lifecycle/10-handover-and-support-transition.md).

## Client Exit & Decommissioning Gate (`OVR-EXT`)

- [ ] **M** `OVR-EXT.01` Written offboarding or decommissioning authorization obtained from both Technical Owner and Client Representative - [criteria](../criteria/overlays.md#ovr-ext01)
- [ ] **O** `OVR-EXT.02` Consumer/user advance retirement notice sent and acknowledged (for product sunsets) - [criteria](../criteria/overlays.md#ovr-ext02)
- [ ] **M** `OVR-EXT.03` Complete repository, infrastructure-as-code, architecture, and runbook handover inventory delivered to client - [criteria](../criteria/overlays.md#ovr-ext03)
- [ ] **M** `OVR-EXT.04` Complete data export generated with SHA-256 checksums and client receipt confirmed - [criteria](../criteria/overlays.md#ovr-ext04)
- [ ] **M** `OVR-EXT.05` Client-owned billing, cloud accounts, domains, DNS, and third-party vendor custody confirmed - [criteria](../criteria/overlays.md#ovr-ext05)
- [ ] **M** `OVR-EXT.06` Active traffic cutover or cessation verified before any teardown or access removal - [criteria](../criteria/overlays.md#ovr-ext06)
- [ ] **O** `OVR-EXT.07` DNS TTLs lowered and redirect or HTTP `410 Gone` tombstone configured (for retired public endpoints) - [criteria](../criteria/overlays.md#ovr-ext07)
- [ ] **M** `OVR-EXT.08` **Scoped agency revocation only:** revoke/delete ONLY agency IAM users, roles, repo seats, VPN access, and CI tokens - [criteria](../criteria/overlays.md#ovr-ext08)
- [ ] **M** `OVR-EXT.09` **No unilateral key/asset deletion:** zero agency-initiated deletion of client-owned KMS master keys, shared encryption keys, or live client cloud assets - [criteria](../criteria/overlays.md#ovr-ext09)
- [ ] **M** `OVR-EXT.10` Any client-account cryptographic purge or resource teardown executed or explicitly authorized in writing by the client's infra owner - [criteria](../criteria/overlays.md#ovr-ext10)
- [ ] **M** `OVR-EXT.11` Agency-hosted temporary staging databases, backups, and local engineer copies sanitized/removed (NIST SP 800-88 aligned) - [criteria](../criteria/overlays.md#ovr-ext11)
- [ ] **M** `OVR-EXT.12` Agency-side secrets/vault entries for the client archived or rotated/purged per retention rules - [criteria](../criteria/overlays.md#ovr-ext12)
- [ ] **M** `OVR-EXT.13` Outbound webhooks, cron jobs, and third-party integrations pointing to agency endpoints disconnected - [criteria](../criteria/overlays.md#ovr-ext13)
- [ ] **O** `OVR-EXT.14` Agency monitoring, PagerDuty/alerting, and error-tracking projects silenced or transferred to client - [criteria](../criteria/overlays.md#ovr-ext14)
- [ ] **M** `OVR-EXT.15` Billing audit confirms agency-side cloud/vendor spend for the client drops to `$0.00` after exit - [criteria](../criteria/overlays.md#ovr-ext15)
- [ ] **M** `OVR-EXT.16` Formal written offboarding sign-off archived via Project Delivery and Legal/Risk - [criteria](../criteria/overlays.md#ovr-ext16)
