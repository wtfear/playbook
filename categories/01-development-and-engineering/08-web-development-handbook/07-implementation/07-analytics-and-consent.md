---
title: "Analytics and Consent"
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

# Analytics and Consent

## 1. Purpose & Scope
Measure business KPIs accurately while respecting user consent choices.

## 2. Roles & Handoffs
Developer integrates CMP and event tracking; Delivery/Marketing verifies events.

## 3. When It Applies
All sites with analytics, pixels, or conversion tracking.

## 4. Core Standards & Rules
- Gate non-essential analytics/marketing scripts behind CMP consent state.
- Never send PII (email, phone, full name) in analytics URLs or event payloads.

## 5. Practical Steps
1. Define tracking plan (pageviews + key conversion events).
2. Test consent opt-in, opt-out, and event firing in browser DevTools.

## 6. Verification Criteria
- [ ] No tracking requests fire prior to consent where consent is required.
- [ ] Key conversion events fire once with expected parameters.

## 7. Evidence & Artifacts
- DevTools network/Tag Assistant screenshot before and after consent.

## 8. Common Pitfalls & Open Questions
- Firing duplicate purchase events on page refresh.
