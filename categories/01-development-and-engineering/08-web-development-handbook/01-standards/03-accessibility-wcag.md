---
title: "Accessibility (WCAG)"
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

# Accessibility (WCAG)

## 1. Purpose & Scope
Make client websites and web apps usable by people with disabilities and compliant with common legal/contractual expectations.

## 2. Roles & Handoffs
Designer checks contrast and focus states; Frontend Developer implements semantic HTML/ARIA; QA runs automated and keyboard checks.

## 3. When It Applies
All public-facing websites, e-commerce stores, and web applications.

## 4. Core Standards & Rules
- Target WCAG 2.2 Level AA as the standard reference benchmark.
- Use native semantic HTML elements before reaching for custom ARIA roles.
- Ensure full keyboard operability, visible focus indicators, and valid form labels.

## 5. Practical Steps
1. Audit color contrast, typography, and focus order during design.
2. Build with semantic landmarks, alt text, and accessible form error messaging.
3. Test with automated tools (e.g., axe/Lighthouse) plus manual keyboard navigation.

## 6. Verification Criteria
- [ ] Automated accessibility scan reports zero critical or serious violations on core templates.
- [ ] Core user journeys are completable using keyboard only.

## 7. Evidence & Artifacts
- Accessibility scan report (Lighthouse / axe).
- Manual keyboard & screen-reader smoke test checklist.

## 8. Common Pitfalls & Open Questions
- Using clickable `<div>` elements instead of `<button>` or `<a>`.
- Missing accessible labels on icon-only buttons.

## Verification Checkbook (`WEB-A11` — 16 items)

- [ ] **M** `WEB-A11.01` Accessibility target agreed (WCAG 2.2 level AA is the usual reference). *Verify:* agreed note.
- [ ] **C:PII** `WEB-A11.02` Applicable accessibility regulations identified with Legal. *Verify:* Legal note.
- [ ] **M** `WEB-A11.03` Semantic HTML: headings, landmarks, lists, buttons versus links. *Verify:* automated scan plus inspection.
- [ ] **M** `WEB-A11.04` Whole site usable by keyboard with visible focus and no traps. *Verify:* keyboard walkthrough.
- [ ] **M** `WEB-A11.05` Focused element never hidden behind sticky bars or banners. *Verify:* keyboard walkthrough.
- [ ] **M** `WEB-A11.06` Skip link to main content. *Verify:* keyboard test.
- [ ] **M** `WEB-A11.07` Colour contrast meets the target; colour is never the only signal. *Verify:* contrast checker.
- [ ] **M** `WEB-A11.08` Images have meaningful alt text; decorative ones marked. *Verify:* scan and review.
- [ ] **M** `WEB-A11.09` Form fields labelled, errors tied to fields and announced. *Verify:* screen reader on one form.
- [ ] **M** `WEB-A11.10` Single-page apps move focus and update the page title on route change. *Verify:* keyboard and screen reader test.
- [ ] **M** `WEB-A11.11` Touch and click targets large enough; dragging has an alternative. *Verify:* mobile test.
- [ ] **M** `WEB-A11.12` Sign-in does not depend on solving a puzzle or remembering without help. *Verify:* flow review.
- [ ] **M** `WEB-A11.13` Page language set; reduced-motion respected; zoom and reflow work. *Verify:* browser settings test.
- [ ] **C:CMS** `WEB-A11.14` Video and audio have captions or transcripts. *Verify:* media check.
- [ ] **O** `WEB-A11.15` Manual screen reader pass of main flows. *Verify:* test notes.
- [ ] **O** `WEB-A11.16` Accessibility statement (Legal decides). *Verify:* page.
