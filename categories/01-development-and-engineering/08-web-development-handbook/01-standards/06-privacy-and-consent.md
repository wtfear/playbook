---
title: "Privacy and Consent"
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

# Privacy and Consent

## 1. Purpose & Scope
Respect user privacy and prevent unauthorized tracking scripts from firing before consent.

## 2. Roles & Handoffs
Delivery Lead confirms applicable jurisdictions with client; Developer integrates Consent Management Platform (CMP) and gated tags; Legal/Client approves policy text.

## 3. When It Applies
All sites collecting personal data, cookies, or analytics.

## 4. Core Standards & Rules
- Collect only personal data strictly needed for the stated feature.
- Non-essential analytics and marketing tags must not fire before user consent where consent is required.
- Privacy policy and cookie notices are client-approved before launch.

## 5. Practical Steps
1. Document all cookies, trackers, and personal data flows during intake.
2. Integrate consent banner/CMP and wire tag-firing conditions.
3. Verify in browser DevTools that blocked tags do not fire before opt-in.

## 6. Verification Criteria
- [ ] Network tab confirms non-essential trackers are suppressed prior to consent.
- [ ] Privacy/cookie policy links are live and client-approved.

## 7. Evidence & Artifacts
- DevTools network capture before and after consent.
- Client approval record for privacy/cookie copy.

## 8. Common Pitfalls & Open Questions
- Embedding Google Analytics or Meta Pixel directly in `<head>` bypassing the CMP.
- Assuming the agency provides legal advice instead of requiring client legal sign-off.
