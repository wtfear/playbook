---
title: "Go-Live Gate: All Mandatory & Conditional Items"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "./completion-summary-template.md"
  - "../00-start-here/project-profile-and-flags.md"
  - "../17-templates/project-checklist-copy.md"
---

# Go-Live Gate: All Mandatory (`M`) & Conditional (`C:FLAG`) Items

> [!NOTE]
> **PROPOSED DRAFT — not approved company policy until marked `approved`.**

- **Proposed Go-Live Gate:** Launch only when every `M` item and every active `C:FLAG` item is **Done** (with attached evidence matching its `*Verify:*` method), or marked `N/A` with a one-line reason, or carries a written exception accepted by both the client and the founders.
- **Coverage Rolled Up:** **347** `M` + `C:FLAG` items rolled up below across all **28 sections** (`WEB-REQ` through `WEB-AIF`), plus **37** non-blocking Optional (`O`) items referenced per section (**384** total atomic items in `01`–`15`).

---

## 1. Requirements and scope (`WEB-REQ`)

*Canonical source:* [`02-requirements/05-functional-requirements.md`](../02-requirements/05-functional-requirements.md) — **18** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-REQ.01` Business goal and success measures written in plain language. *Verify:* document link. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.02` Users and roles listed with main journeys. *Verify:* document link. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.03` In-scope and out-of-scope lists agreed with the client. *Verify:* client acknowledgement. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.04` Functional requirements written as individual testable items. *Verify:* list reviewed by client. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.05` Non-functional requirements stated: speed, security, accessibility, support list, availability, SEO, languages. *Verify:* document link. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.06` Acceptance criteria written for each main feature. *Verify:* each feature has criteria. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.07` Data to be collected or stored listed with sensitivity. *Verify:* data inventory. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.08` Third-party services and integrations listed. *Verify:* register. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.09` Content inventory with supplier and due dates. *Verify:* inventory. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.10` Assumptions and constraints written and confirmed; unconfirmed ones logged as risks. *Verify:* log. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.11` Priorities set (must, should, could). *Verify:* list. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.12` Requirements checked with the client early using wireframes or a prototype. *Verify:* review record. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.13` Change-handling route agreed (Project Delivery owns the process). *Verify:* agreed note. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.14` "Done" defined for the project. *Verify:* agreed note. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.15` Expected load and growth described (visitors, peaks, data volume), with the basis noted. *Verify:* load profile. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **M** `WEB-REQ.16` Availability and recovery expectations agreed in plain terms (Sales and Project Delivery own any promise). *Verify:* agreed note. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **C:MIGRATION** `WEB-REQ.17` Existing site audited: URLs, content, integrations, forms, ranking pages. *Verify:* audit document. ([source](../02-requirements/05-functional-requirements.md))
- [ ] **C:PII** `WEB-REQ.18` Privacy and legal needs identified with Legal before design is final. *Verify:* Legal note. ([source](../02-requirements/05-functional-requirements.md))

> *Optional (`O`) items in `WEB-REQ` (1, non-blocking for go-live):* WEB-REQ.19 — see [`02-requirements/05-functional-requirements.md`](../02-requirements/05-functional-requirements.md).

## 2. Architecture and design (`WEB-ARC`)

*Canonical source:* [`04-architecture/01-architecture-style-and-right-sizing.md`](../04-architecture/01-architecture-style-and-right-sizing.md) — **11** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-ARC.01` Simplest architecture that meets the requirements, with a one-line reason. *Verify:* decision note. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.02` Technology stack chosen with reasons (founders decide defaults). *Verify:* decision note. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.03` Rendering approach chosen (static, server, client, mixed) with SEO and speed effects considered. *Verify:* decision note. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.04` Hosting approach and region chosen and documented. *Verify:* decision note. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.05` Components and responsibilities described; data model reviewed. *Verify:* overview and schema. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.06` Application is stateless, with sessions, files, and jobs kept outside a single server. *Verify:* design review. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.07` Behaviour defined when each third-party service is slow or down. *Verify:* table in design. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.08` Client can maintain the result (skills, platform, documentation). *Verify:* client acknowledgement. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **M** `WEB-ARC.09` Lock-in and export routes noted. *Verify:* decision note. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **C:MULTITENANT** `WEB-ARC.10` Tenant isolation designed for data, files, caches, and logs. *Verify:* design review. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))
- [ ] **C:PUBLICAPI** `WEB-ARC.11` API contract designed before building. *Verify:* contract document. ([source](../04-architecture/01-architecture-style-and-right-sizing.md))

> *Optional (`O`) items in `WEB-ARC` (1, non-blocking for go-live):* WEB-ARC.12 — see [`04-architecture/01-architecture-style-and-right-sizing.md`](../04-architecture/01-architecture-style-and-right-sizing.md).

## 3. Pages, content, and interface (`WEB-UXD`)

*Canonical source:* [`05-design/01-information-architecture-and-flows.md`](../05-design/01-information-architecture-and-flows.md) — **15** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-UXD.01` Sitemap and navigation defined. *Verify:* diagram. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.02` Home page states what the site is, for whom, and why. *Verify:* five-second test with someone new. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **C:CONVERSION** `WEB-UXD.03` Primary call to action visible without scrolling on desktop and mobile. *Verify:* screenshots at agreed sizes. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.05` Custom 404 and error pages. *Verify:* open a missing URL and a forced error. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.06` Thank-you or confirmation page or state after every form, booking, and order. *Verify:* submit each form. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.07` Real, working contact details shown, with a monitored inbox or number. *Verify:* send a test message. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **C:PII** `WEB-UXD.08` Privacy policy and cookie notice present, text from client or Legal. *Verify:* pages open. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **C:ACCOUNTS** `WEB-UXD.09` Terms present when there are accounts, payments, or a shop. *Verify:* page opens. (also C:SHOP, C:PAY) ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **C:SHOP** `WEB-UXD.10` Returns, refund, delivery, and pricing pages. *Verify:* pages open. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **C:PII** `WEB-UXD.11` Business identity details where required (Legal decides). *Verify:* Legal note. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.12` Loading, empty, error, and success states on every main screen. *Verify:* walkthrough. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.13` No placeholder text, dummy images, test data, example emails, or staging links. *Verify:* crawl and search the codebase. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.14` No fake testimonials, reviews, counters, or badges (Legal decides exposure). *Verify:* content review. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.15` No dead links; external links safe. *Verify:* link checker run. ([source](../05-design/01-information-architecture-and-flows.md))
- [ ] **M** `WEB-UXD.16` Support list of browsers and devices agreed. *Verify:* list. ([source](../05-design/01-information-architecture-and-flows.md))

> *Optional (`O`) items in `WEB-UXD` (2, non-blocking for go-live):* WEB-UXD.04, WEB-UXD.17 — see [`05-design/01-information-architecture-and-flows.md`](../05-design/01-information-architecture-and-flows.md).

## 4. Accessibility (`WEB-A11`)

*Canonical source:* [`01-standards/03-accessibility-wcag.md`](../01-standards/03-accessibility-wcag.md) — **14** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-A11.01` Accessibility target agreed (WCAG 2.2 level AA is the usual reference). *Verify:* agreed note. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **C:PII** `WEB-A11.02` Applicable accessibility regulations identified with Legal. *Verify:* Legal note. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.03` Semantic HTML: headings, landmarks, lists, buttons versus links. *Verify:* automated scan plus inspection. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.04` Whole site usable by keyboard with visible focus and no traps. *Verify:* keyboard walkthrough. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.05` Focused element never hidden behind sticky bars or banners. *Verify:* keyboard walkthrough. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.06` Skip link to main content. *Verify:* keyboard test. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.07` Colour contrast meets the target; colour is never the only signal. *Verify:* contrast checker. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.08` Images have meaningful alt text; decorative ones marked. *Verify:* scan and review. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.09` Form fields labelled, errors tied to fields and announced. *Verify:* screen reader on one form. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.10` Single-page apps move focus and update the page title on route change. *Verify:* keyboard and screen reader test. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.11` Touch and click targets large enough; dragging has an alternative. *Verify:* mobile test. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.12` Sign-in does not depend on solving a puzzle or remembering without help. *Verify:* flow review. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **M** `WEB-A11.13` Page language set; reduced-motion respected; zoom and reflow work. *Verify:* browser settings test. ([source](../01-standards/03-accessibility-wcag.md))
- [ ] **C:CMS** `WEB-A11.14` Video and audio have captions or transcripts. *Verify:* media check. ([source](../01-standards/03-accessibility-wcag.md))

> *Optional (`O`) items in `WEB-A11` (2, non-blocking for go-live):* WEB-A11.15, WEB-A11.16 — see [`01-standards/03-accessibility-wcag.md`](../01-standards/03-accessibility-wcag.md).

## 5. Frontend implementation (`WEB-FRN`)

*Canonical source:* [`07-implementation/01-frontend.md`](../07-implementation/01-frontend.md) — **14** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-FRN.01` Works on the agreed browsers and devices. *Verify:* test matrix. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.02` Viewport meta tag and mobile breakpoints in place. *Verify:* device test. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.03` No console errors or failed resources on key pages. *Verify:* browser console run. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.04` Images sized, compressed, responsive, lazy-loaded where fitting, with dimensions set. *Verify:* page speed report. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.05` Fonts load efficiently with a fallback. *Verify:* speed report. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.06` Forms validate for usability, with server checks behind them. *Verify:* bad-input test. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.07` No secrets or internal addresses in client code. *Verify:* search the built bundle. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.08` Public environment variables contain only publishable values. *Verify:* list reviewed. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.09` Third-party scripts listed, justified, and loaded without blocking the page. *Verify:* script inventory. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.10` Static files carry hashed names with long cache lifetimes; HTML does not. *Verify:* response headers. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.11` Source maps not publicly served unless decided. *Verify:* request a map file. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.12` Interface errors caught by error boundaries and reported. *Verify:* force an error. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.13` Favicon set: browser, touch, and manifest sizes. *Verify:* open each file. ([source](../07-implementation/01-frontend.md))
- [ ] **M** `WEB-FRN.14` Double-submit prevented on forms and checkout. *Verify:* click twice test. ([source](../07-implementation/01-frontend.md))

> *Optional (`O`) items in `WEB-FRN` (2, non-blocking for go-live):* WEB-FRN.15, WEB-FRN.16 — see [`07-implementation/01-frontend.md`](../07-implementation/01-frontend.md).

## 6. Discoverability and technical SEO (`WEB-SEO`)

*Canonical source:* [`07-implementation/06-seo-implementation.md`](../07-implementation/06-seo-implementation.md) — **17** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-SEO.01` Staging blocked from search; production confirmed not blocked at release. *Verify:* headers and robots check on both. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.02` Unique title and meta description per page. *Verify:* crawl export. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.03` Main content visible to crawlers without client scripts. *Verify:* inspect rendered and raw HTML. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.04` One main heading and logical heading order. *Verify:* crawl export. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.05` Canonical URLs and one preferred host, HTTPS only. *Verify:* request each variant. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.06` Consistent trailing-slash and case rules; no redirect chains. *Verify:* crawl for chains. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.07` XML sitemap generated, linked in robots.txt, submitted. *Verify:* search console report. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.08` robots.txt reviewed; needed resources not blocked. *Verify:* fetch and test. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.09` Missing pages return 404 or 410, not "soft 404". *Verify:* status codes. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.10` Social share tags and image per page. *Verify:* share preview tool. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.11` Structured data where it fits, validated. *Verify:* rich-result test. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.12` Internal links and breadcrumbs reach pages in a few clicks. *Verify:* crawl depth. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.13` Duplicate content from parameters, filters, and pagination handled. *Verify:* crawl. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:SEO** `WEB-SEO.14` Search console accounts connected and owned by the client. *Verify:* access screenshot. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:MIGRATION** `WEB-SEO.15` Redirect map from every old URL, tested before and after launch. *Verify:* automated URL test. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:MIGRATION** `WEB-SEO.16` Rankings and traffic compared with the old site after launch. *Verify:* report. ([source](../07-implementation/06-seo-implementation.md))
- [ ] **C:MULTILANG** `WEB-SEO.17` Language URLs and hreflang set. *Verify:* validator. ([source](../07-implementation/06-seo-implementation.md))

> *Optional (`O`) items in `WEB-SEO` (1, non-blocking for go-live):* WEB-SEO.18 — see [`07-implementation/06-seo-implementation.md`](../07-implementation/06-seo-implementation.md).

## 7. Backend and APIs (`WEB-BCK`)

*Canonical source:* [`07-implementation/03-backend-and-apis.md`](../07-implementation/03-backend-and-apis.md) — **15** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-BCK.01` Every route and function checks sign-in and permission on the server. *Verify:* call without login and as the wrong user. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.02` All input validated on the server. *Verify:* bad-input tests. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.03` Consistent error format and correct status codes, no internals leaked. *Verify:* force errors. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.04` Lists paginated and bounded. *Verify:* request very large page. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.05` Timeouts on every call to another system. *Verify:* configuration review. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.06` Slow work moved to background jobs. *Verify:* job list. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.07` Configuration from the environment, not hard-coded. *Verify:* search the code. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.08` Health and readiness checks exist and reflect real dependencies. *Verify:* stop the database and observe. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.09` Graceful shutdown: in-flight requests finish before stop. *Verify:* deploy test. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.10` Scheduled jobs cannot overlap or run twice. *Verify:* lock test. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.11` Rate limits on login, forms, search, and expensive endpoints. *Verify:* burst test. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.12` CORS limited to what is needed. *Verify:* cross-origin request test. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **M** `WEB-BCK.13` Uploaded and generated files kept in object storage or equivalent, not on the server disk. *Verify:* redeploy test. ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **C:INTEGRATIONS** `WEB-BCK.14` Incoming webhooks verified by signature and safe to receive twice. *Verify:* replay and forged-request test. *(Playbook `BAPI-ASY.05`: reject invalid webhook signatures with HTTP `400` or `403` per RFC 9110 — never `401`.)* ([source](../07-implementation/03-backend-and-apis.md))
- [ ] **C:PUBLICAPI** `WEB-BCK.15` API documented, versioned, with a change policy. *Verify:* published reference. ([source](../07-implementation/03-backend-and-apis.md))

> *Optional (`O`) items in `WEB-BCK` (1, non-blocking for go-live):* WEB-BCK.16 — see [`07-implementation/03-backend-and-apis.md`](../07-implementation/03-backend-and-apis.md).

## 8. Database and data (`WEB-DBS`)

*Canonical source:* [`08-database/02-schema-and-constraints.md`](../08-database/02-schema-and-constraints.md) — **19** Mandatory/Conditional items (`M` / `C:FLAG`), **0** Optional (`O`).

- [ ] **C:DB** `WEB-DBS.01` Database choice recorded with reason. *Verify:* decision note. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.02` Schema reviewed: keys, constraints, data types. *Verify:* schema review. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.03` Money stored exactly; time stored in UTC. *Verify:* schema check. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.04` Indexes match real queries; slow-query log reviewed. *Verify:* query plan and log. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.05` Multi-step changes use transactions; concurrent edits handled where likely. *Verify:* concurrency test. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.06` Connection pooling and query timeouts set within database limits. *Verify:* configuration and load test. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.07` Migrations versioned; no manual production schema changes. *Verify:* history review. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.08` Each migration has a rollback plan rehearsed on a copy. *Verify:* rehearsal record. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.09` Changes backwards-compatible with the running version (add first, remove later). *Verify:* migration review. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.10` Limited-privilege database user per environment. *Verify:* privilege list. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.11` Database not reachable from the public internet. *Verify:* external connection attempt fails. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.12` Encryption in transit and at rest. *Verify:* provider settings. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.13` Test and demo data synthetic or anonymised. *Verify:* data source review. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.14` Client-owned data exportable. *Verify:* run an export. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:DB** `WEB-DBS.15` Data-migration results verified: counts and sample records match. *Verify:* reconciliation report. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:BAAS** `WEB-DBS.16` Hosted backend access rules (for example row-level security) enforced for every table, bucket, and function. *Verify:* anonymous and wrong-user requests fail. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:BAAS** `WEB-DBS.17` Service and admin keys never in the browser. *Verify:* search bundle and public variables. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:PII** `WEB-DBS.18` Personal fields identified; only needed data collected. *Verify:* data inventory. ([source](../08-database/02-schema-and-constraints.md))
- [ ] **C:MULTITENANT** `WEB-DBS.19` Tenant separation enforced and tested. *Verify:* cross-tenant test. ([source](../08-database/02-schema-and-constraints.md))

## 9. Authentication and access (`WEB-ATH`)

*Canonical source:* [`07-implementation/04-authentication-and-authorization.md`](../07-implementation/04-authentication-and-authorization.md) — **10** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **C:ACCOUNTS** `WEB-ATH.01` Established auth library or provider used. *Verify:* code review. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.02` Passwords hashed with a vetted slow algorithm. *Verify:* code or provider review. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.03` Password rules favour length and screen for known-breached passwords. *Verify:* settings. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.04` Sessions expire and end on logout and password change. *Verify:* session test. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.05` Session credentials not readable by page scripts. *Verify:* storage inspection. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.06` Brute-force protection on sign-in. *Verify:* repeated attempts test. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.07` Reset links single-use, expiring, and non-revealing. *Verify:* flow test. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.08` Roles defined; least privilege. *Verify:* role matrix. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.09` Object-level checks: changing an ID shows another user's data? It must not. *Verify:* tamper test. ([source](../07-implementation/04-authentication-and-authorization.md))
- [ ] **C:ACCOUNTS** `WEB-ATH.10` Admin area separated and protected; default and test accounts removed. *Verify:* account list. ([source](../07-implementation/04-authentication-and-authorization.md))

> *Optional (`O`) items in `WEB-ATH` (2, non-blocking for go-live):* WEB-ATH.11, WEB-ATH.12 — see [`07-implementation/04-authentication-and-authorization.md`](../07-implementation/04-authentication-and-authorization.md).

## 10. Application security (`WEB-SEC`)

*Canonical source:* [`09-security/02-owasp-top-10-review.md`](../09-security/02-owasp-top-10-review.md) — **17** Mandatory/Conditional items (`M` / `C:FLAG`), **4** Optional (`O`).

- [ ] **M** `WEB-SEC.01` Whole site on HTTPS; HTTP redirects; HSTS enabled. *Verify:* header check. *(Reference: OWASP Top 10:2025 edition.)* ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.02` Reviewed against the OWASP Top 10 (2025 edition) with a note per category. *Verify:* review table. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.03` Queries parameterised; no string-built SQL. *Verify:* code search. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.04` Output encoded against cross-site scripting; user HTML sanitised if allowed. *Verify:* injection test. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.05` Security headers set: content security policy where feasible, content-type, framing, referrer. *Verify:* header scan. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.06` Cookies Secure, HttpOnly where possible, with SameSite. *Verify:* cookie inspection. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **C:ACCOUNTS** `WEB-SEC.07` CSRF protection on state-changing requests with cookie sessions. *Verify:* forged-request test. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.08` Server fetches of user-supplied URLs restricted (SSRF). *Verify:* internal-address test. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.09` Redirect targets from input limited to approved destinations. *Verify:* open-redirect test. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.10` File names and paths from users cannot escape their folder. *Verify:* traversal test. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.11` Host header and template inputs not trusted. *Verify:* code review. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.12` Error messages and stack traces hidden. *Verify:* force errors. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.13` Debug mode, test endpoints, default credentials, sample data removed from production. *Verify:* production scan. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.14` Personal data minimised, protected in transit and at rest. *Verify:* data flow review. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **M** `WEB-SEC.15` Basic security testing before launch: authentication, forms, access control, headers. *Verify:* test report. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **C:UPLOADS** `WEB-SEC.16` Uploads limited by type and size, checked server-side, stored privately, never executed. *Verify:* hostile file test. ([source](../09-security/02-owasp-top-10-review.md))
- [ ] **C:AIGEN** `WEB-SEC.17` Builder and platform default settings reviewed for security and privacy. *Verify:* settings review. ([source](../09-security/02-owasp-top-10-review.md))

> *Optional (`O`) items in `WEB-SEC` (4, non-blocking for go-live):* WEB-SEC.18, WEB-SEC.19, WEB-SEC.20, WEB-SEC.21 — see [`09-security/02-owasp-top-10-review.md`](../09-security/02-owasp-top-10-review.md).

## 11. Input validation (`WEB-VAL`)

*Canonical source:* [`07-implementation/02-forms-and-validation.md`](../07-implementation/02-forms-and-validation.md) — **7** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-VAL.01` Every input channel listed: forms, parameters, headers, cookies, uploads, API bodies, webhooks, imports. *Verify:* inventory. ([source](../07-implementation/02-forms-and-validation.md))
- [ ] **M** `WEB-VAL.02` Server-side validation of type, length, format, allowed values, using allow-lists where possible. *Verify:* bad-input tests. ([source](../07-implementation/02-forms-and-validation.md))
- [ ] **M** `WEB-VAL.03` Client checks treated as convenience only. *Verify:* bypass test. ([source](../07-implementation/02-forms-and-validation.md))
- [ ] **M** `WEB-VAL.04` Failure messages clear and free of internals. *Verify:* error review. ([source](../07-implementation/02-forms-and-validation.md))
- [ ] **M** `WEB-VAL.05` Spam and abuse controls on public forms. *Verify:* automated submission test. ([source](../07-implementation/02-forms-and-validation.md))
- [ ] **M** `WEB-VAL.06` User values never inserted into SQL, commands, paths, or markup unescaped. *Verify:* code search. ([source](../07-implementation/02-forms-and-validation.md))
- [ ] **M** `WEB-VAL.07` Forms deliver to a monitored inbox or system. *Verify:* real test submission. ([source](../07-implementation/02-forms-and-validation.md))

> *Optional (`O`) items in `WEB-VAL` (1, non-blocking for go-live):* WEB-VAL.08 — see [`07-implementation/02-forms-and-validation.md`](../07-implementation/02-forms-and-validation.md).

## 12. Errors and resilience (`WEB-ERR`)

*Canonical source:* [`01-standards/07-reliability-and-resilience.md`](../01-standards/07-reliability-and-resilience.md) — **7** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-ERR.01` Errors logged with context and no secrets. *Verify:* log sample. ([source](../01-standards/07-reliability-and-resilience.md))
- [ ] **M** `WEB-ERR.02` Form submissions fail safely; user sees what happened. *Verify:* fault test. ([source](../01-standards/07-reliability-and-resilience.md))
- [ ] **M** `WEB-ERR.03` Defined behaviour when an outside service is down. *Verify:* switch off in staging. ([source](../01-standards/07-reliability-and-resilience.md))
- [ ] **M** `WEB-ERR.04` Retries wait between attempts and stop at a limit. *Verify:* configuration. ([source](../01-standards/07-reliability-and-resilience.md))
- [ ] **M** `WEB-ERR.05` Repeatable operations (payments, webhooks, emails) are safe to repeat. *Verify:* repeat test. ([source](../01-standards/07-reliability-and-resilience.md))
- [ ] **M** `WEB-ERR.06` Background jobs have failure handling and visibility. *Verify:* failed-job test. ([source](../01-standards/07-reliability-and-resilience.md))
- [ ] **M** `WEB-ERR.07` Unexpected conditions handled safely rather than crashing or failing open. *Verify:* fault injection. ([source](../01-standards/07-reliability-and-resilience.md))

> *Optional (`O`) items in `WEB-ERR` (2, non-blocking for go-live):* WEB-ERR.08, WEB-ERR.09 — see [`01-standards/07-reliability-and-resilience.md`](../01-standards/07-reliability-and-resilience.md).

## 13. Integrations, payments, and messaging (`WEB-INT`)

*Canonical source:* [`07-implementation/12-third-party-integrations.md`](../07-implementation/12-third-party-integrations.md) — **16** Mandatory/Conditional items (`M` / `C:FLAG`), **0** Optional (`O`).

- [ ] **C:INTEGRATIONS** `WEB-INT.01` Each service listed with purpose, account owner, cost, limits. *Verify:* register. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:INTEGRATIONS** `WEB-INT.02` Keys stored as secrets, with the narrowest permissions. *Verify:* settings review. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:INTEGRATIONS** `WEB-INT.03` Tested in the provider sandbox; known sandbox-versus-production differences noted. *Verify:* test record. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:INTEGRATIONS** `WEB-INT.04` Rate limits and quotas handled. *Verify:* load test or review. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:INTEGRATIONS** `WEB-INT.05` Terms and data use checked (Legal decides). *Verify:* Legal note. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:INTEGRATIONS** `WEB-INT.06` Exit route and renewal dates recorded. *Verify:* register. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.07` Hosted or tokenised checkout; no card numbers on our servers. *Verify:* network inspection. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.08` Payment status confirmed by provider webhook, not browser redirect. *Verify:* flow test. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.09` Duplicate payments and orders prevented. *Verify:* repeat test. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.10` Failed, cancelled, pending, and refunded payments handled. *Verify:* test scenarios. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.11` Test scenarios run, then live verified with a real low-value transaction. *Verify:* records. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.12` Payment pages have no unneeded third-party scripts. *Verify:* script inventory. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:PAY** `WEB-INT.13` Tax, invoice, and receipt rules identified (Finance and Legal decide). *Verify:* note. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:SHOP** `WEB-INT.14` Catalogue, stock safe from overselling, cart, shipping, order states, admin order tools. *Verify:* order walkthrough. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:EMAIL** `WEB-INT.15` Transactional email via a reputable provider with SPF, DKIM, and DMARC verified. *Verify:* record checker. ([source](../07-implementation/12-third-party-integrations.md))
- [ ] **C:EMAIL** `WEB-INT.16` Bounces handled; unsubscribe and consent where required (Legal decides); no header injection. *Verify:* tests. ([source](../07-implementation/12-third-party-integrations.md))

## 14. Languages, regions, and content (`WEB-I18`)

*Canonical source:* [`07-implementation/14-i18n-and-localization.md`](../07-implementation/14-i18n-and-localization.md) — **10** Mandatory/Conditional items (`M` / `C:FLAG`), **0** Optional (`O`).

- [ ] **C:MULTILANG** `WEB-I18.01` Text kept out of code; layout tolerates longer text. *Verify:* pseudo-translation test. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:MULTILANG** `WEB-I18.02` UTF-8 throughout pages, database, emails. *Verify:* special-character test. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:MULTILANG** `WEB-I18.03` Dates, numbers, currency by locale; time zones handled. *Verify:* locale test. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:MULTILANG** `WEB-I18.04` Currency rounding and conversion rules agreed (Finance decides). *Verify:* note. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:MULTILANG** `WEB-I18.05` Translation workflow and fallback for missing text. *Verify:* process note. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:CMS** `WEB-I18.06` CMS choice recorded; editor roles and permissions defined. *Verify:* role list. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:CMS** `WEB-I18.07` Draft and preview workflow tested; content in the backup plan. *Verify:* test and backup list. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:CMS** `WEB-I18.08` Plugin, theme, and extension list minimal; update policy defined. *Verify:* inventory and policy. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:CMS** `WEB-I18.09` Content migration verified (counts, links, images) and content freeze set. *Verify:* migration report. ([source](../07-implementation/14-i18n-and-localization.md))
- [ ] **C:CMS** `WEB-I18.10` Admin guide and training delivered. *Verify:* guide and session record. ([source](../07-implementation/14-i18n-and-localization.md))

## 15. Infrastructure, domain, DNS, and delivery (`WEB-INF`)

*Canonical source:* [`12-release/02-dns-ssl-and-cutover.md`](../12-release/02-dns-ssl-and-cutover.md) — **16** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-INF.01` Ownership of domain, DNS, hosting, and every account recorded. *Verify:* account register. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.02` Registrar, DNS, hosting, cloud, repository, and analytics consoles all have multi-factor authentication. *Verify:* settings screenshots. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.03` Domain lock and auto-renew on; expiry dates tracked. *Verify:* registrar settings. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.04` DNS records documented; certificate authority restriction record (CAA) set. *Verify:* DNS lookup. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.05` No dangling DNS records pointing at removed services (subdomain takeover). *Verify:* DNS review. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.06` Certificate valid, auto-renewing, with an alert if renewal fails. *Verify:* certificate test and alert test. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.07` Only modern TLS versions and strong settings. *Verify:* TLS scan. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.08` Servers, images, and platform kept patched; patch process defined. *Verify:* patch record. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.09` Database and admin tools in private networks or behind access controls. *Verify:* external scan. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.10` Firewall allows only needed ports. *Verify:* port scan. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.11` Cloud roles follow least privilege; no shared root accounts. *Verify:* role list. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.12` Hosting sized for expected load with known limits, quotas, and costs. *Verify:* capacity note. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **M** `WEB-INF.13` Email-related DNS records correct if the domain sends or receives mail. *Verify:* record checker. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **C:HIGHTRAFFIC** `WEB-INF.14` CDN and caching rules defined, with cache-invalidation steps. *Verify:* header and purge test. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **C:HIGHTRAFFIC** `WEB-INF.15` Bot and denial-of-service protection configured. *Verify:* settings and test. ([source](../12-release/02-dns-ssl-and-cutover.md))
- [ ] **C:MIGRATION** `WEB-INF.16` DNS lifetime lowered before cutover; old host kept until the switch is proven. *Verify:* change record. ([source](../12-release/02-dns-ssl-and-cutover.md))

> *Optional (`O`) items in `WEB-INF` (2, non-blocking for go-live):* WEB-INF.17, WEB-INF.18 — see [`12-release/02-dns-ssl-and-cutover.md`](../12-release/02-dns-ssl-and-cutover.md).

## 16. Supply chain, secrets, and access governance (`WEB-SUP`)

*Canonical source:* [`09-security/09-supply-chain-and-sri.md`](../09-security/09-supply-chain-and-sri.md) — **13** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-SUP.01` Separate development, staging, and production, differing only by configuration. *Verify:* configuration diff. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.02` Secrets in a secret store; none in code, history, tickets, or chat. *Verify:* history scan. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.03` Secret rotation procedure exists and was exercised once. *Verify:* rotation record. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.04` Dependency versions locked; lockfile committed. *Verify:* repository. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.05` Dependencies scanned for known vulnerabilities on every change; fix timelines set per project. *Verify:* scan report. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.06` Packages checked for existence, maintenance, licence, and look-alike names. *Verify:* dependency review. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.07` Build and pipeline actions pinned to exact versions. *Verify:* pipeline file. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.08` Repository branch protection and multi-factor on code hosting accounts. *Verify:* settings. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.09` Individual access for each person; no shared logins. *Verify:* access list. *(Playbook `ENG-Q22`: organization-managed contractor seats + mandatory 2FA + same-day offboarding audit.)* ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.10` Access reviewed on a schedule set per project; leavers' access removed promptly. *Verify:* review record. *(Playbook `ENG-Q22`: revoke organization-managed contractor seats and audit access on the same day of offboarding.)* ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.11` Emergency access defined and logged. *Verify:* procedure. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.12` Register of third-party services with terms, outage plan, and exit route. *Verify:* register. ([source](../09-security/09-supply-chain-and-sri.md))
- [ ] **M** `WEB-SUP.13` Every change reviewed by a second person, or a self-review checklist when alone. *Verify:* review records. ([source](../09-security/09-supply-chain-and-sri.md))

> *Optional (`O`) items in `WEB-SUP` (2, non-blocking for go-live):* WEB-SUP.14, WEB-SUP.15 — see [`09-security/09-supply-chain-and-sri.md`](../09-security/09-supply-chain-and-sri.md).

## 17. Privacy engineering (`WEB-PRV`)

*Canonical source:* [`09-security/10-privacy-and-dsar.md`](../09-security/10-privacy-and-dsar.md) — **12** Mandatory/Conditional items (`M` / `C:FLAG`), **0** Optional (`O`).

- [ ] **C:PII** `WEB-PRV.01` Data inventory: what personal data, where, why, how long. *Verify:* inventory. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.02` Non-essential cookies and trackers load only after consent where required (Legal decides). *Verify:* clean-browser test. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.03` Cookie declaration matches the cookies actually set. *Verify:* cookie scan. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.04` Consent choice recorded and changeable. *Verify:* test. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.05` No personal data sent to analytics or advertising tools unless approved. *Verify:* network inspection. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.06` Logs, error reports, and traces free of personal data. *Verify:* log sample. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.07` Access and deletion requests have a technical procedure that reaches backups' expiry, analytics, and email lists (Legal defines the process). *Verify:* test request. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.08` Retention periods set and automatic clean-up in place (Legal decides periods). *Verify:* job record. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.09` List of outside services that receive personal data, with data location. *Verify:* register. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.10` Privacy notice matches real data use (Legal writes). *Verify:* Legal sign-off. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:PII** `WEB-PRV.11` Breach-notification steps ready (Legal owns the duty). *Verify:* procedure. ([source](../09-security/10-privacy-and-dsar.md))
- [ ] **C:REGULATED** `WEB-PRV.12` Regulated data types and extra controls agreed with Legal before design is final. *Verify:* Legal note. ([source](../09-security/10-privacy-and-dsar.md))

## 18. Performance and capacity (`WEB-PRF`)

*Canonical source:* [`07-implementation/15-performance-optimization.md`](../07-implementation/15-performance-optimization.md) — **10** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-PRF.01` Key pages measured on a mid-range phone over a normal network. *Verify:* page speed report. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.02` Core Web Vitals measured; reference "good" values at the 75th percentile are LCP up to 2500 ms, INP up to 200 ms, CLS up to 0.1 (web.dev; reference, not policy; verify before adoption). *Verify:* field data once available, lab data before. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.03` Images and media compressed, sized, modern formats. *Verify:* speed report. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.04` Text compression and caching headers on. *Verify:* header check. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.05` Render-blocking and third-party scripts reduced. *Verify:* speed report. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.06` Slow queries and calls fixed. *Verify:* query log. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.07` Load test at the agreed expected load and peak, with results recorded and the first bottleneck named. *Verify:* test report. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **M** `WEB-PRF.08` Capacity headroom and scaling limits documented (servers, database connections, queues, third-party quotas). *Verify:* capacity note. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **C:HIGHTRAFFIC** `WEB-PRF.09` Stress or spike test beyond expected peak; behaviour when overloaded is controlled. *Verify:* test report. ([source](../07-implementation/15-performance-optimization.md))
- [ ] **C:SHOP** `WEB-PRF.10` Catalogue and search pages tested with realistic data volume. *Verify:* test report. ([source](../07-implementation/15-performance-optimization.md))

> *Optional (`O`) items in `WEB-PRF` (2, non-blocking for go-live):* WEB-PRF.11, WEB-PRF.12 — see [`07-implementation/15-performance-optimization.md`](../07-implementation/15-performance-optimization.md).

## 19. Observability (`WEB-OBS`)

*Canonical source:* [`13-operations/02-logging-and-error-tracking.md`](../13-operations/02-logging-and-error-tracking.md) — **12** Mandatory/Conditional items (`M` / `C:FLAG`), **3** Optional (`O`).

- [ ] **M** `WEB-OBS.01` Uptime monitoring with alerts that reach a real person. *Verify:* take the site down in staging and see the alert. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.02` Error tracking tagged by release. *Verify:* force an error. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.03` Structured logs with request correlation IDs. *Verify:* trace one request. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.04` Log retention and access limits set. *Verify:* settings. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.05` Metrics for traffic, errors, and response time on key functions. *Verify:* dashboard. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.06` Every alert links to a short runbook. *Verify:* alert list. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.07` Alert recipients and escalation contacts written down. *Verify:* contact list. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.08` Alerts for certificate and domain expiry, disk space, and failed jobs. *Verify:* alert list. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.09` Automated checks of the critical user journeys in production. *Verify:* check results. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **M** `WEB-OBS.10` Defined availability and speed targets, with a way to measure them. *Verify:* measurement report. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **C:INTEGRATIONS** `WEB-OBS.11` Third-party outages and quota alerts monitored. *Verify:* alert list. ([source](../13-operations/02-logging-and-error-tracking.md))
- [ ] **C:ACCOUNTS** `WEB-OBS.12` Security events logged (sign-ins, permission changes, admin actions) with abuse alerts. *Verify:* log sample. ([source](../13-operations/02-logging-and-error-tracking.md))

> *Optional (`O`) items in `WEB-OBS` (3, non-blocking for go-live):* WEB-OBS.13, WEB-OBS.14, WEB-OBS.15 — see [`13-operations/02-logging-and-error-tracking.md`](../13-operations/02-logging-and-error-tracking.md).

## 20. Testing (`WEB-TST`)

*Canonical source:* [`10-testing/01-test-strategy-and-minimum-test-set.md`](../10-testing/01-test-strategy-and-minimum-test-set.md) — **18** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-TST.01` Test plan derived from acceptance criteria and risks. *Verify:* plan. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.02` Critical logic covered by automated unit tests (pricing, permissions, payments, dates). *Verify:* test run. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.03` Component integration tested, including database and outside services. *Verify:* test run. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.04` Critical journeys tested end to end. *Verify:* test run. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.05` Browser, device, and screen-size testing on the agreed list. *Verify:* matrix. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.06` Forms tested with valid, invalid, empty, long, and unexpected input. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.07` Accessibility tests: automated scan plus keyboard walkthrough. *Verify:* reports. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.08` Redirect, 404, and error pages tested. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.09` Security checks run (dependency, secret, header, access-control tests). *Verify:* reports. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.10` Smoke tests defined for use after each deploy. *Verify:* smoke list. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.11` Regression run before each release. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.12` Test data synthetic or anonymised; test environment matches production. *Verify:* data and configuration review. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **M** `WEB-TST.13` Bugs recorded with severity; known issues accepted by the client in writing. *Verify:* issue list. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **C:ACCOUNTS** `WEB-TST.14` Permission tests for each role, including ID tampering. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **C:PAY** `WEB-TST.15` Payment scenarios tested, including repeats and webhook replay. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **C:MULTITENANT** `WEB-TST.16` Cross-tenant tests. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **C:EMAIL** `WEB-TST.17` Email delivery tested in major mail clients and spam folders. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))
- [ ] **C:MIGRATION** `WEB-TST.18` Redirect map and content parity tested against the old site. *Verify:* results. ([source](../10-testing/01-test-strategy-and-minimum-test-set.md))

> *Optional (`O`) items in `WEB-TST` (1, non-blocking for go-live):* WEB-TST.19 — see [`10-testing/01-test-strategy-and-minimum-test-set.md`](../10-testing/01-test-strategy-and-minimum-test-set.md).

## 21. Build, pipeline, and release (`WEB-CIC`)

*Canonical source:* [`06-setup/05-ci-cd-and-previews.md`](../06-setup/05-ci-cd-and-previews.md) — **15** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-CIC.01` Clean checkout builds and runs from the README. *Verify:* someone else follows it. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.02` Pipeline runs build, tests, and scans on every change, and failure blocks release. *Verify:* pipeline configuration and a failing run. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.03` The same built artifact moves from staging to production. *Verify:* build identifiers. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.04` Releases versioned and tagged with change notes. *Verify:* tag and notes. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.05` Release checklist run on staging first. *Verify:* completed checklist. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.06` Backup taken immediately before release. *Verify:* backup record. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.07` Migrations rehearsed on a copy of production data. *Verify:* rehearsal record. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.08` Rollback plan written and rehearsed within the release window. *Verify:* rehearsal record. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.09` Production configuration verified; test keys replaced by live keys. *Verify:* configuration review. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.10` Debug off; indexing allowed; robots.txt correct. *Verify:* production check. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.11` Smoke tests pass on production straight after deploy. *Verify:* results. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.12` Monitoring and alerts live before the launch is announced. *Verify:* alert test. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **M** `WEB-CIC.13` Release approved by a named person on the agency side and the client. *Verify:* approval record. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **C:SEO** `WEB-CIC.14` Sitemap submitted and canonical host verified. *Verify:* search console. ([source](../06-setup/05-ci-cd-and-previews.md))
- [ ] **C:MIGRATION** `WEB-CIC.15` Redirect map live; cutover checked from several locations. *Verify:* test results. ([source](../06-setup/05-ci-cd-and-previews.md))

> *Optional (`O`) items in `WEB-CIC` (1, non-blocking for go-live):* WEB-CIC.16 — see [`06-setup/05-ci-cd-and-previews.md`](../06-setup/05-ci-cd-and-previews.md).

## 22. Backup and disaster recovery (`WEB-BDR`)

*Canonical source:* [`08-database/08-backups-and-restore-drills.md`](../08-database/08-backups-and-restore-drills.md) — **9** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-BDR.01` Recovery targets (acceptable data loss and outage) agreed with the client. *Verify:* agreed note. ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **C:DB** `WEB-BDR.02` Automated database backups, with point-in-time recovery where the targets need it. *Verify:* provider settings. ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **M** `WEB-BDR.03` Backups stored separately from the live system, encrypted, and access-limited. *Verify:* storage settings. ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **M** `WEB-BDR.04` Files and uploaded content included in backups. *Verify:* backup contents. ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **M** `WEB-BDR.05` Restore tested at least once before launch and on a schedule set per project. *Verify:* restore record. *(Schedule and retention cadence remain per-project in the project decisions table.)* ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **M** `WEB-BDR.06` Written steps to rebuild the whole system from scratch, tried once. *Verify:* rebuild record. ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **M** `WEB-BDR.07` Configuration and secrets recoverable without the original developer. *Verify:* recovery test. ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **M** `WEB-BDR.08` Restoring one customer's data without affecting others is possible or documented. *Verify:* procedure (C:MULTITENANT). ([source](../08-database/08-backups-and-restore-drills.md))
- [ ] **C:HIGHTRAFFIC** `WEB-BDR.09` Failure drill: lose a server or zone and observe. *Verify:* drill record. *(Gated on `C:HIGHTRAFFIC` or explicitly contracted SOW scope.)* ([source](../08-database/08-backups-and-restore-drills.md))

> *Optional (`O`) items in `WEB-BDR` (1, non-blocking for go-live):* WEB-BDR.10 — see [`08-database/08-backups-and-restore-drills.md`](../08-database/08-backups-and-restore-drills.md).

## 23. Operations and incidents (`WEB-OPS`)

*Canonical source:* [`13-operations/03-backups-and-incident-response.md`](../13-operations/03-backups-and-incident-response.md) — **9** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-OPS.01` Severity levels and first-response steps written down. *Verify:* document. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.02` Who is alerted, when, and what is covered after launch stated (People, Sales, and Project Delivery decide). *Verify:* agreed note. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.03` Runbooks for outage, bad release, leaked secret, database restore, certificate expiry, and attack. *Verify:* documents. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.04` Client communication route during incidents. *Verify:* template and contact list. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.05` Serious incidents reviewed afterwards with fixes tracked. *Verify:* review records. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.06` Vulnerability handling: reports received, triaged, fixed within the per-project rule. *Verify:* process note. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.07` Budget alerts and quotas on cloud and third-party usage. *Verify:* alert settings. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.08` Renewals tracked: domain, certificate, hosting, plugins, plans. *Verify:* calendar. ([source](../13-operations/03-backups-and-incident-response.md))
- [ ] **M** `WEB-OPS.09` Operations checks that rely on one person identified, with a plan to remove the dependency. *Verify:* list. ([source](../13-operations/03-backups-and-incident-response.md))

> *Optional (`O`) items in `WEB-OPS` (2, non-blocking for go-live):* WEB-OPS.10, WEB-OPS.11 — see [`13-operations/03-backups-and-incident-response.md`](../13-operations/03-backups-and-incident-response.md).

## 24. Launch and first 30 days (`WEB-LCH`)

*Canonical source:* [`12-release/04-launch-and-first-days.md`](../12-release/04-launch-and-first-days.md) — **9** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-LCH.01` Pre-launch gate: every M item and active C item in both parts Done or N/A. *Verify:* completion summary. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **M** `WEB-LCH.02` Launch window chosen with the client informed. *Verify:* message. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **M** `WEB-LCH.03` A named person watches errors, speed, form delivery, and uptime for the first days. *Verify:* rota. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **M** `WEB-LCH.04` 404 logs and error reports reviewed after launch. *Verify:* review notes. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **M** `WEB-LCH.05` Analytics goals and conversion events confirmed recording real data. *Verify:* dashboard. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **M** `WEB-LCH.06` Real transactions or submissions confirmed end to end in production. *Verify:* records. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **M** `WEB-LCH.07` Launch defects triaged within the agreed warranty terms (Project Delivery owns the terms). *Verify:* issue list. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **C:SEO** `WEB-LCH.08` Crawl and indexing reports checked; no important pages excluded. *Verify:* search console. ([source](../12-release/04-launch-and-first-days.md))
- [ ] **C:MIGRATION** `WEB-LCH.09` Rankings and traffic compared with the old site. *Verify:* report. ([source](../12-release/04-launch-and-first-days.md))

> *Optional (`O`) items in `WEB-LCH` (1, non-blocking for go-live):* WEB-LCH.10 — see [`12-release/04-launch-and-first-days.md`](../12-release/04-launch-and-first-days.md).

## 25. Handover and documentation (`WEB-HND`)

*Canonical source:* [`14-handover/01-documentation-pack.md`](../14-handover/01-documentation-pack.md) — **13** Mandatory/Conditional items (`M` / `C:FLAG`), **1** Optional (`O`).

- [ ] **M** `WEB-HND.01` Overview of how the system works: components, data flow, hosting. *Verify:* document. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.02` Setup, run, build, and deploy steps that someone else has followed. *Verify:* trial record. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.03` Configuration reference (names and purpose, never secret values). *Verify:* document. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.04` Accounts and services list with owner, cost, renewal, and where access is held. *Verify:* register. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.05` Credentials transferred by a secure channel and rotated afterwards. *Verify:* rotation record. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.06` Repository access transferred as agreed. *Verify:* access list. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.07` Backup and restore procedure documented. *Verify:* document. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.08` Known issues, limits, and technical debt listed. *Verify:* list. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.09` Key technical decisions recorded. *Verify:* decision notes. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.10` Admin or user guide for the client's routine tasks. *Verify:* guide. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.11` Support included after launch stated (Project Delivery owns the terms). *Verify:* agreed note. ([source](../14-handover/01-documentation-pack.md))
- [ ] **M** `WEB-HND.12` Handover session held and sign-off recorded. *Verify:* sign-off. ([source](../14-handover/01-documentation-pack.md))
- [ ] **C:PUBLICAPI** `WEB-HND.13` API reference. *Verify:* document. ([source](../14-handover/01-documentation-pack.md))

> *Optional (`O`) items in `WEB-HND` (1, non-blocking for go-live):* WEB-HND.14 — see [`14-handover/01-documentation-pack.md`](../14-handover/01-documentation-pack.md).

## 26. Maintenance and closure (`WEB-MNT`)

*Canonical source:* [`15-maintenance-and-closure/02-scheduled-updates-and-patching.md`](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md) — **7** Mandatory/Conditional items (`M` / `C:FLAG`), **2** Optional (`O`).

- [ ] **M** `WEB-MNT.01` Bug-fix intake and severity levels agreed for the support period. *Verify:* agreed note. ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))
- [ ] **M** `WEB-MNT.02` Security and dependency updates on a schedule set per project. *Verify:* schedule and log. ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))
- [ ] **M** `WEB-MNT.03` End-of-life dates tracked for the platform, framework, runtime, and plugins. *Verify:* register. ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))
- [ ] **M** `WEB-MNT.04` Backups and restores re-verified on schedule. *Verify:* records. ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))
- [ ] **M** `WEB-MNT.05` Renewals and certificates tracked. *Verify:* calendar. ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))
- [ ] **M** `WEB-MNT.06` At the end of the engagement: agency access revoked, shared credentials rotated, final backup delivered. *Verify:* revocation record. *(Playbook `OVR-EXT.09`: revoke ONLY agency IAM/repo/VPN access on exit and NEVER unilaterally delete client-owned KMS/encryption keys or cloud assets; any client data/key destruction requires written client authorization and execution by the client's infrastructure owner.)* ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))
- [ ] **C:PII** `WEB-MNT.07` Client data returned or deleted per the agreement, confirmed in writing (Legal decides terms). *Verify:* confirmation. *(Playbook `OVR-EXT.09`: revoke ONLY agency IAM/repo/VPN access on exit and NEVER unilaterally delete client-owned KMS/encryption keys or cloud assets; any client data/key destruction requires written client authorization and execution by the client's infrastructure owner.)* ([source](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md))

> *Optional (`O`) items in `WEB-MNT` (2, non-blocking for go-live):* WEB-MNT.08, WEB-MNT.09 — see [`15-maintenance-and-closure/02-scheduled-updates-and-patching.md`](../15-maintenance-and-closure/02-scheduled-updates-and-patching.md).

## 27. Sites built or generated by AI builders (`WEB-AIG`)

*Canonical source:* [`07-implementation/16-ai-assisted-coding-rules.md`](../07-implementation/16-ai-assisted-coding-rules.md) — **6** Mandatory/Conditional items (`M` / `C:FLAG`), **0** Optional (`O`).

- [ ] **C:AIGEN** `WEB-AIG.01` Generated code reviewed by a person who understands it. *Verify:* review record. ([source](../07-implementation/16-ai-assisted-coding-rules.md))
- [ ] **C:AIGEN** `WEB-AIG.02` Secret, dependency, and static-analysis scans run before launch. *Verify:* reports. ([source](../07-implementation/16-ai-assisted-coding-rules.md))
- [ ] **C:AIGEN** `WEB-AIG.03` Database rules, storage permissions, and route protection tested from outside. *Verify:* anonymous requests fail. ([source](../07-implementation/16-ai-assisted-coding-rules.md))
- [ ] **C:AIGEN** `WEB-AIG.04` Code and content export confirmed; lock-in noted. *Verify:* export test. ([source](../07-implementation/16-ai-assisted-coding-rules.md))
- [ ] **C:AIGEN** `WEB-AIG.05` Placeholder and sample content removed. *Verify:* crawl. ([source](../07-implementation/16-ai-assisted-coding-rules.md))
- [ ] **C:AIGEN** `WEB-AIG.06` Packages suggested by the tool exist and are the intended ones. *Verify:* dependency review. *(Playbook `CORE-AID.02` anti-slopsquatting: verify every AI-suggested package exists in the official registry with legitimate maintainers before installing.)* ([source](../07-implementation/16-ai-assisted-coding-rules.md))

## 28. AI features on the site (`WEB-AIF`)

*Canonical source:* [`07-implementation/17-ai-features.md`](../07-implementation/17-ai-features.md) — **8** Mandatory/Conditional items (`M` / `C:FLAG`), **0** Optional (`O`).

- [ ] **C:AI** `WEB-AIF.01` Provider terms, data use, and location reviewed (Legal decides). *Verify:* Legal note. ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.02` Keys server-side only; cost and rate caps set. *Verify:* settings. ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.03` User and retrieved content treated as untrusted; tools limited to least privilege. *Verify:* injection test. ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.04` Output escaped before display and never trusted for security decisions. *Verify:* code review. ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.05` Behaviour defined when the model is wrong, slow, or unavailable. *Verify:* fault test. ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.06` Quality measured on real questions; users told it is an AI. *Verify:* results and screen. ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.07` Each tenant's data isolated in prompts, retrieval, and caches. *Verify:* cross-tenant test (C:MULTITENANT). ([source](../07-implementation/17-ai-features.md))
- [ ] **C:AI** `WEB-AIF.08` Remaining checks completed in `ai-agents-development-checklist.md`. Reference the agency OS `ai-applications-and-agents.md` checklist (`wtfear/playbook`, `02-service-specialties/ai-applications-and-agents.md`) for full agent/RAG evaluation gates. *Verify:* evaluation suite and `ai-applications-and-agents.md` gate review recorded. ([source](../07-implementation/17-ai-features.md))

---

## Verification Methods (candidate examples, not defaults)

| Need | Candidate examples (not defaults) |
| :--- | :--- |
| Speed and Core Web Vitals | Lighthouse, PageSpeed Insights, browser developer tools |
| Accessibility scans | axe, WAVE; manual keyboard and screen reader checks |
| Header and TLS checks | curl, securityheaders-style scanners, SSL Labs |
| Cookie and consent check | A clean browser profile and the network panel |
| Search and indexing | Search Console, a site crawler, rich-result test, W3C validators |
| Dependencies and secrets | npm audit, OSV-Scanner, pip-audit, gitleaks, trufflehog |
| Application security | OWASP ZAP, manual tampering with IDs and parameters |
| Load tests | k6, Locust |
| Email authentication | A DMARC and DKIM record checker, mail-tester style tools |
| DNS | dig, nslookup, DNS lookup sites |
| Link checks | A crawler or link-checker tool |
