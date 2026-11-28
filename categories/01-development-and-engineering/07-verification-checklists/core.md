---
title: "Core Verification Checklist (CORE)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../03-delivery-lifecycle/README.md"
  - "../04-engineering-standards/README.md"
  - "../01-engineering-governance/project-risk-and-tailoring.md"
---

# Core Verification Checklist (`CORE`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies to:** Every engineering project, tailored by **Risk Tier** ([`project-risk-and-tailoring.md`](../01-engineering-governance/project-risk-and-tailoring.md)) or **Situational Overlay** ([`./overlays/README.md`](./overlays/README.md)). Copy this file into the project alongside active [`modules/`](./README.md#4-flag-registry-global-non-colliding) and [`types/`](./README.md#5-file-inventory-stage-1).

### Risk-Tier Selector (Choose One Before Ticking Items)
- [ ] **Tier 1 — Lightweight** *(brochure sites, simple internal tools, low-risk MVPs)*: Only `CORE-SEC` (M items), `CORE-VAL` (M items), `CORE-HST` (M items), `CORE-ENV` (M items), `CORE-RLS` (M items), `CORE-REQ.01`–`03`/`.16`/`.18`, and `CORE-DOC.01`–`03` remain mandatory (**M**). All `CORE-EST`, `CORE-ARC`, `CORE-REL`, `CORE-UAT`, `CORE-OPS`, `CORE-MNT`, `CORE-AID`, and remaining `CORE-REQ`/`CORE-DOC` items downgrade to **O** (skip without `N/A` paperwork).
- [ ] **Tier 2 — Standard** *(production web apps, B2B SaaS S1–S2, mobile apps, APIs, active integrations)*: All **M** and active **C:FLAG** items apply.
- [ ] **Tier 3 — High-Risk / Enterprise** *(regulated data, multi-tenant S3, high-volume payments, autonomous AI agents)*: All **M**, active **C:FLAG**, and elevated security/audit/recovery checks apply.
- **Overlay Override:** If `HOTFIX` ([`overlays/hotfix.md`](./overlays/hotfix.md)), `PROTOTYPE` ([`overlays/prototype.md`](./overlays/prototype.md)), or `CLIENT-EXIT` ([`overlays/client-exit.md`](./overlays/client-exit.md)) is active, **use that overlay instead of this full 202-item file**.

### Core Profile Flags
- [ ] **MIGRATION** - replaces or migrates an existing live system (`CORE-REQ.17`, `CORE-HST.10`, `CORE-RLS.11`, plus `CORE-T*`)
- [ ] **PII** - collects or stores personal data (`CORE-REQ.18`, `CORE-MNT.07`)
- [ ] **INTEGRATIONS** - uses third-party APIs or services (`CORE-HST.01`, plus `MOD-INT`)

---

## 1. Requirements and Scope (`CORE-REQ`)

Verifies that business goals, roles, explicit in/out-of-scope lists, testable requirements, NFRs, acceptance criteria, data sensitivity, third-party dependencies, constraints, assumptions, and change rules are agreed before build begins. Prevents scope creep, late rework, and UAT disputes.

**Source playbooks:** [`02-discovery-and-requirements.md`](../03-delivery-lifecycle/02-discovery-and-requirements.md) (Sec 2), [`01-technical-intake-and-handoff.md`](../03-delivery-lifecycle/01-technical-intake-and-handoff.md) (Sec 2), [`validation-across-lifecycle.md`](../04-engineering-standards/validation-across-lifecycle.md) (Sec 1).

- [ ] **M** `CORE-REQ.01` Business goal and success measures written in plain language - [criteria](./criteria/core-req.md#core-req01)
- [ ] **M** `CORE-REQ.02` Users and roles identified, with their main journeys - [criteria](./criteria/core-req.md#core-req02)
- [ ] **M** `CORE-REQ.03` Scope written as in-scope and out-of-scope lists, agreed with the client - [criteria](./criteria/core-req.md#core-req03)
- [ ] **M** `CORE-REQ.04` Functional requirements listed as individual, testable items - [criteria](./criteria/core-req.md#core-req04)
- [ ] **M** `CORE-REQ.05` Non-functional requirements stated: performance, security, accessibility, browser and device support, availability, SEO, languages - [criteria](./criteria/core-req.md#core-req05)
- [ ] **M** `CORE-REQ.06` Acceptance criteria written for each major feature - [criteria](./criteria/core-req.md#core-req06)
- [ ] **M** `CORE-REQ.07` Data to be collected or stored listed, with its sensitivity (personal, financial, confidential) - [criteria](./criteria/core-req.md#core-req07)
- [ ] **M** `CORE-REQ.08` Third-party services and integrations the project needs listed - [criteria](./criteria/core-req.md#core-req08)
- [ ] **M** `CORE-REQ.09` Content inventory: what content exists, who supplies it, and by when - [criteria](./criteria/core-req.md#core-req09)
- [ ] **M** `CORE-REQ.10` Client-side dependencies listed (assets, access, approvals, content) with dates - [criteria](./criteria/core-req.md#core-req10)
- [ ] **M** `CORE-REQ.11` Constraints recorded: budget, deadline, existing systems, hosting rules, brand rules - [criteria](./criteria/core-req.md#core-req11)
- [ ] **M** `CORE-REQ.12` Assumptions written down and confirmed with the client; unconfirmed ones logged as risks - [criteria](./criteria/core-req.md#core-req12)
- [ ] **M** `CORE-REQ.13` Priorities set (must / should / could) so cuts can be made when time runs short - [criteria](./criteria/core-req.md#core-req13)
- [ ] **M** `CORE-REQ.14` Requirements reviewed with the client before the build, using wireframes or a prototype where helpful (early validation) - [criteria](./criteria/core-req.md#core-req14)
- [ ] **M** `CORE-REQ.15` Change handling agreed: how new requests are recorded and who decides (Project Delivery owns the process) - [criteria](./criteria/core-req.md#core-req15)
- [ ] **M** `CORE-REQ.16` "Definition of done" agreed for the project - [criteria](./criteria/core-req.md#core-req16)
- [ ] **C:MIGRATION** `CORE-REQ.17` Existing site audited: URLs, content, integrations, traffic, ranking pages, forms, and what must be preserved - [criteria](./criteria/core-req.md#core-req17)
- [ ] **C:PII** `CORE-REQ.18` Privacy and legal needs identified early; Legal decides the rules (consent, retention, cross-border data) - [criteria](./criteria/core-req.md#core-req18)
- [ ] **O** `CORE-REQ.19` Each requirement traceable to the test that proves it - [criteria](./criteria/core-req.md#core-req19)
- [ ] **O** `CORE-REQ.20` Competitor or reference sites reviewed for expected features - [criteria](./criteria/core-req.md#core-req20)
- [ ] **O** `CORE-REQ.21` Success measures have a baseline (current traffic, conversion, load time) to compare against - [criteria](./criteria/core-req.md#core-req21)

---

## 2. Feasibility, Estimation and Planning Inputs (`CORE-EST`)

Verifies that technical risks are surfaced, unknowns are spiked, effort estimates are given as ranges with assumptions, API limits and running costs are handed to Finance/Sales, and skills/milestones are mapped. Prevents underpriced fixed-fee builds and mid-project surprises.

**Source playbooks:** [`05-feasibility-estimation-and-planning.md`](../03-delivery-lifecycle/05-feasibility-estimation-and-planning.md) (Sec 2), [`prototypes-and-proofs-of-concept.md`](../05-engagement-patterns/prototypes-and-proofs-of-concept.md) (Sec 2).

- [ ] **M** `CORE-EST.01` Technical risks and unknowns listed - [criteria](./criteria/core-est.md#core-est01)
- [ ] **M** `CORE-EST.02` Uncertain parts proven with a small spike or prototype before committing - [criteria](./criteria/core-est.md#core-est02)
- [ ] **M** `CORE-EST.03` Effort estimated as a range with stated assumptions, not a single number - [criteria](./criteria/core-est.md#core-est03)
- [ ] **M** `CORE-EST.04` Third-party limits checked: API quotas, rate limits, plan restrictions, pricing - [criteria](./criteria/core-est.md#core-est04)
- [ ] **M** `CORE-EST.05` Skills needed identified and gaps named (People and Operations handle staffing) - [criteria](./criteria/core-est.md#core-est05)
- [ ] **M** `CORE-EST.06` Running costs of infrastructure and services estimated and passed to Finance and Sales - [criteria](./criteria/core-est.md#core-est06)
- [ ] **M** `CORE-EST.07` Work split into milestones with technical dependencies visible - [criteria](./criteria/core-est.md#core-est07)
- [ ] **O** `CORE-EST.08` Build-vs-buy compared for large components (CMS, auth, search, payments) - [criteria](./criteria/core-est.md#core-est08)
- [ ] **O** `CORE-EST.09` Estimate compared with actuals from a similar past project - [criteria](./criteria/core-est.md#core-est09)

---

## 3. Architecture and System Design (`CORE-ARC`)

Verifies right-sized architecture, recorded stack rationale, rendering/hosting choices, component boundaries, data model, auth approach, third-party failure boundaries, environments, client maintainability, and data export routes. Prevents premature over-engineering and vendor lock-in.

**Source playbooks:** [`architecture-and-technical-decisions.md`](../04-engineering-standards/architecture-and-technical-decisions.md) (Sec 2), [`system-architecture-styles-and-patterns.md`](../04-engineering-standards/system-architecture-styles-and-patterns.md) (Sec 2), [`04-experience-and-solution-design.md`](../03-delivery-lifecycle/04-experience-and-solution-design.md) (Sec 2).

- [ ] **M** `CORE-ARC.01` Architecture is the simplest one that meets the requirements, with a one-line reason (right-sized) - [criteria](./criteria/core-arc.md#core-arc01)
- [ ] **M** `CORE-ARC.02` Technology stack chosen and the reasons recorded in a decision note - [criteria](./criteria/core-arc.md#core-arc02)
- [ ] **M** `CORE-ARC.03` Rendering approach chosen (static, server-rendered, client-rendered, or mixed), with SEO and performance effects considered - [criteria](./criteria/core-arc.md#core-arc03)
- [ ] **M** `CORE-ARC.04` Hosting approach chosen and documented - [criteria](./criteria/core-arc.md#core-arc04)
- [ ] **M** `CORE-ARC.05` Major components and their responsibilities described - [criteria](./criteria/core-arc.md#core-arc05)
- [ ] **M** `CORE-ARC.06` Data model drafted and reviewed against the requirements - [criteria](./criteria/core-arc.md#core-arc06)
- [ ] **M** `CORE-ARC.07` Authentication and authorization approach decided, if any - [criteria](./criteria/core-arc.md#core-arc07)
- [ ] **M** `CORE-ARC.08` Third-party boundaries defined: what happens when each service is slow or down - [criteria](./criteria/core-arc.md#core-arc08)
- [ ] **M** `CORE-ARC.09` Environments planned (development, staging, production) - [criteria](./criteria/core-arc.md#core-arc09)
- [ ] **M** `CORE-ARC.10` The client's ability to maintain the result considered (skills, platform popularity, documentation) - [criteria](./criteria/core-arc.md#core-arc10)
- [ ] **M** `CORE-ARC.11` Vendor lock-in and data export routes noted - [criteria](./criteria/core-arc.md#core-arc11)
- [ ] **O** `CORE-ARC.12` Simple architecture diagram - [criteria](./criteria/core-arc.md#core-arc12)
- [ ] **O** `CORE-ARC.13` Lightweight design review by a second person before the build - [criteria](./criteria/core-arc.md#core-arc13)
- [ ] **O** `CORE-ARC.14` Reuse of an existing reference architecture or starter project - [criteria](./criteria/core-arc.md#core-arc14)
- [ ] **O** `CORE-ARC.15` Expected growth noted, with the point where the design would need to change - [criteria](./criteria/core-arc.md#core-arc15)

---

## 4. Security (`CORE-SEC`)

Verifies HTTPS enforcement, OWASP Top 10 review, parameterized queries, output encoding, security headers, secure cookie attributes, secret hygiene, CVE scanning, access restriction, production hardening, stack-trace suppression, SSRF consideration, PII protection, and pre-launch security tests. *(Feature-specific CSRF and upload security live in `MOD-AUTH` and `MOD-UPL`.)*

**Source playbooks:** [`security-and-privacy-engineering.md`](../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2–5), [`environments-configuration-and-secrets.md`](../04-engineering-standards/environments-configuration-and-secrets.md) (Sec 2), [`dependencies-and-software-supply-chain.md`](../04-engineering-standards/dependencies-and-software-supply-chain.md) (Sec 2).

- [ ] **M** `CORE-SEC.01` Whole site served over HTTPS; HTTP redirects to HTTPS - [criteria](./criteria/core-sec.md#core-sec01)
- [ ] **M** `CORE-SEC.02` Reviewed against the current OWASP Top 10 risk categories, noting how each is handled or why it does not apply - [criteria](./criteria/core-sec.md#core-sec02)
- [ ] **M** `CORE-SEC.03` Database queries parameterised; no SQL built by string concatenation - [criteria](./criteria/core-sec.md#core-sec03)
- [ ] **M** `CORE-SEC.04` Output encoded to prevent cross-site scripting; user-supplied HTML sanitised if allowed at all - [criteria](./criteria/core-sec.md#core-sec04)
- [ ] **M** `CORE-SEC.05` Security headers set (content security policy where feasible, content-type sniffing off, clickjacking protection, referrer policy) - [criteria](./criteria/core-sec.md#core-sec05)
- [ ] **M** `CORE-SEC.06` Cookies marked Secure and, where possible, HttpOnly, with a SameSite value - [criteria](./criteria/core-sec.md#core-sec06)
- [ ] **M** `CORE-SEC.07` Secrets kept out of the repository and client code; any leaked secret rotated - [criteria](./criteria/core-sec.md#core-sec07)
- [ ] **M** `CORE-SEC.08` Dependencies scanned for known vulnerabilities; critical ones fixed before launch - [criteria](./criteria/core-sec.md#core-sec08)
- [ ] **M** `CORE-SEC.09` Admin, database, and server access restricted; unused accounts, ports, and services closed - [criteria](./criteria/core-sec.md#core-sec09)
- [ ] **M** `CORE-SEC.10` Default credentials, sample data, debug mode, and test endpoints removed from production - [criteria](./criteria/core-sec.md#core-sec10)
- [ ] **M** `CORE-SEC.11` Error messages and stack traces hidden from users - [criteria](./criteria/core-sec.md#core-sec11)
- [ ] **M** `CORE-SEC.12` Server-side request forgery (SSRF) considered wherever the server fetches user-supplied URLs - [criteria](./criteria/core-sec.md#core-sec12)
- [ ] **M** `CORE-SEC.13` Personal data minimised and protected in transit and at rest - [criteria](./criteria/core-sec.md#core-sec13)
- [ ] **M** `CORE-SEC.14` Basic security testing done before launch (authentication, forms, access control, headers) - [criteria](./criteria/core-sec.md#core-sec14)
- [ ] **O** `CORE-SEC.15` Automated security scanning in the build pipeline (dependencies, secrets, static analysis) - [criteria](./criteria/core-sec.md#core-sec15)
- [ ] **O** `CORE-SEC.16` WAF or CDN-level protection, and bot protection on public forms - [criteria](./criteria/core-sec.md#core-sec16)
- [ ] **O** `CORE-SEC.17` Threat-model session: list assets, attackers, and abuse cases - [criteria](./criteria/core-sec.md#core-sec17)
- [ ] **O** `CORE-SEC.18` Vulnerability reporting contact (security.txt) - [criteria](./criteria/core-sec.md#core-sec18)
- [ ] **O** `CORE-SEC.19` Subresource integrity for third-party scripts - [criteria](./criteria/core-sec.md#core-sec19)
- [ ] **O** `CORE-SEC.20` Independent penetration test for high-risk projects - [criteria](./criteria/core-sec.md#core-sec20)

---

## 5. Input Validation (`CORE-VAL`)

Verifies that all untrusted input channels are identified, validated server-side with allow-lists, protected against injection, path traversal, open redirects, and spam/abuse, and normalized cleanly. Prevents injection exploits, spam floods, and silent validation bypasses.

**Source playbooks:** [`validation-across-lifecycle.md`](../04-engineering-standards/validation-across-lifecycle.md) (Sec 2–5), [`security-and-privacy-engineering.md`](../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2).

- [ ] **M** `CORE-VAL.01` Every input channel identified (forms, URL parameters, headers, cookies, uploads, API bodies, webhooks, imports) - [criteria](./criteria/core-val.md#core-val01)
- [ ] **M** `CORE-VAL.02` Server-side validation on every input: type, length, format, allowed values, using allow-lists where possible - [criteria](./criteria/core-val.md#core-val02)
- [ ] **M** `CORE-VAL.03` Client-side validation treated as a convenience only - [criteria](./criteria/core-val.md#core-val03)
- [ ] **M** `CORE-VAL.04` Validation failures return clear messages without exposing internals - [criteria](./criteria/core-val.md#core-val04)
- [ ] **M** `CORE-VAL.05` Spam and abuse controls on public forms (honeypot, rate limit, CAPTCHA, or similar) - [criteria](./criteria/core-val.md#core-val05)
- [ ] **M** `CORE-VAL.06` User values never concatenated into SQL, shell commands, file paths, or HTML - [criteria](./criteria/core-val.md#core-val06)
- [ ] **M** `CORE-VAL.07` User-supplied file names and paths cannot escape the intended folder (path traversal) - [criteria](./criteria/core-val.md#core-val07)
- [ ] **M** `CORE-VAL.08` Redirect targets taken from user input restricted to approved destinations (open redirect) - [criteria](./criteria/core-val.md#core-val08)
- [ ] **M** `CORE-VAL.09` Inputs normalised (trimmed, Unicode handled, email and phone checks allow valid international formats) - [criteria](./criteria/core-val.md#core-val09)
- [ ] **O** `CORE-VAL.10` Shared schema validation used on both front end and back end - [criteria](./criteria/core-val.md#core-val10)
- [ ] **O** `CORE-VAL.11` Rich text or Markdown handled with a vetted sanitiser - [criteria](./criteria/core-val.md#core-val11)
- [ ] **O** `CORE-VAL.12` Negative-case or fuzz tests for key forms - [criteria](./criteria/core-val.md#core-val12)

---

## 6. Error Handling and Reliability (`CORE-REL`)

Verifies friendly error pages, secret-free diagnostic logging, safe form failure handling, third-party degradation behavior, bounded backoff retries, idempotent mutations, and background job dead-letter visibility. Prevents silent data loss, retry storms, and double-executed side effects.

**Source playbooks:** [`reliability-and-resilience.md`](../04-engineering-standards/reliability-and-resilience.md) (Sec 2–4), [`observability-and-operational-readiness.md`](../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2).

- [ ] **M** `CORE-REL.01` Friendly 404 and 500 pages; no raw errors shown - [criteria](./criteria/core-rel.md#core-rel01)
- [ ] **M** `CORE-REL.02` Errors logged with enough context to diagnose, and no secrets - [criteria](./criteria/core-rel.md#core-rel02)
- [ ] **M** `CORE-REL.03` Form submissions fail safely: the user sees what happened and data is not silently lost - [criteria](./criteria/core-rel.md#core-rel03)
- [ ] **M** `CORE-REL.04` Behaviour defined for when a third-party service is down (retry, queue, degrade, or message) - [criteria](./criteria/core-rel.md#core-rel04)
- [ ] **M** `CORE-REL.05` Retries use backoff and a limit; no infinite loops - [criteria](./criteria/core-rel.md#core-rel05)
- [ ] **M** `CORE-REL.06` Operations that can repeat (payments, webhooks, emails) are safe to repeat (idempotent) - [criteria](./criteria/core-rel.md#core-rel06)
- [ ] **M** `CORE-REL.07` Background jobs have failure handling and visibility (alert or dead-letter queue) - [criteria](./criteria/core-rel.md#core-rel07)
- [ ] **O** `CORE-REL.08` Maintenance-mode page - [criteria](./criteria/core-rel.md#core-rel08)
- [ ] **O** `CORE-REL.09` Fallbacks or circuit breakers for key dependencies - [criteria](./criteria/core-rel.md#core-rel09)
- [ ] **O** `CORE-REL.10` Failure drill in staging (switch off a dependency and observe) - [criteria](./criteria/core-rel.md#core-rel10)
- [ ] **O** `CORE-REL.11` Reduced-function behaviour when offline - [criteria](./criteria/core-rel.md#core-rel11)

---

## 7. Domain, DNS, SSL and Hosting (`CORE-HST`)

Verifies recorded account ownership, MFA-protected registrar/DNS custody, documented DNS records, auto-renewing TLS, canonical HTTPS routing, email DNS records, expiry tracking, hosting sizing/region, and migration TTL cutover. Prevents expired certificates, hijacked domains, and unbudgeted hosting custody.

**Source playbooks:** [`cloud-and-platform-engineering.md`](../02-service-specialties/cloud-and-platform-engineering.md) (Sec 2), [`api-and-integration-engineering.md`](../04-engineering-standards/api-and-integration-engineering.md) (Sec 2), [`open-questions.md`](../open-questions.md) (`ENG-Q02`, `ENG-Q09`).

- [ ] **M** `CORE-HST.01` Ownership recorded for the domain, DNS, hosting, and each third-party account (client-owned or agency-owned) - [criteria](./criteria/core-hst.md#core-hst01)
- [ ] **M** `CORE-HST.02` Registrar and DNS logins held by the right owner, with strong passwords and MFA - [criteria](./criteria/core-hst.md#core-hst02)
- [ ] **M** `CORE-HST.03` DNS records documented (A, AAAA, CNAME, MX, TXT) - [criteria](./criteria/core-hst.md#core-hst03)
- [ ] **M** `CORE-HST.04` TLS certificate valid and auto-renewing, with an alert if renewal fails - [criteria](./criteria/core-hst.md#core-hst04)
- [ ] **M** `CORE-HST.05` HTTP to HTTPS redirect and one canonical host - [criteria](./criteria/core-hst.md#core-hst05)
- [ ] **M** `CORE-HST.06` Email-related DNS records correct if the domain sends or receives email - [criteria](./criteria/core-hst.md#core-hst06)
- [ ] **M** `CORE-HST.07` Domain and certificate expiry dates tracked - [criteria](./criteria/core-hst.md#core-hst07)
- [ ] **M** `CORE-HST.08` Hosting sized for expected traffic, with known limits and costs - [criteria](./criteria/core-hst.md#core-hst08)
- [ ] **M** `CORE-HST.09` Hosting region considered for latency and data-location rules - [criteria](./criteria/core-hst.md#core-hst09)
- [ ] **C:MIGRATION** `CORE-HST.10` DNS TTL lowered before cutover, and the old host kept until the switch is proven - [criteria](./criteria/core-hst.md#core-hst10)
- [ ] **O** `CORE-HST.11` CDN and DDoS protection - [criteria](./criteria/core-hst.md#core-hst11)
- [ ] **O** `CORE-HST.12` Infrastructure defined as code - [criteria](./criteria/core-hst.md#core-hst12)
- [ ] **O** `CORE-HST.13` Staging protected by a password - [criteria](./criteria/core-hst.md#core-hst13)

---

## 8. Environments, Source Control, Secrets and Dependencies (`CORE-ENV`)

Verifies environment separation and parity, Git version control and setup READMEs, secret management and Git history scans, individual access revocation, locked/vetted dependencies, reproducible builds, peer/self review, and repo ownership transfer plans. Prevents credential leaks, "works on my machine" setups, and lingering ex-contributor access.

**Source playbooks:** [`source-control-and-change-integration.md`](../04-engineering-standards/source-control-and-change-integration.md) (Sec 2), [`environments-configuration-and-secrets.md`](../04-engineering-standards/environments-configuration-and-secrets.md) (Sec 2), [`dependencies-and-software-supply-chain.md`](../04-engineering-standards/dependencies-and-software-supply-chain.md) (Sec 2), [`code-quality-and-review.md`](../04-engineering-standards/code-quality-and-review.md) (Sec 2).

- [ ] **M** `CORE-ENV.01` Separate development, staging, and production environments - [criteria](./criteria/core-env.md#core-env01)
- [ ] **M** `CORE-ENV.02` Production differs from staging only by configuration - [criteria](./criteria/core-env.md#core-env02)
- [ ] **M** `CORE-ENV.03` All code in version control, with a README that explains setup - [criteria](./criteria/core-env.md#core-env03)
- [ ] **M** `CORE-ENV.04` Secrets held in environment variables or a secret manager; .env files and keys never committed - [criteria](./criteria/core-env.md#core-env04)
- [ ] **M** `CORE-ENV.05` Repository history scanned for secrets before handover - [criteria](./criteria/core-env.md#core-env05)
- [ ] **M** `CORE-ENV.06` Individual access for each person, no shared logins, and access removed when people leave - [criteria](./criteria/core-env.md#core-env06)
- [ ] **M** `CORE-ENV.07` Dependency versions locked (lockfile committed) - [criteria](./criteria/core-env.md#core-env07)
- [ ] **M** `CORE-ENV.08` Dependencies reviewed for licence and maintenance status; unneeded ones removed - [criteria](./criteria/core-env.md#core-env08)
- [ ] **M** `CORE-ENV.09` Reproducible build: a clean checkout builds and runs from the README steps - [criteria](./criteria/core-env.md#core-env09)
- [ ] **M** `CORE-ENV.10` Every change reviewed before reaching production (a second person, or a self-review checklist when working alone) - [criteria](./criteria/core-env.md#core-env10)
- [ ] **M** `CORE-ENV.11` Repository ownership decided, with the client's access or transfer plan recorded - [criteria](./criteria/core-env.md#core-env11)
- [ ] **O** `CORE-ENV.12` Automated checks on every change (lint, tests, build) - [criteria](./criteria/core-env.md#core-env12)
- [ ] **O** `CORE-ENV.13` Branch protection - [criteria](./criteria/core-env.md#core-env13)
- [ ] **O** `CORE-ENV.14` Automated dependency update tool - [criteria](./criteria/core-env.md#core-env14)
- [ ] **O** `CORE-ENV.15` Pre-commit hooks for secrets and formatting - [criteria](./criteria/core-env.md#core-env15)
- [ ] **O** `CORE-ENV.16` Preview deployments for each change - [criteria](./criteria/core-env.md#core-env16)

---

## 9. Testing and QA (`CORE-TST` -> Pointer to `CORE-T*`)

> [!IMPORTANT]
> **Single Mandatory Testing Gate:** All Core Testing checks live in [`./testing/core-testing-checklist.md`](./testing/core-testing-checklist.md) (`CORE-TSTR` through `CORE-TROL`, 71 items with 1-to-1 criteria). Do **not** duplicate testing checks here. Feature-specific tests live in `MOD-AUTH`, `MOD-PAY`, `MOD-MSG`, and `MOD-MTN`, and project-type tests live in `types/*.md`.

- **Tier 1 (Lightweight) & Overlays:** Use [`./testing/testing-matrix.md`](./testing/testing-matrix.md) (`PROTOTYPE` / lightweight column) or [`./overlays/hotfix.md`](./overlays/hotfix.md) (`OVR-HFX.07`) instead of the full 71-item `CORE-T*` suite.

---

## 10. Client Validation and Acceptance (`CORE-UAT`)

Verifies staging UAT against acceptance criteria, tracked feedback resolution, client confirmation of copy/legal pages/notifications, formal change-request routing, and written go-live sign-off. Prevents post-launch disputes and unpaid UAT churn.

**Source playbooks:** [`08-verification-and-client-acceptance.md`](../03-delivery-lifecycle/08-verification-and-client-acceptance.md) (Sec 2), [`validation-across-lifecycle.md`](../04-engineering-standards/validation-across-lifecycle.md) (Sec 1 & 2).

- [ ] **M** `CORE-UAT.01` Client reviews on staging against the acceptance criteria - [criteria](./criteria/core-uat.md#core-uat01)
- [ ] **M** `CORE-UAT.02` Feedback rounds tracked; each item fixed, deferred, or rejected with a reason - [criteria](./criteria/core-uat.md#core-uat02)
- [ ] **M** `CORE-UAT.03` Client confirms content, legal pages, and contact details are correct - [criteria](./criteria/core-uat.md#core-uat03)
- [ ] **M** `CORE-UAT.04` Client confirms analytics, forms, and notifications reach the right inboxes and accounts - [criteria](./criteria/core-uat.md#core-uat04)
- [ ] **M** `CORE-UAT.05` New requests during acceptance logged as change requests (Project Delivery manages them) - [criteria](./criteria/core-uat.md#core-uat05)
- [ ] **M** `CORE-UAT.06` Written sign-off recorded before go-live - [criteria](./criteria/core-uat.md#core-uat06)
- [ ] **O** `CORE-UAT.07` Recorded demo or walkthrough for stakeholders who cannot attend - [criteria](./criteria/core-uat.md#core-uat07)
- [ ] **O** `CORE-UAT.08` Short pilot with a few real users - [criteria](./criteria/core-uat.md#core-uat08)

---

## 11. Release and Deployment (`CORE-RLS`)

Verifies staging rehearsal, pre-release backup, migration dry-runs, feasible rollback plans, live key verification, debug/test disablement, immediate production smoke tests, active alerting, release tagging, and post-launch watch. Prevents catastrophic cutover failures and stranded test keys.

**Source playbooks:** [`09-release-readiness-and-deployment.md`](../03-delivery-lifecycle/09-release-readiness-and-deployment.md) (Sec 2), [`ci-cd-and-release-engineering.md`](../04-engineering-standards/ci-cd-and-release-engineering.md) (Sec 3–5).

- [ ] **M** `CORE-RLS.01` Release checklist run on staging first - [criteria](./criteria/core-rls.md#core-rls01)
- [ ] **M** `CORE-RLS.02` Backup taken immediately before the release - [criteria](./criteria/core-rls.md#core-rls02)
- [ ] **M** `CORE-RLS.03` Migrations rehearsed on a copy of production data - [criteria](./criteria/core-rls.md#core-rls03)
- [ ] **M** `CORE-RLS.04` Rollback plan written and feasible within the release window - [criteria](./criteria/core-rls.md#core-rls04)
- [ ] **M** `CORE-RLS.05` Production configuration and secrets verified; test keys replaced by live keys (payments, email, analytics) - [criteria](./criteria/core-rls.md#core-rls05)
- [ ] **M** `CORE-RLS.06` Debug and test modes off; indexing allowed on production and robots.txt correct - [criteria](./criteria/core-rls.md#core-rls06)
- [ ] **M** `CORE-RLS.07` Smoke tests on production straight after deploy (home page, forms, login, checkout where they apply) - [criteria](./criteria/core-rls.md#core-rls07)
- [ ] **M** `CORE-RLS.08` Monitoring and alerts active before the launch is announced - [criteria](./criteria/core-rls.md#core-rls08)
- [ ] **M** `CORE-RLS.09` Release version tagged and change notes written - [criteria](./criteria/core-rls.md#core-rls09)
- [ ] **M** `CORE-RLS.10` A named person watching the site closely for the first days after launch - [criteria](./criteria/core-rls.md#core-rls10)
- [ ] **C:MIGRATION** `CORE-RLS.11` Redirect map live and verified; DNS cutover checked from several locations - [criteria](./criteria/core-rls.md#core-rls11)
- [ ] **O** `CORE-RLS.12` Release in a low-traffic window, with the client informed - [criteria](./criteria/core-rls.md#core-rls12)
- [ ] **O** `CORE-RLS.13` Canary or blue-green release, or feature flags - [criteria](./criteria/core-rls.md#core-rls13)
- [ ] **O** `CORE-RLS.14` Automated deployment pipeline with one-step rollback - [criteria](./criteria/core-rls.md#core-rls14)
- [ ] **O** `CORE-RLS.15` Cache purge and warm-up plan - [criteria](./criteria/core-rls.md#core-rls15)

---

## 12. Monitoring, Backup and Operations (`CORE-OPS`)

Verifies uptime alerts reaching a real responder, log/error visibility, off-system tested backups, rebuild runbooks, renewal reminders, escalation contacts, security-update processes, and secret-free log retention. Prevents silent outages and unrecoverable infrastructure loss.

**Source playbooks:** [`observability-and-operational-readiness.md`](../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2–5), [`backup-recovery-and-incident-engineering.md`](../04-engineering-standards/backup-recovery-and-incident-engineering.md) (Sec 2), [`11-operation-maintenance-and-technical-closure.md`](../03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md) (Sec 2–5).

- [ ] **M** `CORE-OPS.01` Uptime monitoring with alerts that reach a real person - [criteria](./criteria/core-ops.md#core-ops01)
- [ ] **M** `CORE-OPS.02` Error tracking or log access to diagnose issues - [criteria](./criteria/core-ops.md#core-ops02)
- [ ] **M** `CORE-OPS.03` Backups automated, stored separately from the live system, and restore proven by a test - [criteria](./criteria/core-ops.md#core-ops03)
- [ ] **M** `CORE-OPS.04` Written steps to rebuild the system from scratch - [criteria](./criteria/core-ops.md#core-ops04)
- [ ] **M** `CORE-OPS.05` Domain, SSL, hosting, and plugin renewal dates tracked with reminders - [criteria](./criteria/core-ops.md#core-ops05)
- [ ] **M** `CORE-OPS.06` Alert recipients and escalation contacts written down - [criteria](./criteria/core-ops.md#core-ops06)
- [ ] **M** `CORE-OPS.07` Security-update process defined for the platform and dependencies - [criteria](./criteria/core-ops.md#core-ops07)
- [ ] **M** `CORE-OPS.08` Log retention and access limits defined; logs hold no secrets - [criteria](./criteria/core-ops.md#core-ops08)
- [ ] **O** `CORE-OPS.09` Performance and cloud-cost monitoring with alerts - [criteria](./criteria/core-ops.md#core-ops09)
- [ ] **O** `CORE-OPS.10` Status page for clients - [criteria](./criteria/core-ops.md#core-ops10)
- [ ] **O** `CORE-OPS.11` Automated checks of key journeys in production - [criteria](./criteria/core-ops.md#core-ops11)
- [ ] **O** `CORE-OPS.12` Disaster-recovery rehearsal (billable SOW add-on when contracted) - [criteria](./criteria/core-ops.md#core-ops12)

---

## 13. Documentation and Handover (`CORE-DOC`)

Verifies architecture overview, verified setup/deploy runbooks, secret-free config reference, account/cost inventory, secure credential transfer and rotation, repo handover, backup docs, known issues, decision records, admin guide, support scope clarity, and signed handover. *(API docs and DB schema diagrams live in `MOD-API` and `MOD-DB`.)*

**Source playbooks:** [`technical-documentation.md`](../04-engineering-standards/technical-documentation.md) (Sec 2), [`10-handover-and-support-transition.md`](../03-delivery-lifecycle/10-handover-and-support-transition.md) (Sec 2).

- [ ] **M** `CORE-DOC.01` Overview of how the system works (components, data flow, hosting) - [criteria](./criteria/core-doc.md#core-doc01)
- [ ] **M** `CORE-DOC.02` Setup, run, build, and deploy instructions that someone else has followed successfully - [criteria](./criteria/core-doc.md#core-doc02)
- [ ] **M** `CORE-DOC.03` Configuration reference: names and purposes of settings, never secret values - [criteria](./criteria/core-doc.md#core-doc03)
- [ ] **M** `CORE-DOC.04` List of all accounts and services: purpose, owner, renewal and cost, where access is held - [criteria](./criteria/core-doc.md#core-doc04)
- [ ] **M** `CORE-DOC.05` Credentials transferred through a secure channel, then rotated after the transfer - [criteria](./criteria/core-doc.md#core-doc05)
- [ ] **M** `CORE-DOC.06` Source code and repository access transferred as agreed - [criteria](./criteria/core-doc.md#core-doc06)
- [ ] **M** `CORE-DOC.07` Backup and restore procedure documented - [criteria](./criteria/core-doc.md#core-doc07)
- [ ] **M** `CORE-DOC.08` Known issues, limitations, and technical debt listed - [criteria](./criteria/core-doc.md#core-doc08)
- [ ] **M** `CORE-DOC.09` Key technical decisions recorded - [criteria](./criteria/core-doc.md#core-doc09)
- [ ] **M** `CORE-DOC.10` Admin or user guide covering the client's day-to-day tasks - [criteria](./criteria/core-doc.md#core-doc10)
- [ ] **M** `CORE-DOC.11` What support is included after launch stated (Project Delivery owns the terms) - [criteria](./criteria/core-doc.md#core-doc11)
- [ ] **M** `CORE-DOC.12` Handover session held and sign-off recorded - [criteria](./criteria/core-doc.md#core-doc12)
- [ ] **O** `CORE-DOC.13` Short video walkthrough - [criteria](./criteria/core-doc.md#core-doc13)
- [ ] **O** `CORE-DOC.14` Architecture diagram kept in the repository - [criteria](./criteria/core-doc.md#core-doc14)
- [ ] **O** `CORE-DOC.15` Troubleshooting guide for common issues - [criteria](./criteria/core-doc.md#core-doc15)
- [ ] **O** `CORE-DOC.16` List of open-source licences in use (Legal owns licensing decisions) - [criteria](./criteria/core-doc.md#core-doc16)

---

## 14. Maintenance, Warranty and Technical Closure (`CORE-MNT`)

Verifies contracted bug-fix intake/severity rules, scheduled patching, backup verification, renewal tracking, monitoring reviews, clean access revocation/final backup at exit, and Legal-governed data deletion. Prevents unbilled warranty creep and lingering agency access after project closure.

**Source playbooks:** [`11-operation-maintenance-and-technical-closure.md`](../03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md) (Sec 2 & 5), [`12-retirement-and-client-exit.md`](../03-delivery-lifecycle/12-retirement-and-client-exit.md) (Sec 3–5), [`ongoing-maintenance.md`](../05-engagement-patterns/ongoing-maintenance.md) (Sec 2–4).

- [ ] **M** `CORE-MNT.01` Bug-fix intake and severity levels agreed for the warranty or support period (terms owned by Project Delivery and Sales) - [criteria](./criteria/core-mnt.md#core-mnt01)
- [ ] **M** `CORE-MNT.02` Security and dependency updates scheduled on a defined cadence - [criteria](./criteria/core-mnt.md#core-mnt02)
- [ ] **M** `CORE-MNT.03` Backups and restores verified on an agreed schedule - [criteria](./criteria/core-mnt.md#core-mnt03)
- [ ] **M** `CORE-MNT.04` Renewals tracked (domain, SSL, hosting, plugins, API plans) - [criteria](./criteria/core-mnt.md#core-mnt04)
- [ ] **M** `CORE-MNT.05` Monitoring reviewed on a defined cadence - [criteria](./criteria/core-mnt.md#core-mnt05)
- [ ] **M** `CORE-MNT.06` When the engagement ends: agency access to client systems revoked, shared credentials rotated, final backup delivered - [criteria](./criteria/core-mnt.md#core-mnt06)
- [ ] **C:PII** `CORE-MNT.07` Client data returned or deleted as the agreement says, with deletion confirmed in writing (Legal decides the terms) - [criteria](./criteria/core-mnt.md#core-mnt07)
- [ ] **O** `CORE-MNT.08` Periodic health report to the client (uptime, updates applied, issues) - [criteria](./criteria/core-mnt.md#core-mnt08)
- [ ] **O** `CORE-MNT.09` Technical debt reviewed at set intervals - [criteria](./criteria/core-mnt.md#core-mnt09)
- [ ] **O** `CORE-MNT.10` Post-project review: what to reuse and what to improve - [criteria](./criteria/core-mnt.md#core-mnt10)

---

## 15. AI-Assisted Development (`CORE-AID`)

Verifies data confidentiality boundaries when engineers use AI coding tools, human line-by-line review of generated code, verification of AI-suggested packages against hallucinations/typosquatting, and test/licence verification. Prevents IP/secret leaks and supply-chain attacks from hallucinated packages.

**Source playbooks:** [`ai-assisted-development.md`](../04-engineering-standards/ai-assisted-development.md) (Sec 2), [`open-questions.md`](../open-questions.md) (`ENG-Q06`).

- [ ] **M** `CORE-AID.01` No client secrets, credentials, or personal data pasted into AI tools unless the agency's rules and the client's terms allow it - [criteria](./criteria/core-aid.md#core-aid01)
- [ ] **M** `CORE-AID.02` AI-generated code reviewed like any other code, with extra care for authentication, payments, security, and data access - [criteria](./criteria/core-aid.md#core-aid02)
- [ ] **M** `CORE-AID.03` Packages suggested by AI checked to exist, be maintained, and be the intended library (AI tools sometimes suggest non-existent or look-alike packages) - [criteria](./criteria/core-aid.md#core-aid03)
- [ ] **M** `CORE-AID.04` Generated code tested; copied snippets checked for licence problems - [criteria](./criteria/core-aid.md#core-aid04)
- [ ] **O** `CORE-AID.05` Shared instruction file describing the project's conventions for AI tools - [criteria](./criteria/core-aid.md#core-aid05)
- [ ] **O** `CORE-AID.06` Note of where AI materially shaped design decisions - [criteria](./criteria/core-aid.md#core-aid06)
