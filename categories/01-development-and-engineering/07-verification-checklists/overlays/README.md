---
title: "Situational Overlays (OVR)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "../criteria/overlays.md"
  - "../../05-engagement-patterns/README.md"
  - "../../03-delivery-lifecycle/12-retirement-and-client-exit.md"
---

# Situational Overlays (`OVR`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Overlays and `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until marked `status: approved`.

> [!IMPORTANT]
> **Overlays scope or override `core.md` — they do NOT stack on top of all 202 Core items.** Use an overlay when the engagement pattern makes running the full Core + Testing pyramid unsafe, wasteful, or inapplicable.

---

## Available Overlays

| Overlay | Code | Pattern / Stage | How It Interacts With `core.md` |
| :--- | :---: | :--- | :--- |
| [`hotfix.md`](./hotfix.md) | `OVR-HFX` | Emergency Production Hotfix (`P0`/`P1`) | **Overrides** `core.md` and `CORE-T*` during the incident window (`13` items) |
| [`prototype.md`](./prototype.md) | `OVR-PRO` | Time-Boxed Prototype / PoC | **Overrides** heavy production Core/Testing gates while keeping safety floors (`13` items) |
| [`takeover.md`](./takeover.md) | `OVR-TKV` | Existing / Legacy Codebase Takeover | **Precedes** normal feature work as the Stage 03 stabilization gate (`16` items) |
| [`client-exit.md`](./client-exit.md) | `OVR-EXT` | Stage 12 Retirement & Client Exit | **Replaces** build/release gates at engagement closure or sunset (`16` items) |

All `58` overlay items have 1-to-1 objective criteria in [`../criteria/overlays.md`](../criteria/overlays.md).
