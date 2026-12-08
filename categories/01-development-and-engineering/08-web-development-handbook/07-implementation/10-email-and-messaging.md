---
title: "Email and Messaging"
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

# Email and Messaging

## 1. Purpose & Scope
Ensure password resets, receipts, and notifications land in inboxes rather than spam folders.

## 2. Roles & Handoffs
Backend Developer integrates email provider; DevOps/Client configures DNS records.

## 3. When It Applies
All projects sending transactional emails or notifications.

## 4. Core Standards & Rules
- Configure SPF, DKIM, and DMARC on the sending domain before launch.
- Redirect or trap outbound emails in staging so real users never receive test messages.

## 5. Practical Steps
1. Build responsive, plain-text-fallback email templates.
2. Verify DNS records and test deliverability in staging.

## 6. Verification Criteria
- [ ] SPF and DKIM pass on test emails from the sending domain.
- [ ] Staging emails cannot reach external customer addresses.

## 7. Evidence & Artifacts
- Email header authentication check (SPF/DKIM pass) and staging mail-trap screenshot.

## 8. Common Pitfalls & Open Questions
- Launching without DKIM/SPF and wondering why password-reset emails vanish.
