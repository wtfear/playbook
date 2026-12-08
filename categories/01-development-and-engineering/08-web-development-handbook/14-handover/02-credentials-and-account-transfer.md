---
title: "Credentials and Account Transfer"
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

# Credentials and Account Transfer

## 1. Purpose & Scope
Transfer ownership securely and revoke temporary agency access when appropriate.

## 2. Roles & Handoffs
Tech Lead & Ops transfer admin ownership; Client confirms receipt and 2FA.

## 3. When It Applies
Projects transferring to client ownership or external teams.

## 4. Core Standards & Rules
- Never send passwords or API keys in plain email or Slack; use secure secret sharing.
- Verify client has billing/admin control and rotate temporary agency keys after transfer.

## 5. Practical Steps
1. Inventory all accounts (Git, hosting, DB, DNS, analytics, PSP, email).
2. Transfer ownership, verify client login + MFA, and clean up temporary access.

## 6. Verification Criteria
- [ ] All agreed accounts transferred and verified by client.

## 7. Evidence & Artifacts
- Account transfer checklist.

## 8. Common Pitfalls & Open Questions
- Leaving agency developers as the sole billing/admin owners on a client’s live Stripe or AWS.
