---
title: "Architecture Style and Right-Sizing"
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

# Architecture Style and Right-Sizing

## 1. Purpose & Scope
Prevent microservices bloat on simple projects and spaghetti monoliths on complex SaaS.

## 2. Roles & Handoffs
Tech Lead proposes architecture; Senior Peer Reviewer challenges complexity.

## 3. When It Applies
Every new project or major re-architecture.

## 4. Core Standards & Rules
- Default to the simplest architecture (static site, modular monolith, or managed BaaS) that meets requirements.
- Justify any distributed services or custom infrastructure in a Decision Record.

## 5. Practical Steps
1. Assess project risk tier, team size, and expected scale.
2. Select architecture style and document key boundaries.

## 6. Verification Criteria
- [ ] Architecture style matches project tier and is documented.

## 7. Evidence & Artifacts
- Architecture overview or Decision Record.

## 8. Common Pitfalls & Open Questions
- Adopting Kubernetes or event buses for a 10-page marketing site.

## Verification Checkbook (`WEB-ARC` — 12 items)

- [ ] **M** `WEB-ARC.01` Simplest architecture that meets the requirements, with a one-line reason. *Verify:* decision note.
- [ ] **M** `WEB-ARC.02` Technology stack chosen with reasons (founders decide defaults). *Verify:* decision note.
- [ ] **M** `WEB-ARC.03` Rendering approach chosen (static, server, client, mixed) with SEO and speed effects considered. *Verify:* decision note.
- [ ] **M** `WEB-ARC.04` Hosting approach and region chosen and documented. *Verify:* decision note.
- [ ] **M** `WEB-ARC.05` Components and responsibilities described; data model reviewed. *Verify:* overview and schema.
- [ ] **M** `WEB-ARC.06` Application is stateless, with sessions, files, and jobs kept outside a single server. *Verify:* design review.
- [ ] **M** `WEB-ARC.07` Behaviour defined when each third-party service is slow or down. *Verify:* table in design.
- [ ] **M** `WEB-ARC.08` Client can maintain the result (skills, platform, documentation). *Verify:* client acknowledgement.
- [ ] **M** `WEB-ARC.09` Lock-in and export routes noted. *Verify:* decision note.
- [ ] **C:MULTITENANT** `WEB-ARC.10` Tenant isolation designed for data, files, caches, and logs. *Verify:* design review.
- [ ] **C:PUBLICAPI** `WEB-ARC.11` API contract designed before building. *Verify:* contract document.
- [ ] **O** `WEB-ARC.12` Lightweight design review by a second person. *Verify:* review notes.
