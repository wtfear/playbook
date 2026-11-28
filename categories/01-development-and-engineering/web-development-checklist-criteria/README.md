---
title: "Web Development Checklist: Background Criteria Index"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../web-development-checklist.md"
  - "../README.md"
  - "./01-requirements-and-scope.md"
  - "./07-database-and-data.md"
  - "./09-security.md"
  - "./criteria-findings.md"
---

# Web Development Checklist: Background Criteria Index

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** This directory contains proposed background criteria explaining *why* each item in [`web-development-checklist.md`](../web-development-checklist.md) is required and *what* objectively satisfies it. Nothing here is approved agency policy until marked `status: approved`.

---

## 1. Purpose

Each file below documents the background criteria for one section of [`web-development-checklist.md`](../web-development-checklist.md). Development ticks the technical verification only; where another agency category owns a rule (Sales, Project Delivery, Finance, Legal/Security/Risk, People, Marketing), the criteria explicitly defer to that category.

- **Findings & Conflicts Log:** [`criteria-findings.md`](./criteria-findings.md)

---

## 2. Section Criteria Index (29 Sections)

| Section | Title | Criteria File | Status | Item Count |
| :---: | :--- | :--- | :---: | :---: |
| `01` | Requirements and scope | [`01-requirements-and-scope.md`](./01-requirements-and-scope.md) | Pilot Complete | 21 |
| `02` | Feasibility, estimation and planning inputs | `02-feasibility-estimation-and-planning.md` | Pending (Stage Gate) | 9 |
| `03` | Architecture and system design | `03-architecture-and-system-design.md` | Pending (Stage Gate) | 17 |
| `04` | UX, UI and accessibility | `04-ux-ui-and-accessibility.md` | Pending (Stage Gate) | 19 |
| `05` | Frontend implementation | `05-frontend-implementation.md` | Pending (Stage Gate) | 13 |
| `06` | Backend and APIs | `06-backend-and-apis.md` | Pending (Stage Gate) | 17 |
| `07` | Database and data | [`07-database-and-data.md`](./07-database-and-data.md) | Pilot Complete | 22 |
| `08` | Authentication and authorization | `08-authentication-and-authorization.md` | Pending (Stage Gate) | 13 |
| `09` | Security | [`09-security.md`](./09-security.md) | Pilot Complete | 22 |
| `10` | Input validation | `10-input-validation.md` | Pending (Stage Gate) | 12 |
| `11` | Error handling and reliability | `11-error-handling-and-reliability.md` | Pending (Stage Gate) | 11 |
| `12` | Third-party integrations | `12-third-party-integrations.md` | Pending (Stage Gate) | 11 |
| `13` | Payments and e-commerce | `13-payments-and-e-commerce.md` | Pending (Stage Gate) | 24 |
| `14` | Email, SMS and messaging | `14-email-sms-and-messaging.md` | Pending (Stage Gate) | 11 |
| `15` | Languages, regions and currency | `15-languages-regions-and-currency.md` | Pending (Stage Gate) | 8 |
| `16` | CMS and content | `16-cms-and-content.md` | Pending (Stage Gate) | 13 |
| `17` | Technical SEO | `17-technical-seo.md` | Pending (Stage Gate) | 21 |
| `18` | Analytics, tracking and privacy implementation | `18-analytics-tracking-and-privacy.md` | Pending (Stage Gate) | 11 |
| `19` | Performance | `19-performance.md` | Pending (Stage Gate) | 11 |
| `20` | Domain, DNS, SSL and hosting | `20-domain-dns-ssl-and-hosting.md` | Pending (Stage Gate) | 13 |
| `21` | Environments, source control, secrets and dependencies | `21-environments-source-control-secrets-dependencies.md` | Pending (Stage Gate) | 16 |
| `22` | Testing and QA | `22-testing-and-qa.md` | Pending (Stage Gate) | 22 |
| `23` | Client validation and acceptance | `23-client-validation-and-acceptance.md` | Pending (Stage Gate) | 8 |
| `24` | Release and deployment | `24-release-and-deployment.md` | Pending (Stage Gate) | 16 |
| `25` | Monitoring, backup and operations | `25-monitoring-backup-and-operations.md` | Pending (Stage Gate) | 13 |
| `26` | Documentation and handover | `26-documentation-and-handover.md` | Pending (Stage Gate) | 18 |
| `27` | Maintenance, warranty and technical closure | `27-maintenance-warranty-and-closure.md` | Pending (Stage Gate) | 10 |
| `28` | AI features | `28-ai-features.md` | Pending (Stage Gate) | 15 |
| `29` | AI-assisted development | `29-ai-assisted-development.md` | Pending (Stage Gate) | 6 |

---

## 3. Full Checklist Item ID Index (423 Items)

| ID | Section | Tag | Checklist Item (Verbatim) |
| :--- | :---: | :---: | :--- |
| `W01.01` | 1 | `M` | Business goal and success measures written in plain language |
| `W01.02` | 1 | `M` | Users and roles identified, with their main journeys |
| `W01.03` | 1 | `M` | Scope written as in-scope and out-of-scope lists, agreed with the client |
| `W01.04` | 1 | `M` | Functional requirements listed as individual, testable items |
| `W01.05` | 1 | `M` | Non-functional requirements stated: performance, security, accessibility, browser and device support, availability, SEO, languages |
| `W01.06` | 1 | `M` | Acceptance criteria written for each major feature |
| `W01.07` | 1 | `M` | Data to be collected or stored listed, with its sensitivity (personal, financial, confidential) |
| `W01.08` | 1 | `M` | Third-party services and integrations the project needs listed |
| `W01.09` | 1 | `M` | Content inventory: what content exists, who supplies it, and by when |
| `W01.10` | 1 | `M` | Client-side dependencies listed (assets, access, approvals, content) with dates |
| `W01.11` | 1 | `M` | Constraints recorded: budget, deadline, existing systems, hosting rules, brand rules |
| `W01.12` | 1 | `M` | Assumptions written down and confirmed with the client; unconfirmed ones logged as risks |
| `W01.13` | 1 | `M` | Priorities set (must / should / could) so cuts can be made when time runs short |
| `W01.14` | 1 | `M` | Requirements reviewed with the client before the build, using wireframes or a prototype where helpful (early validation) |
| `W01.15` | 1 | `M` | Change handling agreed: how new requests are recorded and who decides (Project Delivery owns the process) |
| `W01.16` | 1 | `M` | "Definition of done" agreed for the project |
| `W01.17` | 1 | `C:MIGRATION` | Existing site audited: URLs, content, integrations, traffic, ranking pages, forms, and what must be preserved |
| `W01.18` | 1 | `C:PII` | Privacy and legal needs identified early; Legal decides the rules (consent, retention, cross-border data) |
| `W01.19` | 1 | `O` | Each requirement traceable to the test that proves it |
| `W01.20` | 1 | `O` | Competitor or reference sites reviewed for expected features |
| `W01.21` | 1 | `O` | Success measures have a baseline (current traffic, conversion, load time) to compare against |
| `W02.01` | 2 | `M` | Technical risks and unknowns listed |
| `W02.02` | 2 | `M` | Uncertain parts proven with a small spike or prototype before committing |
| `W02.03` | 2 | `M` | Effort estimated as a range with stated assumptions, not a single number |
| `W02.04` | 2 | `M` | Third-party limits checked: API quotas, rate limits, plan restrictions, pricing |
| `W02.05` | 2 | `M` | Skills needed identified and gaps named (People and Operations handle staffing) |
| `W02.06` | 2 | `M` | Running costs of infrastructure and services estimated and passed to Finance and Sales |
| `W02.07` | 2 | `M` | Work split into milestones with technical dependencies visible |
| `W02.08` | 2 | `O` | Build-vs-buy compared for large components (CMS, auth, search, payments) |
| `W02.09` | 2 | `O` | Estimate compared with actuals from a similar past project |
| `W03.01` | 3 | `M` | Architecture is the simplest one that meets the requirements, with a one-line reason (right-sized) |
| `W03.02` | 3 | `M` | Technology stack chosen and the reasons recorded in a decision note |
| `W03.03` | 3 | `M` | Rendering approach chosen (static, server-rendered, client-rendered, or mixed), with SEO and performance effects considered |
| `W03.04` | 3 | `M` | Hosting approach chosen and documented |
| `W03.05` | 3 | `M` | Major components and their responsibilities described |
| `W03.06` | 3 | `M` | Data model drafted and reviewed against the requirements |
| `W03.07` | 3 | `M` | Authentication and authorization approach decided, if any |
| `W03.08` | 3 | `M` | Third-party boundaries defined: what happens when each service is slow or down |
| `W03.09` | 3 | `M` | Environments planned (development, staging, production) |
| `W03.10` | 3 | `M` | The client's ability to maintain the result considered (skills, platform popularity, documentation) |
| `W03.11` | 3 | `M` | Vendor lock-in and data export routes noted |
| `W03.12` | 3 | `C:PUBLICAPI` | API style and contract designed before building |
| `W03.13` | 3 | `C:MULTITENANT` | Tenant isolation designed (data, files, caches, logs) |
| `W03.14` | 3 | `O` | Simple architecture diagram |
| `W03.15` | 3 | `O` | Lightweight design review by a second person before the build |
| `W03.16` | 3 | `O` | Reuse of an existing reference architecture or starter project |
| `W03.17` | 3 | `O` | Expected growth noted, with the point where the design would need to change |
| `W04.01` | 4 | `M` | Sitemap or navigation structure defined |
| `W04.02` | 4 | `M` | Key user flows designed (for example contact, sign-up, checkout) |
| `W04.03` | 4 | `M` | Responsive layouts designed for the agreed screen sizes |
| `W04.04` | 4 | `M` | Browser and device support list agreed |
| `W04.05` | 4 | `M` | Empty, loading, error, and success states designed |
| `W04.06` | 4 | `M` | Custom 404 and error pages designed |
| `W04.07` | 4 | `M` | Accessibility target agreed with the client (WCAG 2.2 level AA is the usual reference) |
| `W04.08` | 4 | `M` | Semantic HTML used (headings, landmarks, lists, buttons versus links) |
| `W04.09` | 4 | `M` | Everything usable by keyboard, with visible focus |
| `W04.10` | 4 | `M` | Text and interface colour contrast checked |
| `W04.11` | 4 | `M` | Images have meaningful alt text; decorative images are marked as such |
| `W04.12` | 4 | `M` | Form fields have labels, clear instructions, and understandable error messages |
| `W04.13` | 4 | `M` | Content readable when zoomed and on small screens; touch targets large enough |
| `W04.14` | 4 | `M` | Motion respects the reduced-motion setting; nothing flashes |
| `W04.15` | 4 | `C:PII` | Privacy notice, terms, and cookie notice pages present, with text supplied by the client or Legal |
| `W04.16` | 4 | `O` | Style guide or design system (colours, type, components) |
| `W04.17` | 4 | `O` | Manual screen reader check of the main flows |
| `W04.18` | 4 | `O` | Dark mode |
| `W04.19` | 4 | `O` | Usability test with real users |
| `W05.01` | 5 | `M` | Works on the agreed browsers and devices |
| `W05.02` | 5 | `M` | No console errors or broken resources on key pages |
| `W05.03` | 5 | `M` | Images sized, compressed, and lazy-loaded where appropriate, with dimensions set to avoid layout jumps |
| `W05.04` | 5 | `M` | Fonts loaded efficiently, with a fallback |
| `W05.05` | 5 | `M` | Forms validate input for usability, with server-side validation behind them |
| `W05.06` | 5 | `M` | No secrets, private keys, or internal URLs in client-side code |
| `W05.07` | 5 | `M` | Third-party scripts listed, justified, and loaded without blocking the page |
| `W05.08` | 5 | `M` | Page metadata, favicon, and social-share images set |
| `W05.09` | 5 | `M` | Links, buttons, and navigation tested; no dead links |
| `W05.10` | 5 | `O` | Bundle size reviewed and unused libraries removed |
| `W05.11` | 5 | `O` | Print styles |
| `W05.12` | 5 | `O` | Installable app behaviour (PWA) or offline support |
| `W05.13` | 5 | `O` | Error reporting from the browser |
| `W06.01` | 6 | `M` | Every endpoint checks authorization on the server, never relying on the front end |
| `W06.02` | 6 | `M` | All input validated on the server (type, length, format, range) |
| `W06.03` | 6 | `M` | Consistent error responses with correct HTTP status codes, without leaking internals |
| `W06.04` | 6 | `M` | Lists paginated and results limited, so one request cannot return everything |
| `W06.05` | 6 | `M` | Outbound calls to other services have timeouts |
| `W06.06` | 6 | `M` | Slow work (emails, reports, image processing) moved to background jobs |
| `W06.07` | 6 | `M` | Configuration comes from the environment, not hard-coded values |
| `W06.08` | 6 | `M` | Health-check endpoint or equivalent for monitoring |
| `W06.09` | 6 | `M` | Logs include request context and never include passwords, tokens, or full personal data |
| `W06.10` | 6 | `M` | Rate limits on sensitive or expensive endpoints (login, forms, search, APIs) |
| `W06.11` | 6 | `M` | CORS configured to the minimum needed |
| `W06.12` | 6 | `C:PUBLICAPI` | API documented: endpoints, inputs, outputs, errors, authentication |
| `W06.13` | 6 | `C:PUBLICAPI` | Versioning approach decided so changes do not break consumers |
| `W06.14` | 6 | `C:INTEGRATIONS` | Incoming webhooks verified (signature check) and safe to receive twice |
| `W06.15` | 6 | `O` | OpenAPI description kept in the repository |
| `W06.16` | 6 | `O` | Caching strategy for expensive reads |
| `W06.17` | 6 | `O` | Graceful shutdown and zero-downtime restarts |
| `W07.01` | 7 | `C:DB` | Database choice recorded with the reason (relational, document, vector, and so on) |
| `W07.02` | 7 | `C:DB` | Schema reviewed: keys, relationships, constraints (required, unique, foreign keys), sensible data types |
| `W07.03` | 7 | `C:DB` | Money stored precisely (integer minor units or decimal types, never floating point) |
| `W07.04` | 7 | `C:DB` | Timestamps stored in UTC; time zones handled at display |
| `W07.05` | 7 | `C:DB` | Indexes added for real query patterns; slow queries checked, including repeated-query (N+1) problems |
| `W07.06` | 7 | `C:DB` | Multi-step changes wrapped in transactions |
| `W07.07` | 7 | `C:DB` | Migrations versioned in the repository; no manual changes to the production schema |
| `W07.08` | 7 | `C:DB` | Each migration has a rollback plan, rehearsed on a copy before production |
| `W07.09` | 7 | `C:DB` | Application uses a limited-privilege database user, with separate credentials per environment |
| `W07.10` | 7 | `C:DB` | Database not reachable from the public internet |
| `W07.11` | 7 | `C:DB` | Automated backups on, and a restore tested at least once before launch |
| `W07.12` | 7 | `C:DB` | Test and demo data is synthetic or anonymised, never copied from real customers |
| `W07.13` | 7 | `C:DB` | Client-owned data can be exported in a usable format |
| `W07.14` | 7 | `C:PII` | Personal and sensitive fields identified; only necessary data collected |
| `W07.15` | 7 | `C:PII` | Retention period and deletion process decided with Legal and the client |
| `W07.16` | 7 | `C:ACCOUNTS` | Deleting or exporting a user's data is possible if the law requires it or the client promised it |
| `W07.17` | 7 | `C:MULTITENANT` | Tenant separation enforced and tested (no cross-tenant reads or writes) |
| `W07.18` | 7 | `O` | Concurrency handling (for example optimistic locking) where simultaneous edits are likely |
| `W07.19` | 7 | `O` | Soft delete versus hard delete decided per table |
| `W07.20` | 7 | `O` | Audit trail for sensitive changes |
| `W07.21` | 7 | `O` | Extra encryption for especially sensitive columns |
| `W07.22` | 7 | `O` | Connection pooling and query timeouts tuned |
| `W08.01` | 8 | `C:ACCOUNTS` | Passwords hashed with a vetted, slow algorithm (for example Argon2id, bcrypt, scrypt); never stored or logged in plain text |
| `W08.02` | 8 | `C:ACCOUNTS` | Established auth library or provider used, not home-made crypto or session code |
| `W08.03` | 8 | `C:ACCOUNTS` | Sessions or tokens expire, and are invalidated on logout and password change; session cookies are Secure, HttpOnly, and SameSite |
| `W08.04` | 8 | `C:ACCOUNTS` | Login protected against brute force (rate limit, lockout, or delay) |
| `W08.05` | 8 | `C:ACCOUNTS` | Password reset links are single-use and expiring, and do not reveal whether an account exists |
| `W08.06` | 8 | `C:ACCOUNTS` | Roles and permissions defined; least privilege by default |
| `W08.07` | 8 | `C:ACCOUNTS` | Object-level checks: a user cannot open another user's records by changing an ID in the URL |
| `W08.08` | 8 | `C:ACCOUNTS` | Admin area separated and protected more strongly; default and test accounts removed before launch |
| `W08.09` | 8 | `C:ACCOUNTS` | Email verification at sign-up where identity matters |
| `W08.10` | 8 | `O` | Multi-factor authentication for admin users (strongly recommended) |
| `W08.11` | 8 | `O` | Social login or single sign-on |
| `W08.12` | 8 | `O` | Session list and "log out everywhere" |
| `W08.13` | 8 | `O` | Audit log of sign-ins and permission changes |
| `W09.01` | 9 | `M` | Whole site served over HTTPS; HTTP redirects to HTTPS |
| `W09.02` | 9 | `M` | Reviewed against the current OWASP Top 10 risk categories, noting how each is handled or why it does not apply |
| `W09.03` | 9 | `M` | Database queries parameterised; no SQL built by string concatenation |
| `W09.04` | 9 | `M` | Output encoded to prevent cross-site scripting; user-supplied HTML sanitised if allowed at all |
| `W09.05` | 9 | `M` | Security headers set (content security policy where feasible, content-type sniffing off, clickjacking protection, referrer policy) |
| `W09.06` | 9 | `M` | Cookies marked Secure and, where possible, HttpOnly, with a SameSite value |
| `W09.07` | 9 | `M` | Secrets kept out of the repository and client code; any leaked secret rotated |
| `W09.08` | 9 | `M` | Dependencies scanned for known vulnerabilities; critical ones fixed before launch |
| `W09.09` | 9 | `M` | Admin, database, and server access restricted; unused accounts, ports, and services closed |
| `W09.10` | 9 | `M` | Default credentials, sample data, debug mode, and test endpoints removed from production |
| `W09.11` | 9 | `M` | Error messages and stack traces hidden from users |
| `W09.12` | 9 | `M` | Server-side request forgery (SSRF) considered wherever the server fetches user-supplied URLs |
| `W09.13` | 9 | `M` | Personal data minimised and protected in transit and at rest |
| `W09.14` | 9 | `M` | Basic security testing done before launch (authentication, forms, access control, headers) |
| `W09.15` | 9 | `C:ACCOUNTS` | CSRF protection on state-changing requests where cookie-based sessions are used |
| `W09.16` | 9 | `C:UPLOADS` | Uploads limited by type and size, content checked on the server, stored outside the web root or in private storage, never executed |
| `W09.17` | 9 | `O` | Automated security scanning in the build pipeline (dependencies, secrets, static analysis) |
| `W09.18` | 9 | `O` | WAF or CDN-level protection, and bot protection on public forms |
| `W09.19` | 9 | `O` | Threat-model session: list assets, attackers, and abuse cases |
| `W09.20` | 9 | `O` | Vulnerability reporting contact (security.txt) |
| `W09.21` | 9 | `O` | Subresource integrity for third-party scripts |
| `W09.22` | 9 | `O` | Independent penetration test for high-risk projects |
| `W10.01` | 10 | `M` | Every input channel identified (forms, URL parameters, headers, cookies, uploads, API bodies, webhooks, imports) |
| `W10.02` | 10 | `M` | Server-side validation on every input: type, length, format, allowed values, using allow-lists where possible |
| `W10.03` | 10 | `M` | Client-side validation treated as a convenience only |
| `W10.04` | 10 | `M` | Validation failures return clear messages without exposing internals |
| `W10.05` | 10 | `M` | Spam and abuse controls on public forms (honeypot, rate limit, CAPTCHA, or similar) |
| `W10.06` | 10 | `M` | User values never concatenated into SQL, shell commands, file paths, or HTML |
| `W10.07` | 10 | `M` | User-supplied file names and paths cannot escape the intended folder (path traversal) |
| `W10.08` | 10 | `M` | Redirect targets taken from user input restricted to approved destinations (open redirect) |
| `W10.09` | 10 | `M` | Inputs normalised sensibly (trimmed, Unicode handled, email and phone checks not over-strict) |
| `W10.10` | 10 | `O` | Shared schema validation used on both front end and back end |
| `W10.11` | 10 | `O` | Rich text or Markdown handled with a vetted sanitiser |
| `W10.12` | 10 | `O` | Negative-case or fuzz tests for key forms |
| `W11.01` | 11 | `M` | Friendly 404 and 500 pages; no raw errors shown |
| `W11.02` | 11 | `M` | Errors logged with enough context to diagnose, and no secrets |
| `W11.03` | 11 | `M` | Form submissions fail safely: the user sees what happened and data is not silently lost |
| `W11.04` | 11 | `M` | Behaviour defined for when a third-party service is down (retry, queue, degrade, or message) |
| `W11.05` | 11 | `M` | Retries use backoff and a limit; no infinite loops |
| `W11.06` | 11 | `M` | Operations that can repeat (payments, webhooks, emails) are safe to repeat (idempotent) |
| `W11.07` | 11 | `M` | Background jobs have failure handling and visibility (alert or dead-letter queue) |
| `W11.08` | 11 | `O` | Maintenance-mode page |
| `W11.09` | 11 | `O` | Fallbacks or circuit breakers for key dependencies |
| `W11.10` | 11 | `O` | Failure drill in staging (switch off a dependency and observe) |
| `W11.11` | 11 | `O` | Reduced-function behaviour when offline |
| `W12.01` | 12 | `C:INTEGRATIONS` | Each service listed with purpose, account owner (client or agency), cost, and plan limits |
| `W12.02` | 12 | `C:INTEGRATIONS` | API keys stored as secrets, with the narrowest permissions the provider allows |
| `W12.03` | 12 | `C:INTEGRATIONS` | Tested in the provider's sandbox before production keys are used |
| `W12.04` | 12 | `C:INTEGRATIONS` | Rate limits and quotas handled |
| `W12.05` | 12 | `C:INTEGRATIONS` | Failure behaviour defined and tested |
| `W12.06` | 12 | `C:INTEGRATIONS` | Terms of service and data-processing effects checked (Legal decides acceptability) |
| `W12.07` | 12 | `C:INTEGRATIONS` | Where personal data is sent, the provider's data location and retention understood |
| `W12.08` | 12 | `C:INTEGRATIONS` | Exit path known: how to replace the provider or export from it |
| `W12.09` | 12 | `C:INTEGRATIONS` | Renewal dates and billing owner recorded |
| `W12.10` | 12 | `O` | Wrapper layer around each provider so replacing one stays contained |
| `W12.11` | 12 | `O` | Monitoring of integration error rates |
| `W13.01` | 13 | `C:PAY` | Hosted or tokenised checkout used, so card numbers never touch our servers |
| `W13.02` | 13 | `C:PAY` | Payment status confirmed by the provider's webhook, not by the browser redirect |
| `W13.03` | 13 | `C:PAY` | Duplicate payments and orders prevented (idempotency keys; disabling the button is not enough) |
| `W13.04` | 13 | `C:PAY` | Failed, cancelled, and pending payments handled with clear messages |
| `W13.05` | 13 | `C:PAY` | Refund and partial refund flow defined and tested |
| `W13.06` | 13 | `C:PAY` | Test-mode scenarios run before going live (success, decline, extra authentication, timeout) |
| `W13.07` | 13 | `C:PAY` | Live keys switched on and verified with a real low-value transaction at launch |
| `W13.08` | 13 | `C:PAY` | Amounts and currency handled precisely and shown consistently |
| `W13.09` | 13 | `C:PAY` | Settlement and reconciliation approach agreed with the client and Finance |
| `W13.10` | 13 | `C:PAY` | Tax, invoice, and receipt requirements identified (Finance and Legal decide; for example GST invoices for Indian clients) |
| `W13.11` | 13 | `C:SHOP` | Catalogue model covers variants, pricing, media, and stock |
| `W13.12` | 13 | `C:SHOP` | Inventory updates safe against overselling at the same moment |
| `W13.13` | 13 | `C:SHOP` | Cart persists sensibly and recalculates when prices change |
| `W13.14` | 13 | `C:SHOP` | Shipping, tax, and discount rules implemented from client-approved rules |
| `W13.15` | 13 | `C:SHOP` | Order lifecycle states defined (placed, paid, packed, shipped, delivered, cancelled, refunded) |
| `W13.16` | 13 | `C:SHOP` | Order confirmation and status messages sent and tested |
| `W13.17` | 13 | `C:SHOP` | Admin can view, search, and manage orders without database access |
| `W13.18` | 13 | `C:SHOP` | Guest versus account checkout decided |
| `W13.19` | 13 | `C:SHOP` | Fraud and abuse basics considered (rate limits, address checks, provider fraud tools) |
| `W13.20` | 13 | `C:SHOP` | Order records kept as long as the law requires (Legal and Finance decide) |
| `W13.21` | 13 | `C:SHOP` | Product pages carry unique metadata and structured data (see Section 17) |
| `W13.22` | 13 | `O` | Abandoned-cart messages (needs consent rules from Legal) |
| `W13.23` | 13 | `O` | Search, filtering, and sorting tuned for the catalogue size |
| `W13.24` | 13 | `O` | Reviews, wishlists, recommendations |
| `W14.01` | 14 | `C:EMAIL` | Transactional email sent through a reputable provider, not the web server's own mail |
| `W14.02` | 14 | `C:EMAIL` | SPF, DKIM, and DMARC records set for the sending domain and verified |
| `W14.03` | 14 | `C:EMAIL` | Sender and reply-to addresses set deliberately |
| `W14.04` | 14 | `C:EMAIL` | Forms that send email cannot be abused for header injection or spam relay |
| `W14.05` | 14 | `C:EMAIL` | Bounces and complaints handled |
| `W14.06` | 14 | `C:EMAIL` | Messages sent through a queue with retries |
| `W14.07` | 14 | `C:EMAIL` | Emails tested in major mail clients and checked for spam-folder delivery |
| `W14.08` | 14 | `C:EMAIL` | Unsubscribe and consent handled for marketing messages (Legal decides the rules) |
| `W14.09` | 14 | `C:EMAIL` | Messaging platform terms understood (for example WhatsApp Business template approval) |
| `W14.10` | 14 | `O` | Branded email templates tested across clients |
| `W14.11` | 14 | `O` | Dashboard or alerts on sending reputation |
| `W15.01` | 15 | `C:MULTILANG` | Text kept out of the code so it can be translated; layout tolerates longer text |
| `W15.02` | 15 | `C:MULTILANG` | UTF-8 used throughout (pages, database, emails) |
| `W15.03` | 15 | `C:MULTILANG` | Dates, numbers, and currency formatted per locale; time zones handled correctly |
| `W15.04` | 15 | `C:MULTILANG` | Language switcher and a fallback when a translation is missing |
| `W15.05` | 15 | `C:MULTILANG` | Translation workflow agreed: who provides and reviews translations |
| `W15.06` | 15 | `C:MULTILANG` | Currency conversion and rounding rules agreed with the client (Finance decides the rules) |
| `W15.07` | 15 | `O` | Right-to-left layout support |
| `W15.08` | 15 | `O` | Region-specific content, pricing, or legal pages |
| `W16.01` | 16 | `C:CMS` | CMS or platform choice recorded with reasons, and lock-in considered |
| `W16.02` | 16 | `C:CMS` | Content model matches how the client works |
| `W16.03` | 16 | `C:CMS` | Editor roles and permissions defined: what editors can and cannot change |
| `W16.04` | 16 | `C:CMS` | Draft and preview workflow tested |
| `W16.05` | 16 | `C:CMS` | Media upload sizes and image handling controlled |
| `W16.06` | 16 | `C:CMS` | Plugin, theme, and extension list kept minimal; each source trusted |
| `W16.07` | 16 | `C:CMS` | Update policy for CMS core and plugins defined (who updates, how often) |
| `W16.08` | 16 | `C:CMS` | Content migration planned and verified (counts, links, images) |
| `W16.09` | 16 | `C:CMS` | Content freeze period set before launch |
| `W16.10` | 16 | `C:CMS` | Content included in the backup plan |
| `W16.11` | 16 | `C:CMS` | Admin guide and training delivered at handover |
| `W16.12` | 16 | `O` | Staging environment for CMS changes |
| `W16.13` | 16 | `O` | Content review and approval workflow |
| `W17.01` | 17 | `M` | Staging and test sites blocked from search engines (login or noindex), and production confirmed not blocked at release |
| `W17.02` | 17 | `C:SEO` | Important content visible to crawlers (server-rendered or pre-rendered), not only after client-side JavaScript runs |
| `W17.03` | 17 | `C:SEO` | Unique, descriptive title and meta description on each page |
| `W17.04` | 17 | `C:SEO` | One main heading per page and a logical heading order |
| `W17.05` | 17 | `C:SEO` | Clean, stable URLs; one canonical version of each page; one preferred host (www or non-www, HTTPS) |
| `W17.06` | 17 | `C:SEO` | XML sitemap generated, listed in robots.txt, and submitted to search consoles |
| `W17.07` | 17 | `C:SEO` | robots.txt reviewed and not blocking needed resources |
| `W17.08` | 17 | `C:SEO` | Correct 404 or 410 status for missing pages (no "soft 404" pages) |
| `W17.09` | 17 | `C:SEO` | Image alt text and descriptive file names |
| `W17.10` | 17 | `C:SEO` | Mobile-friendly layout and acceptable Core Web Vitals (see Section 19) |
| `W17.11` | 17 | `C:SEO` | Social share tags (Open Graph, Twitter cards) |
| `W17.12` | 17 | `C:SEO` | Structured data where it fits (local business, product, article, FAQ), validated |
| `W17.13` | 17 | `C:SEO` | Internal links and breadcrumbs make pages reachable within a few clicks |
| `W17.14` | 17 | `C:SEO` | Duplicate content from URL parameters, filters, and pagination handled |
| `W17.15` | 17 | `C:SEO` | Search console accounts connected and owned by the client |
| `W17.16` | 17 | `C:MIGRATION` | 301 redirect map from every old URL to its new equivalent, tested before and after launch |
| `W17.17` | 17 | `C:MIGRATION` | High-traffic and ranking pages preserved or redirected; rankings and traffic monitored after launch |
| `W17.18` | 17 | `C:MULTILANG` | Language URL structure and hreflang set |
| `W17.19` | 17 | `O` | Local SEO data consistent (name, address, phone), coordinated with Marketing |
| `W17.20` | 17 | `O` | Rich-result testing |
| `W17.21` | 17 | `O` | Ongoing indexing and crawl-error monitoring |
| `W18.01` | 18 | `M` | Analytics approach agreed: what to measure and who owns the account |
| `W18.02` | 18 | `M` | Third-party tags inventoried: what loads, why, and who owns it |
| `W18.03` | 18 | `M` | Tracking events and conversions defined, and verified working after launch |
| `W18.04` | 18 | `C:PII` | Non-essential cookies and trackers load only after consent where the law requires it (Legal decides; Development implements) |
| `W18.05` | 18 | `C:PII` | Consent banner records the visitor's choice and lets them change it |
| `W18.06` | 18 | `C:PII` | No personal data (emails, names, IDs) sent to analytics or ad tools unless approved |
| `W18.07` | 18 | `C:PII` | Privacy notice matches the data actually collected and the tools actually used (Legal writes it) |
| `W18.08` | 18 | `C:PII` | Technical process exists for access and deletion requests (Legal defines the process) |
| `W18.09` | 18 | `O` | Tag manager for client-controlled tags, with limited access |
| `W18.10` | 18 | `O` | Server-side or privacy-friendly analytics |
| `W18.11` | 18 | `O` | Client dashboard with the agreed metrics |
| `W19.01` | 19 | `M` | Key pages measured on a mid-range mobile device over a normal network |
| `W19.02` | 19 | `M` | Core Web Vitals (loading, interactivity, visual stability) measured, with targets agreed with the client |
| `W19.03` | 19 | `M` | Images and video compressed and correctly sized, using modern formats where supported |
| `W19.04` | 19 | `M` | Text compression and caching headers enabled |
| `W19.05` | 19 | `M` | Render-blocking resources and heavy third-party scripts reduced |
| `W19.06` | 19 | `M` | Slow database queries and API calls found and fixed |
| `W19.07` | 19 | `C:SHOP` | Catalogue and search pages tested with realistic data volume |
| `W19.08` | 19 | `O` | CDN for static assets |
| `W19.09` | 19 | `O` | Performance budget enforced in the build pipeline |
| `W19.10` | 19 | `O` | Load test for expected peak traffic (campaign launch, sale) |
| `W19.11` | 19 | `O` | Real-user performance monitoring |
| `W20.01` | 20 | `M` | Ownership recorded for the domain, DNS, hosting, and each third-party account (client-owned or agency-owned) |
| `W20.02` | 20 | `M` | Registrar and DNS logins held by the right owner, with strong passwords and MFA |
| `W20.03` | 20 | `M` | DNS records documented (A, AAAA, CNAME, MX, TXT) |
| `W20.04` | 20 | `M` | TLS certificate valid and auto-renewing, with an alert if renewal fails |
| `W20.05` | 20 | `M` | HTTP to HTTPS redirect and one canonical host |
| `W20.06` | 20 | `M` | Email-related DNS records correct if the domain sends or receives email |
| `W20.07` | 20 | `M` | Domain and certificate expiry dates tracked |
| `W20.08` | 20 | `M` | Hosting sized for expected traffic, with known limits and costs |
| `W20.09` | 20 | `M` | Hosting region considered for latency and data-location rules |
| `W20.10` | 20 | `C:MIGRATION` | DNS TTL lowered before cutover, and the old host kept until the switch is proven |
| `W20.11` | 20 | `O` | CDN and DDoS protection |
| `W20.12` | 20 | `O` | Infrastructure defined as code |
| `W20.13` | 20 | `O` | Staging protected by a password |
| `W21.01` | 21 | `M` | Separate development, staging, and production environments |
| `W21.02` | 21 | `M` | Production differs from staging only by configuration |
| `W21.03` | 21 | `M` | All code in version control, with a README that explains setup |
| `W21.04` | 21 | `M` | Secrets held in environment variables or a secret manager; .env files and keys never committed |
| `W21.05` | 21 | `M` | Repository history scanned for secrets before handover |
| `W21.06` | 21 | `M` | Individual access for each person, no shared logins, and access removed when people leave |
| `W21.07` | 21 | `M` | Dependency versions locked (lockfile committed) |
| `W21.08` | 21 | `M` | Dependencies reviewed for licence and maintenance status; unneeded ones removed |
| `W21.09` | 21 | `M` | Reproducible build: a clean checkout builds and runs from the README steps |
| `W21.10` | 21 | `M` | Every change reviewed before reaching production (a second person, or a self-review checklist when working alone) |
| `W21.11` | 21 | `M` | Repository ownership decided, with the client's access or transfer plan recorded |
| `W21.12` | 21 | `O` | Automated checks on every change (lint, tests, build) |
| `W21.13` | 21 | `O` | Branch protection |
| `W21.14` | 21 | `O` | Automated dependency update tool |
| `W21.15` | 21 | `O` | Pre-commit hooks for secrets and formatting |
| `W21.16` | 21 | `O` | Preview deployments for each change |
| `W22.01` | 22 | `M` | Test plan derived from the acceptance criteria |
| `W22.02` | 22 | `M` | Critical business logic tested (pricing, permissions, payments, calculations) |
| `W22.03` | 22 | `M` | Critical user journeys tested end to end (contact form, sign-up and login, checkout, and so on) |
| `W22.04` | 22 | `M` | Tested on the agreed browsers, devices, and screen sizes |
| `W22.05` | 22 | `M` | Forms tested with valid, invalid, empty, very long, and unexpected input |
| `W22.06` | 22 | `M` | Accessibility checks run (automated checks plus a keyboard walkthrough) |
| `W22.07` | 22 | `M` | Basic security checks run (see Section 9) |
| `W22.08` | 22 | `M` | Redirects, 404 pages, and error pages tested |
| `W22.09` | 22 | `M` | Bugs recorded with severity; known issues listed and accepted by the client before launch |
| `W22.10` | 22 | `M` | Test data contains no real customer data |
| `W22.11` | 22 | `C:EMAIL` | Emails and notifications tested end to end |
| `W22.12` | 22 | `C:PAY` | Payment scenarios tested (see Section 13) |
| `W22.13` | 22 | `C:ACCOUNTS` | Permission tests: each role can do only what it should, including tampering with IDs |
| `W22.14` | 22 | `C:MIGRATION` | Redirect map and content parity tested against the old site |
| `W22.15` | 22 | `C:MULTITENANT` | Cross-tenant access tests |
| `W22.16` | 22 | `O` | Automated unit and integration tests beyond the critical logic |
| `W22.17` | 22 | `O` | Automated end-to-end tests for core journeys |
| `W22.18` | 22 | `O` | Load or stress test |
| `W22.19` | 22 | `O` | Regression run before every release |
| `W22.20` | 22 | `O` | Testing on real devices, not only emulators |
| `W22.21` | 22 | `O` | Exploratory testing by someone who did not build it |
| `W22.22` | 22 | `O` | Visual regression tests |
| `W23.01` | 23 | `M` | Client reviews on staging against the acceptance criteria |
| `W23.02` | 23 | `M` | Feedback rounds tracked; each item fixed, deferred, or rejected with a reason |
| `W23.03` | 23 | `M` | Client confirms content, legal pages, and contact details are correct |
| `W23.04` | 23 | `M` | Client confirms analytics, forms, and notifications reach the right inboxes and accounts |
| `W23.05` | 23 | `M` | New requests during acceptance logged as change requests (Project Delivery manages them) |
| `W23.06` | 23 | `M` | Written sign-off recorded before go-live |
| `W23.07` | 23 | `O` | Recorded demo or walkthrough for stakeholders who cannot attend |
| `W23.08` | 23 | `O` | Short pilot with a few real users |
| `W24.01` | 24 | `M` | Release checklist run on staging first |
| `W24.02` | 24 | `M` | Backup taken immediately before the release |
| `W24.03` | 24 | `M` | Migrations rehearsed on a copy of production data |
| `W24.04` | 24 | `M` | Rollback plan written and feasible within the release window |
| `W24.05` | 24 | `M` | Production configuration and secrets verified; test keys replaced by live keys (payments, email, analytics) |
| `W24.06` | 24 | `M` | Debug and test modes off; indexing allowed on production and robots.txt correct |
| `W24.07` | 24 | `M` | Smoke tests on production straight after deploy (home page, forms, login, checkout where they apply) |
| `W24.08` | 24 | `M` | Monitoring and alerts active before the launch is announced |
| `W24.09` | 24 | `M` | Release version tagged and change notes written |
| `W24.10` | 24 | `M` | A named person watching the site closely for the first days after launch |
| `W24.11` | 24 | `C:SEO` | Sitemap submitted and canonical host verified |
| `W24.12` | 24 | `C:MIGRATION` | Redirect map live and verified; DNS cutover checked from several locations |
| `W24.13` | 24 | `O` | Release in a low-traffic window, with the client informed |
| `W24.14` | 24 | `O` | Canary or blue-green release, or feature flags |
| `W24.15` | 24 | `O` | Automated deployment pipeline with one-step rollback |
| `W24.16` | 24 | `O` | Cache purge and warm-up plan |
| `W25.01` | 25 | `M` | Uptime monitoring with alerts that reach a real person |
| `W25.02` | 25 | `M` | Error tracking or log access to diagnose issues |
| `W25.03` | 25 | `M` | Backups automated, stored separately from the live system, and restore proven by a test |
| `W25.04` | 25 | `M` | Written steps to rebuild the system from scratch |
| `W25.05` | 25 | `M` | Domain, SSL, hosting, and plugin renewal dates tracked with reminders |
| `W25.06` | 25 | `M` | Alert recipients and escalation contacts written down |
| `W25.07` | 25 | `M` | Security-update process defined for the platform and dependencies |
| `W25.08` | 25 | `M` | Log retention and access limits defined; logs hold no secrets |
| `W25.09` | 25 | `C:INTEGRATIONS` | Third-party outages and quota alerts monitored |
| `W25.10` | 25 | `O` | Performance and cloud-cost monitoring with alerts |
| `W25.11` | 25 | `O` | Status page for clients |
| `W25.12` | 25 | `O` | Automated checks of key journeys in production |
| `W25.13` | 25 | `O` | Disaster-recovery rehearsal |
| `W26.01` | 26 | `M` | Overview of how the system works (components, data flow, hosting) |
| `W26.02` | 26 | `M` | Setup, run, build, and deploy instructions that someone else has followed successfully |
| `W26.03` | 26 | `M` | Configuration reference: names and purposes of settings, never secret values |
| `W26.04` | 26 | `M` | List of all accounts and services: purpose, owner, renewal and cost, where access is held |
| `W26.05` | 26 | `M` | Credentials transferred through a secure channel, then rotated after the transfer |
| `W26.06` | 26 | `M` | Source code and repository access transferred as agreed |
| `W26.07` | 26 | `M` | Backup and restore procedure documented |
| `W26.08` | 26 | `M` | Known issues, limitations, and technical debt listed |
| `W26.09` | 26 | `M` | Key technical decisions recorded |
| `W26.10` | 26 | `M` | Admin or user guide covering the client's day-to-day tasks |
| `W26.11` | 26 | `M` | What support is included after launch stated (Project Delivery owns the terms) |
| `W26.12` | 26 | `M` | Handover session held and sign-off recorded |
| `W26.13` | 26 | `C:PUBLICAPI` | API reference documented |
| `W26.14` | 26 | `C:DB` | Database schema or entity diagram documented |
| `W26.15` | 26 | `O` | Short video walkthrough |
| `W26.16` | 26 | `O` | Architecture diagram kept in the repository |
| `W26.17` | 26 | `O` | Troubleshooting guide for common issues |
| `W26.18` | 26 | `O` | List of open-source licences in use (Legal owns licensing decisions) |
| `W27.01` | 27 | `M` | Bug-fix intake and severity levels agreed for the warranty or support period (terms owned by Project Delivery and Sales) |
| `W27.02` | 27 | `M` | Regular security and dependency updates scheduled |
| `W27.03` | 27 | `M` | Backups and restores verified on a schedule |
| `W27.04` | 27 | `M` | Renewals tracked (domain, SSL, hosting, plugins, API plans) |
| `W27.05` | 27 | `M` | Monitoring reviewed periodically |
| `W27.06` | 27 | `M` | When the engagement ends: agency access to client systems revoked, shared credentials rotated, final backup delivered |
| `W27.07` | 27 | `C:PII` | Client data returned or deleted as the agreement says, with deletion confirmed in writing (Legal decides the terms) |
| `W27.08` | 27 | `O` | Periodic health report to the client (uptime, updates applied, issues) |
| `W27.09` | 27 | `O` | Technical debt reviewed at set intervals |
| `W27.10` | 27 | `O` | Post-project review: what to reuse and what to improve |
| `W28.01` | 28 | `C:AI` | Provider terms reviewed: data retention, training on our data, data location (Legal decides acceptability) |
| `W28.02` | 28 | `C:AI` | API keys held server-side only; usage limits and cost caps set |
| `W28.03` | 28 | `C:AI` | User input and retrieved documents treated as untrusted (prompt injection considered) |
| `W28.04` | 28 | `C:AI` | Model or agent given only the permissions and tools it needs; sensitive actions need human approval |
| `W28.05` | 28 | `C:AI` | Model output never trusted for security decisions, and escaped or sanitised before display |
| `W28.06` | 28 | `C:AI` | Personal and client data minimised in prompts; sensitive prompts not logged unless needed and agreed |
| `W28.07` | 28 | `C:AI` | Behaviour defined for when the model is wrong, slow, or unavailable (fallback, message, human handoff) |
| `W28.08` | 28 | `C:AI` | Quality tested on a representative set of real questions before launch |
| `W28.09` | 28 | `C:AI` | Users told clearly when they are talking to an AI, and its limits are visible where it matters |
| `W28.10` | 28 | `C:AI` | Where answers come from stored documents: each client's or tenant's data isolated and tested, with a data-refresh process |
| `W28.11` | 28 | `C:AI` | Model version pinned and deprecation dates tracked |
| `W28.12` | 28 | `O` | Automated evaluation set re-run on every prompt or model change |
| `W28.13` | 28 | `O` | Content moderation or abuse filters |
| `W28.14` | 28 | `O` | Cost and latency dashboard |
| `W28.15` | 28 | `O` | Fallback to a second provider |
| `W29.01` | 29 | `M` | No client secrets, credentials, or personal data pasted into AI tools unless the agency's rules and the client's terms allow it |
| `W29.02` | 29 | `M` | AI-generated code reviewed like any other code, with extra care for authentication, payments, security, and data access |
| `W29.03` | 29 | `M` | Packages suggested by AI checked to exist, be maintained, and be the intended library (AI tools sometimes suggest non-existent or look-alike packages) |
| `W29.04` | 29 | `M` | Generated code tested; copied snippets checked for licence problems |
| `W29.05` | 29 | `O` | Shared instruction file describing the project's conventions for AI tools |
| `W29.06` | 29 | `O` | Note of where AI materially shaped design decisions |
