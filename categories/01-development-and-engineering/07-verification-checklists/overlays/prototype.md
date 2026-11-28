---
title: "Overlay: Prototype and Proof of Concept (OVR-PRO)"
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
  - "../../05-engagement-patterns/prototypes-and-proofs-of-concept.md"
  - "../../01-engineering-governance/project-risk-and-tailoring.md"
---

# Overlay: Prototype and Proof of Concept (`OVR-PRO`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed lightweight overlay for time-boxed prototypes, spikes, and PoCs. Not approved policy until marked `status: approved`.

> [!IMPORTANT]
> **Override Scope:** When `PROTOTYPE` is active, **this 13-item overlay replaces heavy production `core.md` and `CORE-T*` gates** (such as full test pyramids, load testing, DR drills, and multi-stage release pipelines) while enforcing non-negotiable data, credential, and AI spend safety.

**Source playbooks:** [`prototypes-and-proofs-of-concept.md`](../../05-engagement-patterns/prototypes-and-proofs-of-concept.md) (Sec 2–6), [`project-risk-and-tailoring.md`](../../01-engineering-governance/project-risk-and-tailoring.md), [`open-questions.md`](../../open-questions.md) (`ENG-Q21`).

## Prototype & PoC Gate (`OVR-PRO`)

- [ ] **M** `OVR-PRO.01` Single hypothesis or technical question to validate is written down with time-boxed scope - [criteria](../criteria/overlays.md#ovr-pro01)
- [ ] **M** `OVR-PRO.02` Visible "Prototype / Not for Production" label or banner shown in the UI and repository `README` - [criteria](../criteria/overlays.md#ovr-pro02)
- [ ] **M** `OVR-PRO.03` Zero real customer PII or production database dumps used (synthetic or mock data only) - [criteria](../criteria/overlays.md#ovr-pro03)
- [ ] **M** `OVR-PRO.04` Zero production credentials or shared client secrets embedded; prototype runs in an isolated sandbox or ephemeral environment - [criteria](../criteria/overlays.md#ovr-pro04)
- [ ] **M** `OVR-PRO.05` Publicly reachable PoC demos are access-gated (basic auth, IP allow-list, or invite-only login) so unauthenticated users cannot abuse endpoints - [criteria](../criteria/overlays.md#ovr-pro05)
- [ ] **C:AI** `OVR-PRO.06` Hard monthly/per-run spend cap and usage alerts set on AI provider dashboards (`ENG-Q21`) - [criteria](../criteria/overlays.md#ovr-pro06)
- [ ] **M** `OVR-PRO.07` Source code committed to a dedicated repo/branch with `.env.example` and no committed secrets - [criteria](../criteria/overlays.md#ovr-pro07)
- [ ] **M** `OVR-PRO.08` Minimal `README` documents local setup, required env vars, and how to run the demo - [criteria](../criteria/overlays.md#ovr-pro08)
- [ ] **M** `OVR-PRO.09` Core hypothesis walkthrough demonstrated and recorded against the agreed validation goal - [criteria](../criteria/overlays.md#ovr-pro09)
- [ ] **M** `OVR-PRO.10` Explicit post-PoC recommendation recorded: discard, refactor, or rebuild cleanly from scratch - [criteria](../criteria/overlays.md#ovr-pro10)
- [ ] **M** `OVR-PRO.11` Written client acknowledgment confirms skipped production hardening (security, scale, availability, compliance) before demo handover - [criteria](../criteria/overlays.md#ovr-pro11)
- [ ] **O** `OVR-PRO.12` Ephemeral demo hosting scheduled for teardown or archive once evaluation concludes - [criteria](../criteria/overlays.md#ovr-pro12)
- [ ] **O** `OVR-PRO.13` Key technical learnings captured as a brief note or ADR if transitioning to a full build - [criteria](../criteria/overlays.md#ovr-pro13)
