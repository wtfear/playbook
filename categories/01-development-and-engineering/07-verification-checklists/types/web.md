---
title: "Type Checklist: Web Applications and Websites (WEB)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "../../02-service-specialties/web-applications-and-websites.md"
  - "../../02-service-specialties/low-code-and-cms-platforms.md"
  - "../../04-engineering-standards/ux-ui-and-accessibility.md"
  - "../../04-engineering-standards/technical-seo-and-web-discoverability.md"
  - "../../04-engineering-standards/performance-and-capacity.md"
---

# Type Checklist: Web Applications and Websites (`WEB`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** The project delivers a website, web portal, storefront, or web application. Assemble alongside [`../core.md`](../core.md) and any applicable [`../modules/`](../README.md#4-flag-registry-global-non-colliding) (`MOD-API`, `MOD-DB`, `MOD-AUTH`, `MOD-INT`, `MOD-PAY`, `MOD-MSG`, `MOD-UPL`, `MOD-MTN`, `MOD-AI`, `MOD-I18N`).

### Type Profile Flags
- [ ] **CMS** - client edits content through a CMS (`WEB-CMS`)
- [ ] **SEO** - search visibility matters on public pages (`WEB-SEO`)
- [ ] **PII** - collects or stores personal data, including analytics identifiers (`WEB-ANL`, `WEB-UX`)
- [ ] **MIGRATION** - replaces or migrates an existing live site (`WEB-SEO`)
- [ ] **MULTILANG** - several languages, regions, or currencies (`WEB-SEO`, plus `MOD-I18N`)
- [ ] **SHOP** - sells products (`WEB-PRF` catalogue load check, plus `MOD-PAY`)

---

## 1. UX, UI and Accessibility (`WEB-UX`)

Verifies navigation structure, responsive user flows, browser/device support, error/empty states, and WCAG 2.2 Level AA accessibility fundamentals. Prevents unusable mobile layouts, keyboard traps, and accessibility compliance failures.

**Source playbooks:** [`ux-ui-and-accessibility.md`](../../04-engineering-standards/ux-ui-and-accessibility.md) (Sec 2), [`web-applications-and-websites.md`](../../02-service-specialties/web-applications-and-websites.md) (Sec 2–3), [`04-experience-and-solution-design.md`](../../03-delivery-lifecycle/04-experience-and-solution-design.md) (Sec 2).

- [ ] **M** `WEB-UX.01` Sitemap or navigation structure defined
- [ ] **M** `WEB-UX.02` Key user flows designed (for example contact, sign-up, checkout)
- [ ] **M** `WEB-UX.03` Responsive layouts designed for the agreed screen sizes
- [ ] **M** `WEB-UX.04` Browser and device support list agreed
- [ ] **M** `WEB-UX.05` Empty, loading, error, and success states designed
- [ ] **M** `WEB-UX.06` Custom 404 and error pages designed
- [ ] **M** `WEB-UX.07` Accessibility target agreed with the client (WCAG 2.2 level AA is the usual reference)
- [ ] **M** `WEB-UX.08` Semantic HTML used (headings, landmarks, lists, buttons versus links)
- [ ] **M** `WEB-UX.09` Everything usable by keyboard, with visible focus
- [ ] **M** `WEB-UX.10` Text and interface colour contrast checked
- [ ] **M** `WEB-UX.11` Images have meaningful alt text; decorative images are marked as such
- [ ] **M** `WEB-UX.12` Form fields have labels, clear instructions, and understandable error messages
- [ ] **M** `WEB-UX.13` Content readable when zoomed and on small screens; touch targets large enough
- [ ] **M** `WEB-UX.14` Motion respects the reduced-motion setting; nothing flashes
- [ ] **C:PII** `WEB-UX.15` Privacy notice, terms, and cookie notice pages present, with text supplied by the client or Legal
- [ ] **O** `WEB-UX.16` Style guide or design system (colours, type, components)
- [ ] **O** `WEB-UX.17` Manual screen reader check of the main flows
- [ ] **O** `WEB-UX.18` Dark mode
- [ ] **O** `WEB-UX.19` Usability test with real users

---

## 2. Frontend Implementation (`WEB-FE`)

Verifies cross-browser execution, zero console/asset errors, media sizing/layout stability, font loading, client+server form validation, secret hygiene in client bundles, third-party script discipline, metadata, and link integrity. Prevents broken Safari layouts, layout jumps, and leaked keys in browser JS.

**Source playbooks:** [`web-applications-and-websites.md`](../../02-service-specialties/web-applications-and-websites.md) (Sec 2 & 4), [`validation-across-lifecycle.md`](../../04-engineering-standards/validation-across-lifecycle.md) (Sec 2), [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 3).

- [ ] **M** `WEB-FE.01` Works on the agreed browsers and devices
- [ ] **M** `WEB-FE.02` No console errors or broken resources on key pages
- [ ] **M** `WEB-FE.03` Images sized, compressed, and lazy-loaded where needed, with explicit dimensions set to avoid layout jumps
- [ ] **M** `WEB-FE.04` Fonts loaded efficiently, with a fallback
- [ ] **M** `WEB-FE.05` Forms validate input for usability, with server-side validation behind them
- [ ] **M** `WEB-FE.06` No secrets, private keys, or internal URLs in client-side code
- [ ] **M** `WEB-FE.07` Third-party scripts listed, justified, and loaded without blocking the page
- [ ] **M** `WEB-FE.08` Page metadata, favicon, and social-share images set
- [ ] **M** `WEB-FE.09` Links, buttons, and navigation tested; no dead links
- [ ] **O** `WEB-FE.10` Bundle size reviewed and unused libraries removed
- [ ] **O** `WEB-FE.11` Print styles
- [ ] **O** `WEB-FE.12` Installable app behaviour (PWA) or offline support
- [ ] **O** `WEB-FE.13` Error reporting from the browser

---

## 3. CMS and Content (`WEB-CMS`)

Verifies CMS selection rationale, content modeling, editor role boundaries, preview workflows, plugin hygiene, update ownership, content migration/freeze, backups, and editor training. Prevents client editors breaking layouts, unmaintained plugin exploits, and launch-week content overwrites.

**Source playbooks:** [`low-code-and-cms-platforms.md`](../../02-service-specialties/low-code-and-cms-platforms.md) (Sec 2–5, Sec 7).

- [ ] **C:CMS** `WEB-CMS.01` CMS or platform choice recorded with reasons, and lock-in considered
- [ ] **C:CMS** `WEB-CMS.02` Content model matches how the client works
- [ ] **C:CMS** `WEB-CMS.03` Editor roles and permissions defined: what editors can and cannot change
- [ ] **C:CMS** `WEB-CMS.04` Draft and preview workflow tested
- [ ] **C:CMS** `WEB-CMS.05` Media upload sizes and image handling controlled
- [ ] **C:CMS** `WEB-CMS.06` Plugin, theme, and extension list kept minimal; each source trusted
- [ ] **C:CMS** `WEB-CMS.07` Update policy for CMS core and plugins defined (who updates, how often)
- [ ] **C:CMS** `WEB-CMS.08` Content migration planned and verified (counts, links, images)
- [ ] **C:CMS** `WEB-CMS.09` Content freeze period set before launch
- [ ] **C:CMS** `WEB-CMS.10` Content included in the backup plan
- [ ] **C:CMS** `WEB-CMS.11` Admin guide and training delivered at handover
- [ ] **O** `WEB-CMS.12` Staging environment for CMS changes
- [ ] **O** `WEB-CMS.13` Content review and approval workflow

---

## 4. Technical SEO (`WEB-SEO`)

Development owns the technical foundation only; keywords, content strategy, and backlinks belong to Marketing. Verifies crawlability, rendering, sitemaps, `robots.txt`, canonicals, HTTP status codes, structured data, search console ownership, and migration redirects. Prevents accidental de-indexing (`Disallow: /`) and lost search rankings on launch.

**Source playbooks:** [`technical-seo-and-web-discoverability.md`](../../04-engineering-standards/technical-seo-and-web-discoverability.md) (Sec 1–5, Sec 7), [`rn-01-google-search-central-technical-seo.md`](../../../../research/rn-01-google-search-central-technical-seo.md).

- [ ] **M** `WEB-SEO.01` Staging and test sites blocked from search engines (login or noindex), and production confirmed not blocked at release - [criteria](../criteria/web-seo.md#web-seo01)
- [ ] **C:SEO** `WEB-SEO.02` Important content visible to crawlers (server-rendered or pre-rendered), not only after client-side JavaScript runs - [criteria](../criteria/web-seo.md#web-seo02)
- [ ] **C:SEO** `WEB-SEO.03` Unique, descriptive title and meta description on each page - [criteria](../criteria/web-seo.md#web-seo03)
- [ ] **C:SEO** `WEB-SEO.04` One main heading per page and a logical heading order - [criteria](../criteria/web-seo.md#web-seo04)
- [ ] **C:SEO** `WEB-SEO.05` Clean, stable URLs; one canonical version of each page; one preferred host (www or non-www, HTTPS) - [criteria](../criteria/web-seo.md#web-seo05)
- [ ] **C:SEO** `WEB-SEO.06` XML sitemap generated, listed in robots.txt, and submitted to search consoles - [criteria](../criteria/web-seo.md#web-seo06)
- [ ] **C:SEO** `WEB-SEO.07` robots.txt reviewed and not blocking needed resources - [criteria](../criteria/web-seo.md#web-seo07)
- [ ] **C:SEO** `WEB-SEO.08` Correct 404 or 410 status for missing pages (no "soft 404" pages) - [criteria](../criteria/web-seo.md#web-seo08)
- [ ] **C:SEO** `WEB-SEO.09` Image alt text and descriptive file names - [criteria](../criteria/web-seo.md#web-seo09)
- [ ] **C:SEO** `WEB-SEO.10` Mobile-friendly layout and acceptable Core Web Vitals (see `WEB-PRF`) - [criteria](../criteria/web-seo.md#web-seo10)
- [ ] **C:SEO** `WEB-SEO.11` Social share tags (Open Graph, Twitter cards) - [criteria](../criteria/web-seo.md#web-seo11)
- [ ] **C:SEO** `WEB-SEO.12` Structured data where it fits (local business, product, article, FAQ), validated - [criteria](../criteria/web-seo.md#web-seo12)
- [ ] **C:SEO** `WEB-SEO.13` Internal links and breadcrumbs make pages reachable within a few clicks - [criteria](../criteria/web-seo.md#web-seo13)
- [ ] **C:SEO** `WEB-SEO.14` Duplicate content from URL parameters, filters, and pagination handled - [criteria](../criteria/web-seo.md#web-seo14)
- [ ] **C:SEO** `WEB-SEO.15` Search console accounts connected and owned by the client - [criteria](../criteria/web-seo.md#web-seo15)
- [ ] **C:SEO** `WEB-SEO.16` Sitemap submitted and canonical host verified at release - [criteria](../criteria/web-seo.md#web-seo16)
- [ ] **C:MIGRATION** `WEB-SEO.17` 301 redirect map from every old URL to its new equivalent, tested before and after launch - [criteria](../criteria/web-seo.md#web-seo17)
- [ ] **C:MIGRATION** `WEB-SEO.18` High-traffic and ranking pages preserved or redirected; rankings and traffic monitored after launch - [criteria](../criteria/web-seo.md#web-seo18)
- [ ] **C:MULTILANG** `WEB-SEO.19` Language URL structure and hreflang set - [criteria](../criteria/web-seo.md#web-seo19)
- [ ] **O** `WEB-SEO.20` Local SEO data consistent (name, address, phone), coordinated with Marketing - [criteria](../criteria/web-seo.md#web-seo20)
- [ ] **O** `WEB-SEO.21` Rich-result testing - [criteria](../criteria/web-seo.md#web-seo21)
- [ ] **O** `WEB-SEO.22` Ongoing indexing and crawl-error monitoring - [criteria](../criteria/web-seo.md#web-seo22)

---

## 5. Analytics, Tracking and Privacy Implementation (`WEB-ANL`)

Verifies analytics ownership, third-party tag inventory, conversion verification, and Legal-compliant consent gating and PII exclusion. Prevents unconsented ad-pixel execution and accidental PII leakage to analytics vendors.

**Source playbooks:** [`web-applications-and-websites.md`](../../02-service-specialties/web-applications-and-websites.md) (Sec 2 & 4), [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 4), [`coverage-gap-register.md`](../../coverage-gap-register.md) (GAP-14).

- [ ] **M** `WEB-ANL.01` Analytics approach agreed: what to measure and who owns the account
- [ ] **M** `WEB-ANL.02` Third-party tags inventoried: what loads, why, and who owns it
- [ ] **M** `WEB-ANL.03` Tracking events and conversions defined, and verified working after launch
- [ ] **C:PII** `WEB-ANL.04` Non-essential cookies and trackers load only after consent where the law requires it (Legal decides; Development implements)
- [ ] **C:PII** `WEB-ANL.05` Consent banner records the visitor's choice and lets them change it
- [ ] **C:PII** `WEB-ANL.06` No personal data (emails, names, IDs) sent to analytics or ad tools unless approved
- [ ] **C:PII** `WEB-ANL.07` Privacy notice matches the data actually collected and the tools actually used (Legal writes it)
- [ ] **C:PII** `WEB-ANL.08` Technical process exists for access and deletion requests (Legal defines the process)
- [ ] **O** `WEB-ANL.09` Tag manager for client-controlled tags, with role-restricted publish access
- [ ] **O** `WEB-ANL.10` Server-side or privacy-friendly analytics
- [ ] **O** `WEB-ANL.11` Client dashboard with the agreed metrics

---

## 6. Performance (`WEB-PRF`)

Verifies mobile page performance, Core Web Vitals against agreed targets, media compression, caching/compression headers, render-blocking script reduction, and slow query/API elimination. Prevents slow mobile conversion drops and SEO ranking penalties.

**Source playbooks:** [`performance-and-capacity.md`](../../04-engineering-standards/performance-and-capacity.md) (Sec 2–5), [`web-applications-and-websites.md`](../../02-service-specialties/web-applications-and-websites.md) (Sec 2).

- [ ] **M** `WEB-PRF.01` Key pages measured on a mid-range mobile device over a normal network
- [ ] **M** `WEB-PRF.02` Core Web Vitals (loading, interactivity, visual stability) measured, with targets agreed with the client
- [ ] **M** `WEB-PRF.03` Images and video compressed and correctly sized, using modern formats where supported
- [ ] **M** `WEB-PRF.04` Text compression and caching headers enabled
- [ ] **M** `WEB-PRF.05` Render-blocking resources and heavy third-party scripts reduced
- [ ] **M** `WEB-PRF.06` Slow database queries and API calls found and fixed
- [ ] **C:SHOP** `WEB-PRF.07` Catalogue and search pages tested with realistic data volume
- [ ] **O** `WEB-PRF.08` CDN for static assets
- [ ] **O** `WEB-PRF.09` Performance budget enforced in the build pipeline
- [ ] **O** `WEB-PRF.10` Load test for expected peak traffic (campaign launch, sale)
- [ ] **O** `WEB-PRF.11` Real-user performance monitoring
