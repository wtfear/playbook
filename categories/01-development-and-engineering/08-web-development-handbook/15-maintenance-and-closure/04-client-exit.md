---
title: "Client Exit"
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

# Client Exit

## 1. Purpose & Scope
Ensure professional, secure offboarding when an engagement ends or moves to another vendor.

## 2. Roles & Handoffs
Delivery Lead coordinates offboarding; Tech Lead/Ops revokes access and archives.

## 3. When It Applies
Ending retainers, completed one-off builds, or client transitions.

## 4. Core Standards & Rules
- Ensure client has all agreed assets, backups, and ownership before revoking agency access.
- Remove agency SSH keys, personal tokens, and billing cards from client-owned accounts.
- Archive project records cleanly per agency retention rules.

## 5. Practical Steps
1. Confirm final invoice/handover obligations are settled.
2. Remove agency credentials/access and delete local client secrets.

## 6. Verification Criteria
- [ ] Client assets handed over, agency access revoked, and local secrets purged.

## 7. Evidence & Artifacts
- Completed client-exit checklist.

## 8. Common Pitfalls & Open Questions
- Retaining stale admin access or client `.env` secrets on developer laptops forever.
