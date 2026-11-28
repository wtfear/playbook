---
title: "Web Development Checklist (Superseded)"
document_type: checklist
category: 01-development-and-engineering
status: superseded
owner: null
last_reviewed: null
related_documents:
  - "./07-verification-checklists/README.md"
  - "./07-verification-checklists/migration-from-web-v0.md"
---

# Web Development Checklist

> [!WARNING]
> **SUPERSEDED BY THE LAYERED CHECKLIST SYSTEM:** This monolithic checklist has been superseded by the three-layer verification checklist system in [`07-verification-checklists/`](./07-verification-checklists/README.md) (`core.md` + `modules/` + `types/web.md`). Retained for migration traceability only (see [`07-verification-checklists/migration-from-web-v0.md`](./07-verification-checklists/migration-from-web-v0.md)).

> **Status: PROPOSED DRAFT.** The Mandatory / Conditional / Optional assignments below are proposals for the founders to review. Nothing here is approved company policy until it is marked approved.

**Purpose.** Verify that a web project (website, e-commerce store, web app) has covered every technical area before it is called complete. This checklist verifies coverage. It does not explain how to do each item; the standards and playbooks do that.

**Background criteria:** [`web-development-checklist-criteria/`](./web-development-checklist-criteria/README.md) � why each item is required, objective verification conditions, authoritative references, and per-project decisions.

## 0. How to use this checklist

1. Copy this file into the project (do not tick the master copy).
2. Complete the **project profile** below. It switches the conditional items on or off.
3. Work through the sections. Tick an item only when you can point to evidence (a link, screenshot, test result, or document).
4. If an item does not apply, do not leave it blank. Write `N/A` and a one-line reason next to it.
5. At the end, fill in the completion summary.

### Item tags

| Tag | Meaning |
|---|---|
| **M** | Mandatory. Must be Done, or marked N/A with a reason. |
| **C:FLAG** | Conditional. Mandatory when that flag is ticked in the project profile; otherwise skip it. |
| **O** | Optional or recommended. Do it when the project warrants it. Skipping needs no justification. |

Where another part of the agency decides the rule (Legal, Finance, Sales, Project Delivery, People, Marketing), the item says so. Development ticks the technical side only.

### Project profile (tick every flag that applies)

- [ ] **SHOP** - sells products (catalogue, cart, orders)
- [ ] **PAY** - takes online payments
- [ ] **ACCOUNTS** - user accounts or any login, including an admin login
- [ ] **DB** - has its own database
- [ ] **CMS** - the client edits content through a CMS
- [ ] **UPLOADS** - users or admins upload files
- [ ] **PII** - collects or stores personal data (forms, accounts, orders, analytics identifiers)
- [ ] **SEO** - search visibility matters (public site)
- [ ] **MIGRATION** - replaces or migrates an existing live site
- [ ] **MULTILANG** - several languages, regions, or currencies
- [ ] **INTEGRATIONS** - uses third-party APIs or services beyond basic analytics
- [ ] **EMAIL** - sends email, SMS, or WhatsApp messages
- [ ] **MULTITENANT** - serves several customers or organisations from one system
- [ ] **PUBLICAPI** - exposes an API to others (mobile app, partners)
- [ ] **AI** - has AI features (chatbot, RAG, agents)

### Typical profiles (a starting point, not a rule)

| Project type | Flags that usually apply |
|---|---|
| Brochure or marketing site | SEO, PII (contact form), EMAIL; often CMS; MIGRATION for a redesign |
| E-commerce store | SHOP, PAY, ACCOUNTS, DB, PII, SEO, EMAIL, INTEGRATIONS; often CMS, UPLOADS |
| Web app or SaaS | ACCOUNTS, DB, PII, EMAIL, INTEGRATIONS; often MULTITENANT, PUBLICAPI, UPLOADS, PAY |
| AI-enabled web app | The web app flags plus AI |

Three kinds of validation appear in this checklist: validating requirements early (Section 1), validating input in code (Section 10), and validating the finished product with the client (Section 23).

---

## 1. Requirements and scope

- [ ] **M** `W01.01` Business goal and success measures written in plain language
- [ ] **M** `W01.02` Users and roles identified, with their main journeys
- [ ] **M** `W01.03` Scope written as in-scope and out-of-scope lists, agreed with the client
- [ ] **M** `W01.04` Functional requirements listed as individual, testable items
- [ ] **M** `W01.05` Non-functional requirements stated: performance, security, accessibility, browser and device support, availability, SEO, languages
- [ ] **M** `W01.06` Acceptance criteria written for each major feature
- [ ] **M** `W01.07` Data to be collected or stored listed, with its sensitivity (personal, financial, confidential)
- [ ] **M** `W01.08` Third-party services and integrations the project needs listed
- [ ] **M** `W01.09` Content inventory: what content exists, who supplies it, and by when
- [ ] **M** `W01.10` Client-side dependencies listed (assets, access, approvals, content) with dates
- [ ] **M** `W01.11` Constraints recorded: budget, deadline, existing systems, hosting rules, brand rules
- [ ] **M** `W01.12` Assumptions written down and confirmed with the client; unconfirmed ones logged as risks
- [ ] **M** `W01.13` Priorities set (must / should / could) so cuts can be made when time runs short
- [ ] **M** `W01.14` Requirements reviewed with the client before the build, using wireframes or a prototype where helpful (early validation)
- [ ] **M** `W01.15` Change handling agreed: how new requests are recorded and who decides (Project Delivery owns the process)
- [ ] **M** `W01.16` "Definition of done" agreed for the project
- [ ] **C:MIGRATION** `W01.17` Existing site audited: URLs, content, integrations, traffic, ranking pages, forms, and what must be preserved
- [ ] **C:PII** `W01.18` Privacy and legal needs identified early; Legal decides the rules (consent, retention, cross-border data)
- [ ] **O** `W01.19` Each requirement traceable to the test that proves it
- [ ] **O** `W01.20` Competitor or reference sites reviewed for expected features
- [ ] **O** `W01.21` Success measures have a baseline (current traffic, conversion, load time) to compare against

## 2. Feasibility, estimation and planning inputs

- [ ] **M** `W02.01` Technical risks and unknowns listed
- [ ] **M** `W02.02` Uncertain parts proven with a small spike or prototype before committing
- [ ] **M** `W02.03` Effort estimated as a range with stated assumptions, not a single number
- [ ] **M** `W02.04` Third-party limits checked: API quotas, rate limits, plan restrictions, pricing
- [ ] **M** `W02.05` Skills needed identified and gaps named (People and Operations handle staffing)
- [ ] **M** `W02.06` Running costs of infrastructure and services estimated and passed to Finance and Sales
- [ ] **M** `W02.07` Work split into milestones with technical dependencies visible
- [ ] **O** `W02.08` Build-vs-buy compared for large components (CMS, auth, search, payments)
- [ ] **O** `W02.09` Estimate compared with actuals from a similar past project

## 3. Architecture and system design

- [ ] **M** `W03.01` Architecture is the simplest one that meets the requirements, with a one-line reason (right-sized)
- [ ] **M** `W03.02` Technology stack chosen and the reasons recorded in a decision note
- [ ] **M** `W03.03` Rendering approach chosen (static, server-rendered, client-rendered, or mixed), with SEO and performance effects considered
- [ ] **M** `W03.04` Hosting approach chosen and documented
- [ ] **M** `W03.05` Major components and their responsibilities described
- [ ] **M** `W03.06` Data model drafted and reviewed against the requirements
- [ ] **M** `W03.07` Authentication and authorization approach decided, if any
- [ ] **M** `W03.08` Third-party boundaries defined: what happens when each service is slow or down
- [ ] **M** `W03.09` Environments planned (development, staging, production)
- [ ] **M** `W03.10` The client's ability to maintain the result considered (skills, platform popularity, documentation)
- [ ] **M** `W03.11` Vendor lock-in and data export routes noted
- [ ] **C:PUBLICAPI** `W03.12` API style and contract designed before building
- [ ] **C:MULTITENANT** `W03.13` Tenant isolation designed (data, files, caches, logs)
- [ ] **O** `W03.14` Simple architecture diagram
- [ ] **O** `W03.15` Lightweight design review by a second person before the build
- [ ] **O** `W03.16` Reuse of an existing reference architecture or starter project
- [ ] **O** `W03.17` Expected growth noted, with the point where the design would need to change

## 4. UX, UI and accessibility

- [ ] **M** `W04.01` Sitemap or navigation structure defined
- [ ] **M** `W04.02` Key user flows designed (for example contact, sign-up, checkout)
- [ ] **M** `W04.03` Responsive layouts designed for the agreed screen sizes
- [ ] **M** `W04.04` Browser and device support list agreed
- [ ] **M** `W04.05` Empty, loading, error, and success states designed
- [ ] **M** `W04.06` Custom 404 and error pages designed
- [ ] **M** `W04.07` Accessibility target agreed with the client (WCAG 2.2 level AA is the usual reference)
- [ ] **M** `W04.08` Semantic HTML used (headings, landmarks, lists, buttons versus links)
- [ ] **M** `W04.09` Everything usable by keyboard, with visible focus
- [ ] **M** `W04.10` Text and interface colour contrast checked
- [ ] **M** `W04.11` Images have meaningful alt text; decorative images are marked as such
- [ ] **M** `W04.12` Form fields have labels, clear instructions, and understandable error messages
- [ ] **M** `W04.13` Content readable when zoomed and on small screens; touch targets large enough
- [ ] **M** `W04.14` Motion respects the reduced-motion setting; nothing flashes
- [ ] **C:PII** `W04.15` Privacy notice, terms, and cookie notice pages present, with text supplied by the client or Legal
- [ ] **O** `W04.16` Style guide or design system (colours, type, components)
- [ ] **O** `W04.17` Manual screen reader check of the main flows
- [ ] **O** `W04.18` Dark mode
- [ ] **O** `W04.19` Usability test with real users

## 5. Frontend implementation

- [ ] **M** `W05.01` Works on the agreed browsers and devices
- [ ] **M** `W05.02` No console errors or broken resources on key pages
- [ ] **M** `W05.03` Images sized, compressed, and lazy-loaded where appropriate, with dimensions set to avoid layout jumps
- [ ] **M** `W05.04` Fonts loaded efficiently, with a fallback
- [ ] **M** `W05.05` Forms validate input for usability, with server-side validation behind them
- [ ] **M** `W05.06` No secrets, private keys, or internal URLs in client-side code
- [ ] **M** `W05.07` Third-party scripts listed, justified, and loaded without blocking the page
- [ ] **M** `W05.08` Page metadata, favicon, and social-share images set
- [ ] **M** `W05.09` Links, buttons, and navigation tested; no dead links
- [ ] **O** `W05.10` Bundle size reviewed and unused libraries removed
- [ ] **O** `W05.11` Print styles
- [ ] **O** `W05.12` Installable app behaviour (PWA) or offline support
- [ ] **O** `W05.13` Error reporting from the browser

## 6. Backend and APIs

- [ ] **M** `W06.01` Every endpoint checks authorization on the server, never relying on the front end
- [ ] **M** `W06.02` All input validated on the server (type, length, format, range)
- [ ] **M** `W06.03` Consistent error responses with correct HTTP status codes, without leaking internals
- [ ] **M** `W06.04` Lists paginated and results limited, so one request cannot return everything
- [ ] **M** `W06.05` Outbound calls to other services have timeouts
- [ ] **M** `W06.06` Slow work (emails, reports, image processing) moved to background jobs
- [ ] **M** `W06.07` Configuration comes from the environment, not hard-coded values
- [ ] **M** `W06.08` Health-check endpoint or equivalent for monitoring
- [ ] **M** `W06.09` Logs include request context and never include passwords, tokens, or full personal data
- [ ] **M** `W06.10` Rate limits on sensitive or expensive endpoints (login, forms, search, APIs)
- [ ] **M** `W06.11` CORS configured to the minimum needed
- [ ] **C:PUBLICAPI** `W06.12` API documented: endpoints, inputs, outputs, errors, authentication
- [ ] **C:PUBLICAPI** `W06.13` Versioning approach decided so changes do not break consumers
- [ ] **C:INTEGRATIONS** `W06.14` Incoming webhooks verified (signature check) and safe to receive twice
- [ ] **O** `W06.15` OpenAPI description kept in the repository
- [ ] **O** `W06.16` Caching strategy for expensive reads
- [ ] **O** `W06.17` Graceful shutdown and zero-downtime restarts

## 7. Database and data

- [ ] **C:DB** `W07.01` Database choice recorded with the reason (relational, document, vector, and so on)
- [ ] **C:DB** `W07.02` Schema reviewed: keys, relationships, constraints (required, unique, foreign keys), sensible data types
- [ ] **C:DB** `W07.03` Money stored precisely (integer minor units or decimal types, never floating point)
- [ ] **C:DB** `W07.04` Timestamps stored in UTC; time zones handled at display
- [ ] **C:DB** `W07.05` Indexes added for real query patterns; slow queries checked, including repeated-query (N+1) problems
- [ ] **C:DB** `W07.06` Multi-step changes wrapped in transactions
- [ ] **C:DB** `W07.07` Migrations versioned in the repository; no manual changes to the production schema
- [ ] **C:DB** `W07.08` Each migration has a rollback plan, rehearsed on a copy before production
- [ ] **C:DB** `W07.09` Application uses a limited-privilege database user, with separate credentials per environment
- [ ] **C:DB** `W07.10` Database not reachable from the public internet
- [ ] **C:DB** `W07.11` Automated backups on, and a restore tested at least once before launch
- [ ] **C:DB** `W07.12` Test and demo data is synthetic or anonymised, never copied from real customers
- [ ] **C:DB** `W07.13` Client-owned data can be exported in a usable format
- [ ] **C:PII** `W07.14` Personal and sensitive fields identified; only necessary data collected
- [ ] **C:PII** `W07.15` Retention period and deletion process decided with Legal and the client
- [ ] **C:ACCOUNTS** `W07.16` Deleting or exporting a user's data is possible if the law requires it or the client promised it
- [ ] **C:MULTITENANT** `W07.17` Tenant separation enforced and tested (no cross-tenant reads or writes)
- [ ] **O** `W07.18` Concurrency handling (for example optimistic locking) where simultaneous edits are likely
- [ ] **O** `W07.19` Soft delete versus hard delete decided per table
- [ ] **O** `W07.20` Audit trail for sensitive changes
- [ ] **O** `W07.21` Extra encryption for especially sensitive columns
- [ ] **O** `W07.22` Connection pooling and query timeouts tuned

## 8. Authentication and authorization

- [ ] **C:ACCOUNTS** `W08.01` Passwords hashed with a vetted, slow algorithm (for example Argon2id, bcrypt, scrypt); never stored or logged in plain text
- [ ] **C:ACCOUNTS** `W08.02` Established auth library or provider used, not home-made crypto or session code
- [ ] **C:ACCOUNTS** `W08.03` Sessions or tokens expire, and are invalidated on logout and password change; session cookies are Secure, HttpOnly, and SameSite
- [ ] **C:ACCOUNTS** `W08.04` Login protected against brute force (rate limit, lockout, or delay)
- [ ] **C:ACCOUNTS** `W08.05` Password reset links are single-use and expiring, and do not reveal whether an account exists
- [ ] **C:ACCOUNTS** `W08.06` Roles and permissions defined; least privilege by default
- [ ] **C:ACCOUNTS** `W08.07` Object-level checks: a user cannot open another user's records by changing an ID in the URL
- [ ] **C:ACCOUNTS** `W08.08` Admin area separated and protected more strongly; default and test accounts removed before launch
- [ ] **C:ACCOUNTS** `W08.09` Email verification at sign-up where identity matters
- [ ] **O** `W08.10` Multi-factor authentication for admin users (strongly recommended)
- [ ] **O** `W08.11` Social login or single sign-on
- [ ] **O** `W08.12` Session list and "log out everywhere"
- [ ] **O** `W08.13` Audit log of sign-ins and permission changes

## 9. Security

- [ ] **M** `W09.01` Whole site served over HTTPS; HTTP redirects to HTTPS
- [ ] **M** `W09.02` Reviewed against the current OWASP Top 10 risk categories, noting how each is handled or why it does not apply
- [ ] **M** `W09.03` Database queries parameterised; no SQL built by string concatenation
- [ ] **M** `W09.04` Output encoded to prevent cross-site scripting; user-supplied HTML sanitised if allowed at all
- [ ] **M** `W09.05` Security headers set (content security policy where feasible, content-type sniffing off, clickjacking protection, referrer policy)
- [ ] **M** `W09.06` Cookies marked Secure and, where possible, HttpOnly, with a SameSite value
- [ ] **M** `W09.07` Secrets kept out of the repository and client code; any leaked secret rotated
- [ ] **M** `W09.08` Dependencies scanned for known vulnerabilities; critical ones fixed before launch
- [ ] **M** `W09.09` Admin, database, and server access restricted; unused accounts, ports, and services closed
- [ ] **M** `W09.10` Default credentials, sample data, debug mode, and test endpoints removed from production
- [ ] **M** `W09.11` Error messages and stack traces hidden from users
- [ ] **M** `W09.12` Server-side request forgery (SSRF) considered wherever the server fetches user-supplied URLs
- [ ] **M** `W09.13` Personal data minimised and protected in transit and at rest
- [ ] **M** `W09.14` Basic security testing done before launch (authentication, forms, access control, headers)
- [ ] **C:ACCOUNTS** `W09.15` CSRF protection on state-changing requests where cookie-based sessions are used
- [ ] **C:UPLOADS** `W09.16` Uploads limited by type and size, content checked on the server, stored outside the web root or in private storage, never executed
- [ ] **O** `W09.17` Automated security scanning in the build pipeline (dependencies, secrets, static analysis)
- [ ] **O** `W09.18` WAF or CDN-level protection, and bot protection on public forms
- [ ] **O** `W09.19` Threat-model session: list assets, attackers, and abuse cases
- [ ] **O** `W09.20` Vulnerability reporting contact (security.txt)
- [ ] **O** `W09.21` Subresource integrity for third-party scripts
- [ ] **O** `W09.22` Independent penetration test for high-risk projects

## 10. Input validation

- [ ] **M** `W10.01` Every input channel identified (forms, URL parameters, headers, cookies, uploads, API bodies, webhooks, imports)
- [ ] **M** `W10.02` Server-side validation on every input: type, length, format, allowed values, using allow-lists where possible
- [ ] **M** `W10.03` Client-side validation treated as a convenience only
- [ ] **M** `W10.04` Validation failures return clear messages without exposing internals
- [ ] **M** `W10.05` Spam and abuse controls on public forms (honeypot, rate limit, CAPTCHA, or similar)
- [ ] **M** `W10.06` User values never concatenated into SQL, shell commands, file paths, or HTML
- [ ] **M** `W10.07` User-supplied file names and paths cannot escape the intended folder (path traversal)
- [ ] **M** `W10.08` Redirect targets taken from user input restricted to approved destinations (open redirect)
- [ ] **M** `W10.09` Inputs normalised sensibly (trimmed, Unicode handled, email and phone checks not over-strict)
- [ ] **O** `W10.10` Shared schema validation used on both front end and back end
- [ ] **O** `W10.11` Rich text or Markdown handled with a vetted sanitiser
- [ ] **O** `W10.12` Negative-case or fuzz tests for key forms

## 11. Error handling and reliability

- [ ] **M** `W11.01` Friendly 404 and 500 pages; no raw errors shown
- [ ] **M** `W11.02` Errors logged with enough context to diagnose, and no secrets
- [ ] **M** `W11.03` Form submissions fail safely: the user sees what happened and data is not silently lost
- [ ] **M** `W11.04` Behaviour defined for when a third-party service is down (retry, queue, degrade, or message)
- [ ] **M** `W11.05` Retries use backoff and a limit; no infinite loops
- [ ] **M** `W11.06` Operations that can repeat (payments, webhooks, emails) are safe to repeat (idempotent)
- [ ] **M** `W11.07` Background jobs have failure handling and visibility (alert or dead-letter queue)
- [ ] **O** `W11.08` Maintenance-mode page
- [ ] **O** `W11.09` Fallbacks or circuit breakers for key dependencies
- [ ] **O** `W11.10` Failure drill in staging (switch off a dependency and observe)
- [ ] **O** `W11.11` Reduced-function behaviour when offline

## 12. Third-party integrations

- [ ] **C:INTEGRATIONS** `W12.01` Each service listed with purpose, account owner (client or agency), cost, and plan limits
- [ ] **C:INTEGRATIONS** `W12.02` API keys stored as secrets, with the narrowest permissions the provider allows
- [ ] **C:INTEGRATIONS** `W12.03` Tested in the provider's sandbox before production keys are used
- [ ] **C:INTEGRATIONS** `W12.04` Rate limits and quotas handled
- [ ] **C:INTEGRATIONS** `W12.05` Failure behaviour defined and tested
- [ ] **C:INTEGRATIONS** `W12.06` Terms of service and data-processing effects checked (Legal decides acceptability)
- [ ] **C:INTEGRATIONS** `W12.07` Where personal data is sent, the provider's data location and retention understood
- [ ] **C:INTEGRATIONS** `W12.08` Exit path known: how to replace the provider or export from it
- [ ] **C:INTEGRATIONS** `W12.09` Renewal dates and billing owner recorded
- [ ] **O** `W12.10` Wrapper layer around each provider so replacing one stays contained
- [ ] **O** `W12.11` Monitoring of integration error rates

## 13. Payments and e-commerce

- [ ] **C:PAY** `W13.01` Hosted or tokenised checkout used, so card numbers never touch our servers
- [ ] **C:PAY** `W13.02` Payment status confirmed by the provider's webhook, not by the browser redirect
- [ ] **C:PAY** `W13.03` Duplicate payments and orders prevented (idempotency keys; disabling the button is not enough)
- [ ] **C:PAY** `W13.04` Failed, cancelled, and pending payments handled with clear messages
- [ ] **C:PAY** `W13.05` Refund and partial refund flow defined and tested
- [ ] **C:PAY** `W13.06` Test-mode scenarios run before going live (success, decline, extra authentication, timeout)
- [ ] **C:PAY** `W13.07` Live keys switched on and verified with a real low-value transaction at launch
- [ ] **C:PAY** `W13.08` Amounts and currency handled precisely and shown consistently
- [ ] **C:PAY** `W13.09` Settlement and reconciliation approach agreed with the client and Finance
- [ ] **C:PAY** `W13.10` Tax, invoice, and receipt requirements identified (Finance and Legal decide; for example GST invoices for Indian clients)
- [ ] **C:SHOP** `W13.11` Catalogue model covers variants, pricing, media, and stock
- [ ] **C:SHOP** `W13.12` Inventory updates safe against overselling at the same moment
- [ ] **C:SHOP** `W13.13` Cart persists sensibly and recalculates when prices change
- [ ] **C:SHOP** `W13.14` Shipping, tax, and discount rules implemented from client-approved rules
- [ ] **C:SHOP** `W13.15` Order lifecycle states defined (placed, paid, packed, shipped, delivered, cancelled, refunded)
- [ ] **C:SHOP** `W13.16` Order confirmation and status messages sent and tested
- [ ] **C:SHOP** `W13.17` Admin can view, search, and manage orders without database access
- [ ] **C:SHOP** `W13.18` Guest versus account checkout decided
- [ ] **C:SHOP** `W13.19` Fraud and abuse basics considered (rate limits, address checks, provider fraud tools)
- [ ] **C:SHOP** `W13.20` Order records kept as long as the law requires (Legal and Finance decide)
- [ ] **C:SHOP** `W13.21` Product pages carry unique metadata and structured data (see Section 17)
- [ ] **O** `W13.22` Abandoned-cart messages (needs consent rules from Legal)
- [ ] **O** `W13.23` Search, filtering, and sorting tuned for the catalogue size
- [ ] **O** `W13.24` Reviews, wishlists, recommendations

## 14. Email, SMS and messaging

- [ ] **C:EMAIL** `W14.01` Transactional email sent through a reputable provider, not the web server's own mail
- [ ] **C:EMAIL** `W14.02` SPF, DKIM, and DMARC records set for the sending domain and verified
- [ ] **C:EMAIL** `W14.03` Sender and reply-to addresses set deliberately
- [ ] **C:EMAIL** `W14.04` Forms that send email cannot be abused for header injection or spam relay
- [ ] **C:EMAIL** `W14.05` Bounces and complaints handled
- [ ] **C:EMAIL** `W14.06` Messages sent through a queue with retries
- [ ] **C:EMAIL** `W14.07` Emails tested in major mail clients and checked for spam-folder delivery
- [ ] **C:EMAIL** `W14.08` Unsubscribe and consent handled for marketing messages (Legal decides the rules)
- [ ] **C:EMAIL** `W14.09` Messaging platform terms understood (for example WhatsApp Business template approval)
- [ ] **O** `W14.10` Branded email templates tested across clients
- [ ] **O** `W14.11` Dashboard or alerts on sending reputation

## 15. Languages, regions and currency

- [ ] **C:MULTILANG** `W15.01` Text kept out of the code so it can be translated; layout tolerates longer text
- [ ] **C:MULTILANG** `W15.02` UTF-8 used throughout (pages, database, emails)
- [ ] **C:MULTILANG** `W15.03` Dates, numbers, and currency formatted per locale; time zones handled correctly
- [ ] **C:MULTILANG** `W15.04` Language switcher and a fallback when a translation is missing
- [ ] **C:MULTILANG** `W15.05` Translation workflow agreed: who provides and reviews translations
- [ ] **C:MULTILANG** `W15.06` Currency conversion and rounding rules agreed with the client (Finance decides the rules)
- [ ] **O** `W15.07` Right-to-left layout support
- [ ] **O** `W15.08` Region-specific content, pricing, or legal pages

## 16. CMS and content

- [ ] **C:CMS** `W16.01` CMS or platform choice recorded with reasons, and lock-in considered
- [ ] **C:CMS** `W16.02` Content model matches how the client works
- [ ] **C:CMS** `W16.03` Editor roles and permissions defined: what editors can and cannot change
- [ ] **C:CMS** `W16.04` Draft and preview workflow tested
- [ ] **C:CMS** `W16.05` Media upload sizes and image handling controlled
- [ ] **C:CMS** `W16.06` Plugin, theme, and extension list kept minimal; each source trusted
- [ ] **C:CMS** `W16.07` Update policy for CMS core and plugins defined (who updates, how often)
- [ ] **C:CMS** `W16.08` Content migration planned and verified (counts, links, images)
- [ ] **C:CMS** `W16.09` Content freeze period set before launch
- [ ] **C:CMS** `W16.10` Content included in the backup plan
- [ ] **C:CMS** `W16.11` Admin guide and training delivered at handover
- [ ] **O** `W16.12` Staging environment for CMS changes
- [ ] **O** `W16.13` Content review and approval workflow

## 17. Technical SEO

Development owns the technical foundation only. Keywords, content strategy, and backlinks belong to Marketing.

- [ ] **M** `W17.01` Staging and test sites blocked from search engines (login or noindex), and production confirmed not blocked at release
- [ ] **C:SEO** `W17.02` Important content visible to crawlers (server-rendered or pre-rendered), not only after client-side JavaScript runs
- [ ] **C:SEO** `W17.03` Unique, descriptive title and meta description on each page
- [ ] **C:SEO** `W17.04` One main heading per page and a logical heading order
- [ ] **C:SEO** `W17.05` Clean, stable URLs; one canonical version of each page; one preferred host (www or non-www, HTTPS)
- [ ] **C:SEO** `W17.06` XML sitemap generated, listed in robots.txt, and submitted to search consoles
- [ ] **C:SEO** `W17.07` robots.txt reviewed and not blocking needed resources
- [ ] **C:SEO** `W17.08` Correct 404 or 410 status for missing pages (no "soft 404" pages)
- [ ] **C:SEO** `W17.09` Image alt text and descriptive file names
- [ ] **C:SEO** `W17.10` Mobile-friendly layout and acceptable Core Web Vitals (see Section 19)
- [ ] **C:SEO** `W17.11` Social share tags (Open Graph, Twitter cards)
- [ ] **C:SEO** `W17.12` Structured data where it fits (local business, product, article, FAQ), validated
- [ ] **C:SEO** `W17.13` Internal links and breadcrumbs make pages reachable within a few clicks
- [ ] **C:SEO** `W17.14` Duplicate content from URL parameters, filters, and pagination handled
- [ ] **C:SEO** `W17.15` Search console accounts connected and owned by the client
- [ ] **C:MIGRATION** `W17.16` 301 redirect map from every old URL to its new equivalent, tested before and after launch
- [ ] **C:MIGRATION** `W17.17` High-traffic and ranking pages preserved or redirected; rankings and traffic monitored after launch
- [ ] **C:MULTILANG** `W17.18` Language URL structure and hreflang set
- [ ] **O** `W17.19` Local SEO data consistent (name, address, phone), coordinated with Marketing
- [ ] **O** `W17.20` Rich-result testing
- [ ] **O** `W17.21` Ongoing indexing and crawl-error monitoring

## 18. Analytics, tracking and privacy implementation

- [ ] **M** `W18.01` Analytics approach agreed: what to measure and who owns the account
- [ ] **M** `W18.02` Third-party tags inventoried: what loads, why, and who owns it
- [ ] **M** `W18.03` Tracking events and conversions defined, and verified working after launch
- [ ] **C:PII** `W18.04` Non-essential cookies and trackers load only after consent where the law requires it (Legal decides; Development implements)
- [ ] **C:PII** `W18.05` Consent banner records the visitor's choice and lets them change it
- [ ] **C:PII** `W18.06` No personal data (emails, names, IDs) sent to analytics or ad tools unless approved
- [ ] **C:PII** `W18.07` Privacy notice matches the data actually collected and the tools actually used (Legal writes it)
- [ ] **C:PII** `W18.08` Technical process exists for access and deletion requests (Legal defines the process)
- [ ] **O** `W18.09` Tag manager for client-controlled tags, with limited access
- [ ] **O** `W18.10` Server-side or privacy-friendly analytics
- [ ] **O** `W18.11` Client dashboard with the agreed metrics

## 19. Performance

- [ ] **M** `W19.01` Key pages measured on a mid-range mobile device over a normal network
- [ ] **M** `W19.02` Core Web Vitals (loading, interactivity, visual stability) measured, with targets agreed with the client
- [ ] **M** `W19.03` Images and video compressed and correctly sized, using modern formats where supported
- [ ] **M** `W19.04` Text compression and caching headers enabled
- [ ] **M** `W19.05` Render-blocking resources and heavy third-party scripts reduced
- [ ] **M** `W19.06` Slow database queries and API calls found and fixed
- [ ] **C:SHOP** `W19.07` Catalogue and search pages tested with realistic data volume
- [ ] **O** `W19.08` CDN for static assets
- [ ] **O** `W19.09` Performance budget enforced in the build pipeline
- [ ] **O** `W19.10` Load test for expected peak traffic (campaign launch, sale)
- [ ] **O** `W19.11` Real-user performance monitoring

## 20. Domain, DNS, SSL and hosting

- [ ] **M** `W20.01` Ownership recorded for the domain, DNS, hosting, and each third-party account (client-owned or agency-owned)
- [ ] **M** `W20.02` Registrar and DNS logins held by the right owner, with strong passwords and MFA
- [ ] **M** `W20.03` DNS records documented (A, AAAA, CNAME, MX, TXT)
- [ ] **M** `W20.04` TLS certificate valid and auto-renewing, with an alert if renewal fails
- [ ] **M** `W20.05` HTTP to HTTPS redirect and one canonical host
- [ ] **M** `W20.06` Email-related DNS records correct if the domain sends or receives email
- [ ] **M** `W20.07` Domain and certificate expiry dates tracked
- [ ] **M** `W20.08` Hosting sized for expected traffic, with known limits and costs
- [ ] **M** `W20.09` Hosting region considered for latency and data-location rules
- [ ] **C:MIGRATION** `W20.10` DNS TTL lowered before cutover, and the old host kept until the switch is proven
- [ ] **O** `W20.11` CDN and DDoS protection
- [ ] **O** `W20.12` Infrastructure defined as code
- [ ] **O** `W20.13` Staging protected by a password

## 21. Environments, source control, secrets and dependencies

- [ ] **M** `W21.01` Separate development, staging, and production environments
- [ ] **M** `W21.02` Production differs from staging only by configuration
- [ ] **M** `W21.03` All code in version control, with a README that explains setup
- [ ] **M** `W21.04` Secrets held in environment variables or a secret manager; .env files and keys never committed
- [ ] **M** `W21.05` Repository history scanned for secrets before handover
- [ ] **M** `W21.06` Individual access for each person, no shared logins, and access removed when people leave
- [ ] **M** `W21.07` Dependency versions locked (lockfile committed)
- [ ] **M** `W21.08` Dependencies reviewed for licence and maintenance status; unneeded ones removed
- [ ] **M** `W21.09` Reproducible build: a clean checkout builds and runs from the README steps
- [ ] **M** `W21.10` Every change reviewed before reaching production (a second person, or a self-review checklist when working alone)
- [ ] **M** `W21.11` Repository ownership decided, with the client's access or transfer plan recorded
- [ ] **O** `W21.12` Automated checks on every change (lint, tests, build)
- [ ] **O** `W21.13` Branch protection
- [ ] **O** `W21.14` Automated dependency update tool
- [ ] **O** `W21.15` Pre-commit hooks for secrets and formatting
- [ ] **O** `W21.16` Preview deployments for each change

## 22. Testing and QA

- [ ] **M** `W22.01` Test plan derived from the acceptance criteria
- [ ] **M** `W22.02` Critical business logic tested (pricing, permissions, payments, calculations)
- [ ] **M** `W22.03` Critical user journeys tested end to end (contact form, sign-up and login, checkout, and so on)
- [ ] **M** `W22.04` Tested on the agreed browsers, devices, and screen sizes
- [ ] **M** `W22.05` Forms tested with valid, invalid, empty, very long, and unexpected input
- [ ] **M** `W22.06` Accessibility checks run (automated checks plus a keyboard walkthrough)
- [ ] **M** `W22.07` Basic security checks run (see Section 9)
- [ ] **M** `W22.08` Redirects, 404 pages, and error pages tested
- [ ] **M** `W22.09` Bugs recorded with severity; known issues listed and accepted by the client before launch
- [ ] **M** `W22.10` Test data contains no real customer data
- [ ] **C:EMAIL** `W22.11` Emails and notifications tested end to end
- [ ] **C:PAY** `W22.12` Payment scenarios tested (see Section 13)
- [ ] **C:ACCOUNTS** `W22.13` Permission tests: each role can do only what it should, including tampering with IDs
- [ ] **C:MIGRATION** `W22.14` Redirect map and content parity tested against the old site
- [ ] **C:MULTITENANT** `W22.15` Cross-tenant access tests
- [ ] **O** `W22.16` Automated unit and integration tests beyond the critical logic
- [ ] **O** `W22.17` Automated end-to-end tests for core journeys
- [ ] **O** `W22.18` Load or stress test
- [ ] **O** `W22.19` Regression run before every release
- [ ] **O** `W22.20` Testing on real devices, not only emulators
- [ ] **O** `W22.21` Exploratory testing by someone who did not build it
- [ ] **O** `W22.22` Visual regression tests

## 23. Client validation and acceptance

- [ ] **M** `W23.01` Client reviews on staging against the acceptance criteria
- [ ] **M** `W23.02` Feedback rounds tracked; each item fixed, deferred, or rejected with a reason
- [ ] **M** `W23.03` Client confirms content, legal pages, and contact details are correct
- [ ] **M** `W23.04` Client confirms analytics, forms, and notifications reach the right inboxes and accounts
- [ ] **M** `W23.05` New requests during acceptance logged as change requests (Project Delivery manages them)
- [ ] **M** `W23.06` Written sign-off recorded before go-live
- [ ] **O** `W23.07` Recorded demo or walkthrough for stakeholders who cannot attend
- [ ] **O** `W23.08` Short pilot with a few real users

## 24. Release and deployment

- [ ] **M** `W24.01` Release checklist run on staging first
- [ ] **M** `W24.02` Backup taken immediately before the release
- [ ] **M** `W24.03` Migrations rehearsed on a copy of production data
- [ ] **M** `W24.04` Rollback plan written and feasible within the release window
- [ ] **M** `W24.05` Production configuration and secrets verified; test keys replaced by live keys (payments, email, analytics)
- [ ] **M** `W24.06` Debug and test modes off; indexing allowed on production and robots.txt correct
- [ ] **M** `W24.07` Smoke tests on production straight after deploy (home page, forms, login, checkout where they apply)
- [ ] **M** `W24.08` Monitoring and alerts active before the launch is announced
- [ ] **M** `W24.09` Release version tagged and change notes written
- [ ] **M** `W24.10` A named person watching the site closely for the first days after launch
- [ ] **C:SEO** `W24.11` Sitemap submitted and canonical host verified
- [ ] **C:MIGRATION** `W24.12` Redirect map live and verified; DNS cutover checked from several locations
- [ ] **O** `W24.13` Release in a low-traffic window, with the client informed
- [ ] **O** `W24.14` Canary or blue-green release, or feature flags
- [ ] **O** `W24.15` Automated deployment pipeline with one-step rollback
- [ ] **O** `W24.16` Cache purge and warm-up plan

## 25. Monitoring, backup and operations

- [ ] **M** `W25.01` Uptime monitoring with alerts that reach a real person
- [ ] **M** `W25.02` Error tracking or log access to diagnose issues
- [ ] **M** `W25.03` Backups automated, stored separately from the live system, and restore proven by a test
- [ ] **M** `W25.04` Written steps to rebuild the system from scratch
- [ ] **M** `W25.05` Domain, SSL, hosting, and plugin renewal dates tracked with reminders
- [ ] **M** `W25.06` Alert recipients and escalation contacts written down
- [ ] **M** `W25.07` Security-update process defined for the platform and dependencies
- [ ] **M** `W25.08` Log retention and access limits defined; logs hold no secrets
- [ ] **C:INTEGRATIONS** `W25.09` Third-party outages and quota alerts monitored
- [ ] **O** `W25.10` Performance and cloud-cost monitoring with alerts
- [ ] **O** `W25.11` Status page for clients
- [ ] **O** `W25.12` Automated checks of key journeys in production
- [ ] **O** `W25.13` Disaster-recovery rehearsal

## 26. Documentation and handover

- [ ] **M** `W26.01` Overview of how the system works (components, data flow, hosting)
- [ ] **M** `W26.02` Setup, run, build, and deploy instructions that someone else has followed successfully
- [ ] **M** `W26.03` Configuration reference: names and purposes of settings, never secret values
- [ ] **M** `W26.04` List of all accounts and services: purpose, owner, renewal and cost, where access is held
- [ ] **M** `W26.05` Credentials transferred through a secure channel, then rotated after the transfer
- [ ] **M** `W26.06` Source code and repository access transferred as agreed
- [ ] **M** `W26.07` Backup and restore procedure documented
- [ ] **M** `W26.08` Known issues, limitations, and technical debt listed
- [ ] **M** `W26.09` Key technical decisions recorded
- [ ] **M** `W26.10` Admin or user guide covering the client's day-to-day tasks
- [ ] **M** `W26.11` What support is included after launch stated (Project Delivery owns the terms)
- [ ] **M** `W26.12` Handover session held and sign-off recorded
- [ ] **C:PUBLICAPI** `W26.13` API reference documented
- [ ] **C:DB** `W26.14` Database schema or entity diagram documented
- [ ] **O** `W26.15` Short video walkthrough
- [ ] **O** `W26.16` Architecture diagram kept in the repository
- [ ] **O** `W26.17` Troubleshooting guide for common issues
- [ ] **O** `W26.18` List of open-source licences in use (Legal owns licensing decisions)

## 27. Maintenance, warranty and technical closure

- [ ] **M** `W27.01` Bug-fix intake and severity levels agreed for the warranty or support period (terms owned by Project Delivery and Sales)
- [ ] **M** `W27.02` Regular security and dependency updates scheduled
- [ ] **M** `W27.03` Backups and restores verified on a schedule
- [ ] **M** `W27.04` Renewals tracked (domain, SSL, hosting, plugins, API plans)
- [ ] **M** `W27.05` Monitoring reviewed periodically
- [ ] **M** `W27.06` When the engagement ends: agency access to client systems revoked, shared credentials rotated, final backup delivered
- [ ] **C:PII** `W27.07` Client data returned or deleted as the agreement says, with deletion confirmed in writing (Legal decides the terms)
- [ ] **O** `W27.08` Periodic health report to the client (uptime, updates applied, issues)
- [ ] **O** `W27.09` Technical debt reviewed at set intervals
- [ ] **O** `W27.10` Post-project review: what to reuse and what to improve

## 28. AI features

- [ ] **C:AI** `W28.01` Provider terms reviewed: data retention, training on our data, data location (Legal decides acceptability)
- [ ] **C:AI** `W28.02` API keys held server-side only; usage limits and cost caps set
- [ ] **C:AI** `W28.03` User input and retrieved documents treated as untrusted (prompt injection considered)
- [ ] **C:AI** `W28.04` Model or agent given only the permissions and tools it needs; sensitive actions need human approval
- [ ] **C:AI** `W28.05` Model output never trusted for security decisions, and escaped or sanitised before display
- [ ] **C:AI** `W28.06` Personal and client data minimised in prompts; sensitive prompts not logged unless needed and agreed
- [ ] **C:AI** `W28.07` Behaviour defined for when the model is wrong, slow, or unavailable (fallback, message, human handoff)
- [ ] **C:AI** `W28.08` Quality tested on a representative set of real questions before launch
- [ ] **C:AI** `W28.09` Users told clearly when they are talking to an AI, and its limits are visible where it matters
- [ ] **C:AI** `W28.10` Where answers come from stored documents: each client's or tenant's data isolated and tested, with a data-refresh process
- [ ] **C:AI** `W28.11` Model version pinned and deprecation dates tracked
- [ ] **O** `W28.12` Automated evaluation set re-run on every prompt or model change
- [ ] **O** `W28.13` Content moderation or abuse filters
- [ ] **O** `W28.14` Cost and latency dashboard
- [ ] **O** `W28.15` Fallback to a second provider

## 29. AI-assisted development (for building the project)

- [ ] **M** `W29.01` No client secrets, credentials, or personal data pasted into AI tools unless the agency's rules and the client's terms allow it
- [ ] **M** `W29.02` AI-generated code reviewed like any other code, with extra care for authentication, payments, security, and data access
- [ ] **M** `W29.03` Packages suggested by AI checked to exist, be maintained, and be the intended library (AI tools sometimes suggest non-existent or look-alike packages)
- [ ] **M** `W29.04` Generated code tested; copied snippets checked for licence problems
- [ ] **O** `W29.05` Shared instruction file describing the project's conventions for AI tools
- [ ] **O** `W29.06` Note of where AI materially shaped design decisions

---

## Completion summary (fill in per project)

| Section | M and active C items | Done | N/A (reason noted) | Open | Notes |
|---|---|---|---|---|---|
| 1 Requirements and scope | | | | | |
| 2 Feasibility and planning | | | | | |
| 3 Architecture and design | | | | | |
| 4 UX, UI, accessibility | | | | | |
| 5 Frontend | | | | | |
| 6 Backend and APIs | | | | | |
| 7 Database and data | | | | | |
| 8 Authentication | | | | | |
| 9 Security | | | | | |
| 10 Input validation | | | | | |
| 11 Error handling | | | | | |
| 12 Integrations | | | | | |
| 13 Payments and e-commerce | | | | | |
| 14 Email and messaging | | | | | |
| 15 Languages and regions | | | | | |
| 16 CMS and content | | | | | |
| 17 Technical SEO | | | | | |
| 18 Analytics and privacy | | | | | |
| 19 Performance | | | | | |
| 20 Domain, DNS, hosting | | | | | |
| 21 Environments and source control | | | | | |
| 22 Testing and QA | | | | | |
| 23 Client acceptance | | | | | |
| 24 Release | | | | | |
| 25 Monitoring and operations | | | | | |
| 26 Documentation and handover | | | | | |
| 27 Maintenance and closure | | | | | |
| 28 AI features | | | | | |
| 29 AI-assisted development | | | | | |

**Proposed go-live gate:** every M item and every active C item is Done, or N/A with a reason, or a documented exception the client has accepted in writing.

## Decisions this checklist depends on (not made here)

These are founder decisions. Until they are made, the related items stay generic.

- Default technology stack (ENG-Q01)
- Client-owned versus agency-managed cloud and hosting accounts (ENG-Q02)
- Post-launch warranty length (ENG-Q04)
- AI tools approved for client code, and client disclosure wording (ENG-Q06)
- Who registers and pays for domains, DNS, and certificates (ENG-Q09)
- Whether the M / C / O assignments above are accepted as proposed

## References to verify during the research step

Named as reference points only, not as adopted standards: OWASP Top 10, WCAG 2.2, Core Web Vitals, SPF/DKIM/DMARC, and applicable privacy laws (for example India's DPDP Act and GDPR; Legal decides what applies).
