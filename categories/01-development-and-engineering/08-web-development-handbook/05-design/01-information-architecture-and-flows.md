---
title: "Information Architecture and Flows"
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

# Information Architecture and Flows

## 1. Purpose & Scope
Ensure users can find information and complete tasks intuitively without dead ends.

## 2. Roles & Handoffs
UX/UI Designer creates sitemap and flows; Delivery & Tech Leads review feasibility.

## 3. When It Applies
All websites and web applications.

## 4. Core Standards & Rules
- Validate navigation depth, URL hierarchy, and key user flows before visual polish.
- Align sitemap with SEO and content strategy.

## 5. Practical Steps
1. Produce sitemap and wireframe flows for key journeys.
2. Review with client and engineering before high-fidelity UI.

## 6. Verification Criteria
- [ ] Sitemap and core user flows approved by client and reviewed by engineering.

## 7. Evidence & Artifacts
- Approved wireframe/sitemap link.

## 8. Common Pitfalls & Open Questions
- Designing pretty pages without mapping how users get from A to B.

## Verification Checkbook (`WEB-UXD` — 17 items)

- [ ] **M** `WEB-UXD.01` Sitemap and navigation defined. *Verify:* diagram.
- [ ] **M** `WEB-UXD.02` Home page states what the site is, for whom, and why. *Verify:* five-second test with someone new.
- [ ] **C:CONVERSION** `WEB-UXD.03` Primary call to action visible without scrolling on desktop and mobile. *Verify:* screenshots at agreed sizes.
- [ ] **O** `WEB-UXD.04` Sticky or always-reachable call to action on mobile. *Verify:* mobile test.
- [ ] **M** `WEB-UXD.05` Custom 404 and error pages. *Verify:* open a missing URL and a forced error.
- [ ] **M** `WEB-UXD.06` Thank-you or confirmation page or state after every form, booking, and order. *Verify:* submit each form.
- [ ] **M** `WEB-UXD.07` Real, working contact details shown, with a monitored inbox or number. *Verify:* send a test message.
- [ ] **C:PII** `WEB-UXD.08` Privacy policy and cookie notice present, text from client or Legal. *Verify:* pages open.
- [ ] **C:ACCOUNTS** `WEB-UXD.09` Terms present when there are accounts, payments, or a shop. *Verify:* page opens. (also C:SHOP, C:PAY)
- [ ] **C:SHOP** `WEB-UXD.10` Returns, refund, delivery, and pricing pages. *Verify:* pages open.
- [ ] **C:PII** `WEB-UXD.11` Business identity details where required (Legal decides). *Verify:* Legal note.
- [ ] **M** `WEB-UXD.12` Loading, empty, error, and success states on every main screen. *Verify:* walkthrough.
- [ ] **M** `WEB-UXD.13` No placeholder text, dummy images, test data, example emails, or staging links. *Verify:* crawl and search the codebase.
- [ ] **M** `WEB-UXD.14` No fake testimonials, reviews, counters, or badges (Legal decides exposure). *Verify:* content review.
- [ ] **M** `WEB-UXD.15` No dead links; external links safe. *Verify:* link checker run.
- [ ] **M** `WEB-UXD.16` Support list of browsers and devices agreed. *Verify:* list.
- [ ] **O** `WEB-UXD.17` Style guide or design system. *Verify:* document.
