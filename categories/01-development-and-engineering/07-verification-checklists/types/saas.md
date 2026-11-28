---
title: "SaaS Development Checklist"
document_type: checklist
category: 01-development-and-engineering
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "./web.md"
  - "../modules/multi-tenancy.md"
  - "../modules/payments-and-ecommerce.md"
  - "../modules/authentication-and-authorization.md"
  - "../modules/backend-and-apis.md"
  - "../modules/ai-features.md"
  - "../../open-questions.md"
---

# SaaS Development Checklist

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** The tags, stage assignments, and items below are proposals for the founders to review. Nothing here is approved company policy until it is marked `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Purpose.** Verify that a SaaS product has covered the technical areas that a website does not have: many customers on one system, subscriptions, customer self-service, running a live service, and customer data lifecycle. It is meant to be adjusted per project, using the stage, the choices, and the flags below.

**How it relates to the layered checklist system.** A SaaS interface is typically a web app built on top of universal engineering controls and feature modules. This file does not repeat those base checks; instead, assemble it alongside [`../core.md`](../core.md), [`./web.md`](./web.md), and the applicable [`../modules/`](../README.md#4-flag-registry-global-non-colliding) files for the project:

| SaaS Project Area | Also Complete in Layered System |
| :--- | :--- |
| Whole project & architecture | [`../core.md`](../core.md) (`CORE-REQ`, `CORE-EST`, `CORE-ARC`) |
| Interface & web delivery | [`./web.md`](./web.md) (`WEB-UX`, `WEB-FE`, `WEB-PRF`; plus `WEB-SEO` for public marketing pages, `WEB-ANL`, and `WEB-CMS` if applicable) |
| Server, data & validation | [`../modules/backend-and-apis.md`](../modules/backend-and-apis.md) (`MOD-API`), [`../modules/database-and-data.md`](../modules/database-and-data.md) (`MOD-DB`), [`../modules/authentication-and-authorization.md`](../modules/authentication-and-authorization.md) (`MOD-AUTH`), [`../core.md`](../core.md) (`CORE-VAL`, `CORE-REL`) |
| Security & multi-tenancy | [`../core.md`](../core.md) (`CORE-SEC`), [`../modules/multi-tenancy.md`](../modules/multi-tenancy.md) (`MOD-MTN`), [`../modules/file-uploads.md`](../modules/file-uploads.md) (`MOD-UPL`) |
| Services & communications | [`../modules/third-party-integrations.md`](../modules/third-party-integrations.md) (`MOD-INT`), [`../modules/email-sms-and-messaging.md`](../modules/email-sms-and-messaging.md) (`MOD-MSG`) |
| Infrastructure, QA & release | [`../core.md`](../core.md) (`CORE-HST`, `CORE-ENV`, `CORE-TST`, `CORE-UAT`, `CORE-RLS`) |
| Operations & maintenance | [`../core.md`](../core.md) (`CORE-OPS`, `CORE-DOC`, `CORE-MNT`, `CORE-AID`) |
| Add when they apply | [`../modules/languages-and-regions.md`](../modules/languages-and-regions.md) (`MOD-I18N`), [`../modules/ai-features.md`](../modules/ai-features.md) (`MOD-AI`) |

**Subscription billing vs. `MOD-PAY`:** Section 4 (`SAAS-BIL`) replaces e-commerce one-off checkout items in [`../modules/payments-and-ecommerce.md`](../modules/payments-and-ecommerce.md) (`MOD-PAY`) for recurring subscriptions, while keeping base payment-safety checks (hosted checkout, webhook signature verification, and idempotency). If the product also has a mobile app, add the mobile checklist when it exists. Where two assembled files cover the same topic, the stricter requirement wins.

---

## 0. How to customize and use this checklist

1. Copy this file into the project. Do not tick the master copy.
2. Fill in the **project decisions** table. Many items depend on values that must be agreed per project. This file never supplies those values.
3. Choose the **target stage**. Stages are cumulative: a project targeting S2 must also satisfy every S1 item.
4. Choose one **tenancy model** and one **operator**, then tick the **flags** that apply.
5. Work through the sections. Tick an item only when you can point to evidence (a link, test result, screenshot, or document).
6. If an item does not apply, write `N/A` and a one-line reason. Never delete an item.
7. If you change an item's tag for this project (for example M to O), write why next to it.
8. Add project-specific items at the end of the relevant section with the prefix `X-` (for example `X-TEN.01`) and the same tag format.
9. Fill in the completion summary at the end.

### Item tags

Each item carries a priority tag and the earliest stage at which it applies, written as `**tag·stage**`.

| Priority tag | Meaning |
|---|---|
| **M** | Mandatory from that stage onward. Must be Done, or N/A with a reason. |
| **C:FLAG** | Mandatory from that stage onward when the flag or choice is selected for this project; otherwise skip. |
| **O** | Optional or recommended from that stage onward. Skipping needs no justification. |

| Stage | Applies before... |
|---|---|
| **S1 Launch** | Real customer data or real payments go live |
| **S2 Hardening** | Customers rely on the service for their daily work, or availability is promised |
| **S3 Scale and enterprise** | Selling to customers who send security questionnaires, need contract-backed commitments, or require compliance evidence |

Where another part of the agency decides a rule (Legal, Finance, Sales, Project Delivery, People, Marketing), the item says so. Development ticks the technical side only.

### Project decisions (fill in per project; leave nothing assumed)

| Decision | Value for this project | Who decides |
|---|---|---|
| Target stage (S1, S2, or S3) | | Client and founders |
| Tenancy model | | Development with the client |
| Who runs the product after launch | | Project Delivery, Sales, and the client |
| Availability expectation agreed with the client (wording) | | Client, Sales, Project Delivery |
| Recovery targets (how much data loss and how long an outage are acceptable) | | Client, Project Delivery |
| Data location requirements | | Client and Legal |
| How long customer data is kept after cancellation | | Legal and the client |
| Support hours and channels | | Project Delivery and Sales |
| Plans and entitlements document (link) | | Client and Sales |
| Billing provider and who owns the account | | Client, Finance |
| Regulated data types, if any | | Legal and the client |
| Enterprise requirements (single sign-on, audit logs, data location, security review) | | Client and Sales |

### Choices and flags

**Choose one tenancy model**

- [ ] **TENANCY-SHARED** - customers share the same database and application, separated by a tenant identifier
- [ ] **TENANCY-ISOLATED** - each customer has a separate database or deployment (this includes a single-customer tool built for one client)

**Choose one operator**

- [ ] **RUN-AGENCY** - the agency runs the live product (including the agency's own products)
- [ ] **RUN-CLIENT** - the client or their team runs it after handover

**Tick every flag that applies** *(aligned with the global [Flag Registry](../README.md#4-flag-registry-global-non-colliding))*

- [ ] **BILLING** - self-serve subscriptions through a billing provider
- [ ] **METERED** - charges depend on measured usage
- [ ] **TRIAL** - free trial or free tier
- [ ] **SSO** - enterprise single sign-on
- [ ] **PUBLICAPI** - customers or partners use an API or webhooks
- [ ] **INTEGRATIONS** - customers connect third-party accounts to the product
- [ ] **UPLOADS** - customers upload files (activates [`../modules/file-uploads.md`](../modules/file-uploads.md))
- [ ] **AI** - the product has AI features (activates [`../modules/ai-features.md`](../modules/ai-features.md))
- [ ] **REGULATED** - handles health, financial, children's, or government-identity data
- [ ] **RESIDENCY** - customers require a choice of data location
- [ ] **IMPERSONATION** - support or admin staff can view or act inside customer accounts
- [ ] **WHITELABEL** - customers use custom domains or their own branding

### Quick-start profiles (a starting point, not a rule)

| Project type | Typical settings |
|---|---|
| Internal tool for one client | TENANCY-ISOLATED, RUN-CLIENT or RUN-AGENCY, stage S1 to S2, usually no BILLING |
| Self-serve B2B SaaS, first version | TENANCY-SHARED, RUN-AGENCY, BILLING, TRIAL, stage S1 |
| SaaS with paying business customers | The above plus PUBLICAPI and INTEGRATIONS as needed, stage S2 |
| Enterprise-ready SaaS | The above plus SSO, stage S3; IMPERSONATION, REGULATED, RESIDENCY, WHITELABEL if they apply |
| AI-enabled SaaS | Any of the above plus AI |

---

## 1. Product definition, plans and launch scope

*What this verifies: that the product's rules (who can do what on which plan, and what state a customer account is in) are written down and enforced by the system, not just assumed.*

- [ ] **M·S1** `SAAS-PLN.01` Plans, limits, and features per plan written down as an entitlement table (what each plan can and cannot do)
- [ ] **M·S1** `SAAS-PLN.02` Entitlements enforced on the server, not only hidden in the interface
- [ ] **M·S1** `SAAS-PLN.03` Customer account states defined (for example sign-up, trial, active, past due, suspended, cancelled, deleted), each with what the customer can and cannot do
- [ ] **M·S1** `SAAS-PLN.04` Business rules owned by the client (pricing, proration, grace periods) documented as inputs; Finance and Sales decide, Development implements
- [ ] **M·S1** `SAAS-PLN.05` Launch scope lists what is deferred to later stages, with the risk the client accepts for each deferral, recorded in writing
- [ ] **C:TRIAL·S1** `SAAS-PLN.06` Trial start, end, and conversion defined, including what happens to data when a trial ends
- [ ] **C:TRIAL·S1** `SAAS-PLN.07` Repeated sign-up for free trials considered and handled
- [ ] **O·S2** `SAAS-PLN.08` Plans configurable without a code release
- [ ] **O·S2** `SAAS-PLN.09` Customers on retired plans can be kept on them (grandfathering)
- [ ] **O·S3** `SAAS-PLN.10` Custom enterprise plans and contract terms supported

## 2. Multi-tenancy and data isolation

*What this verifies: that one customer can never see, change, or slow down another customer's data or service. A failure here is usually the most damaging kind in a SaaS. Assumes base checks `MOD-MTN.01`–`03` are completed.*

- [ ] **M·S1** `SAAS-TEN.01` Tenancy model chosen and recorded with the reason (shared, per-schema, per-database, or per-deployment)
- [ ] **M·S1** `SAAS-TEN.02` Tenant identity taken from the authenticated session or token on the server, never from a parameter the user can change `(extends MOD-MTN.01)`
- [ ] **M·S1** `SAAS-TEN.03` Every tenant-owned record, file, cache entry, search entry, queue message, and background job carries a tenant identifier `(extends MOD-MTN.01)`
- [ ] **M·S1** `SAAS-TEN.04` Caches, queues, search indexes, and file storage keys separated per tenant
- [ ] **M·S1** `SAAS-TEN.05` Background jobs and scheduled tasks carry and enforce tenant context
- [ ] **M·S1** `SAAS-TEN.06` Internal tools that query across tenants are restricted and every use is logged
- [ ] **C:TENANCY-SHARED·S1** `SAAS-TEN.07` Tenant isolation enforced in one central place (for example the data-access layer or database row-level security), not left to each individual query `(extends MOD-MTN.02)`
- [ ] **C:TENANCY-SHARED·S1** `SAAS-TEN.08` Automated tests prove tenant A cannot read or change tenant B's data through any route: interface, API, exports, search, files, background jobs, and webhooks `(extends MOD-MTN.03)`
- [ ] **C:TENANCY-ISOLATED·S1** `SAAS-TEN.09` Creating and removing a tenant is automated and repeatable
- [ ] **C:TENANCY-ISOLATED·S2** `SAAS-TEN.10` Upgrades and migrations roll out across tenants safely, including tenants on different versions and partial failures
- [ ] **C:WHITELABEL·S2** `SAAS-TEN.11` Custom domains require proof of ownership, get certificates automatically, and are protected against subdomain takeover
- [ ] **C:WHITELABEL·S2** `SAAS-TEN.12` Per-tenant branding cannot inject scripts or content that affects other tenants or the platform
- [ ] **M·S2** `SAAS-TEN.13` One tenant's heavy use cannot degrade others (per-tenant rate limits and resource quotas)
- [ ] **O·S2** `SAAS-TEN.14` Usage and cost per tenant visible to the team
- [ ] **O·S3** `SAAS-TEN.15` A tenant can be moved to another region or a dedicated instance
- [ ] **O·S3** `SAAS-TEN.16` Per-tenant encryption keys

## 3. Sign-up, onboarding and account management

*What this verifies: that customers can join, invite people, and manage their account without a developer, and that these flows cannot be abused to reach another customer's account.*

- [ ] **M·S1** `SAAS-ONB.01` Sign-up creates the tenant, the first administrator, and the starting data in one all-or-nothing step, so no half-created accounts remain
- [ ] **M·S1** `SAAS-ONB.02` Email verification before activation where identity matters
- [ ] **M·S1** `SAAS-ONB.03` Invitations are single-use and expiring, and cannot add someone to the wrong tenant
- [ ] **M·S1** `SAAS-ONB.04` Roles within a tenant defined (for example owner, admin, member); the last owner cannot be removed or demoted by accident
- [ ] **M·S1** `SAAS-ONB.05` Ownership transfer and account closure paths exist
- [ ] **M·S2** `SAAS-ONB.06` A person belonging to more than one tenant switches context safely, with the current tenant always clear
- [ ] **C:SSO·S3** `SAAS-ONB.07` Single sign-on supported, with automatic account creation on first sign-in and the option for a tenant to require it
- [ ] **O·S2** `SAAS-ONB.08` Multi-factor authentication available to all users, and enforceable by tenant administrators
- [ ] **O·S2** `SAAS-ONB.09` Guided onboarding or sample data
- [ ] **O·S3** `SAAS-ONB.10` Automatic user provisioning and removal from the customer's identity system (for example SCIM)
- [ ] **O·S3** `SAAS-ONB.11` Domain-based joining controls

## 4. Billing and subscriptions

*What this verifies: that money and access stay in step. The product's view of "who has paid for what" must match the billing provider's, even when payments fail or messages arrive late or twice. Assumes base checks `MOD-PAY.01`, `MOD-PAY.06`, `MOD-PAY.07`, and `MOD-PAY.10` are completed.*

- [ ] **C:BILLING·S1** `SAAS-BIL.02` Subscription state in our system is updated from provider webhooks that are verified, safe to receive twice, and tolerate out-of-order delivery `(extends MOD-PAY.02, MOD-PAY.03)`
- [ ] **C:BILLING·S1** `SAAS-BIL.03` Upgrade, downgrade, and cancellation tested, including the agreed proration behaviour
- [ ] **C:BILLING·S1** `SAAS-BIL.04` Failed-payment behaviour defined and tested (retry, notify the customer, grace period, then restrict access)
- [ ] **C:BILLING·S1** `SAAS-BIL.05` Customers can see invoices and update their payment method without contacting support
- [ ] **C:METERED·S1** `SAAS-BIL.08` Usage events recorded reliably, with no loss or double counting, and an audit trail
- [ ] **C:METERED·S1** `SAAS-BIL.09` Customers can see their usage against their limits
- [ ] **C:BILLING·S2** `SAAS-BIL.10` A way exists to reconcile our records with the provider's, and it has been run at least once before launch `(extends MOD-PAY.09)`
- [ ] **C:BILLING·S2** `SAAS-BIL.11` Refunds, credits, and payment disputes can be handled through admin tools without database access `(extends MOD-PAY.05)`
- [ ] **C:METERED·S2** `SAAS-BIL.12` Usage records can be traced to invoices and corrected when wrong
- [ ] **O·S2** `SAAS-BIL.13` Customised payment-failure messages
- [ ] **O·S3** `SAAS-BIL.14` Invoiced and purchase-order customers supported alongside card payments
- [ ] **O·S3** `SAAS-BIL.15` Revenue data exportable for accounting (Finance owns the reporting)

## 5. Customer data lifecycle and privacy

*What this verifies: that customer data can be found, exported, and deleted on request, and that what the product promises about data matches what it actually does. Assumes base check `MOD-DB.12` (synthetic/anonymised test data) is completed.*

- [ ] **M·S1** `SAAS-DLC.01` Data inventory: what customer data is stored, where, and why; personal data identified
- [ ] **M·S1** `SAAS-DLC.02` Customers can export their data in a documented, usable format
- [ ] **M·S1** `SAAS-DLC.03` Cancellation behaviour defined: how long data is kept, how it is deleted, and how the customer is told (Legal and the client decide the periods)
- [ ] **M·S1** `SAAS-DLC.04` Deletion removes data from live systems, files, search indexes, and caches, and how long it persists in backups is documented
- [ ] **M·S1** `SAAS-DLC.05` A technical procedure exists for a customer's or user's deletion request
- [ ] **C:REGULATED·S1** `SAAS-DLC.07` Regulated data types identified with Legal before the design is finalised, with the extra controls agreed
- [ ] **M·S2** `SAAS-DLC.08` One customer's data can be restored from backup without affecting others, or the procedure to do so is documented
- [ ] **C:RESIDENCY·S2** `SAAS-DLC.09` Data location per tenant supported and verified, including backups and logs
- [ ] **O·S3** `SAAS-DLC.10` Tenant administrators can export and delete data themselves, with an audit trail
- [ ] **O·S3** `SAAS-DLC.11` Customer-managed retention settings

## 6. Customer administration, internal access and audit

*What this verifies: that customers control their own users, and that your own staff cannot silently browse customer data. Internal access is a common source of SaaS breaches.*

- [ ] **M·S1** `SAAS-ADM.01` Tenant administrators manage their own users and roles without our help
- [ ] **M·S1** `SAAS-ADM.02` Internal admin tools protected with stronger authentication and limited to named people
- [ ] **C:IMPERSONATION·S1** `SAAS-ADM.03` Staff access to customer accounts is deliberate: reason recorded, time-limited, logged, and visible to the customer where agreed
- [ ] **M·S2** `SAAS-ADM.04` Audit log of security-relevant events (sign-in, permission changes, data export, deletion, billing changes, admin actions), tied to tenant and user, that ordinary users cannot alter
- [ ] **M·S2** `SAAS-ADM.05` Tenant administrators can view their own audit log as agreed
- [ ] **C:SSO·S3** `SAAS-ADM.06` Tenants can enforce their own authentication policy (multi-factor or single sign-on)
- [ ] **O·S2** `SAAS-ADM.07` Users can view and end their active sessions
- [ ] **O·S3** `SAAS-ADM.08` Customer-visible security or activity feed

## 7. Customer-facing API, webhooks and integrations

*What this verifies: that outside developers and connected tools can use the product safely, and that changes to the API do not break them. Assumes base checks `MOD-API.01`–`18` (including `MOD-API.13` API documentation) and `MOD-INT.01`–`12` are completed.*

- [ ] **C:PUBLICAPI·S1** `SAAS-API.01` API access uses scoped, revocable keys or tokens, shown once and stored hashed
- [ ] **C:PUBLICAPI·S1** `SAAS-API.02` Per-key and per-tenant rate limits, with clear responses when limits are hit `(extends MOD-API.10)`
- [ ] **C:PUBLICAPI·S1** `SAAS-API.04` Versioning and deprecation-notice process decided before the first external consumer `(extends MOD-API.14)`
- [ ] **C:INTEGRATIONS·S1** `SAAS-API.05` Customers' third-party credentials stored encrypted, limited to least privilege, and revocable by the customer `(extends MOD-INT.02)`
- [ ] **C:PUBLICAPI·S2** `SAAS-API.06` Outgoing webhooks signed, retried with backoff, with an event log the customer can see and a way to replay
- [ ] **C:PUBLICAPI·S2** `SAAS-API.07` Pagination, filtering, and safe repeat of create operations (idempotency keys) `(extends MOD-API.04)`
- [ ] **C:PUBLICAPI·S2** `SAAS-API.08` Changelog for API changes
- [ ] **C:PUBLICAPI·S2** `SAAS-API.09` Contract tests so a change cannot silently break consumers
- [ ] **C:INTEGRATIONS·S2** `SAAS-API.10` Integration failures visible to customers with a clear remedy; synchronisation is safe to retry `(extends MOD-INT.05)`
- [ ] **O·S3** `SAAS-API.11` Sandbox environment for API consumers
- [ ] **O·S3** `SAAS-API.12` Client libraries or a ready-made request collection

## 8. Reliability, availability and scale

*What this verifies: that the product keeps working as customers grow, and that nobody promises more availability than the system can deliver. Targets come from the project decisions table; this file sets none. Assumes base checks `CORE-ARC.08` and `MOD-INT.05` (degraded dependency behaviour) are completed.*

- [ ] **M·S1** `SAAS-OPS.01` Availability expectation agreed in plain terms with the client, and any promise written down (Sales and Project Delivery own the commitment)
- [ ] **M·S1** `SAAS-OPS.02` Single points of failure identified, and each one accepted or removed
- [ ] **M·S1** `SAAS-OPS.03` Error rate and response time monitored for the main customer-facing functions, in addition to [`../core.md`](../core.md) (`CORE-OPS`) `(extends CORE-OPS.01, CORE-OPS.02)`
- [ ] **M·S2** `SAAS-OPS.04` Service-level objectives defined for the few things customers care about most (for example sign-in, the core workflow, the API), with a way to measure them
- [ ] **M·S2** `SAAS-OPS.05` Scaling approach documented: what grows with customers (database, queues, storage, third-party quotas) and the first likely bottleneck
- [ ] **M·S2** `SAAS-OPS.06` Load test run for the near-term customer load agreed for this project, before customers rely on the product
- [ ] **M·S2** `SAAS-OPS.07` Background job queues monitored for backlog and failures; retries are safe
- [ ] **M·S2** `SAAS-OPS.08` Recovery targets agreed, and one restore rehearsal completed `(extends CORE-OPS.03)`
- [ ] **M·S3** `SAAS-OPS.10` Production components that justify it run redundantly, so one machine or zone failing does not stop the service
- [ ] **O·S2** `SAAS-OPS.11` Automated checks of the core customer journeys in production
- [ ] **O·S2** `SAAS-OPS.12` Failure drills (switch off a dependency in a test environment and observe)
- [ ] **O·S3** `SAAS-OPS.13` Automatic scaling with cost limits
- [ ] **O·S3** `SAAS-OPS.14` Failover across regions

## 9. Incident response, support and customer communication

*What this verifies: that when something breaks, the right people know, customers are told, and support can help without raw database access. Assumes base check `CORE-OPS.06` (alert recipients and escalation contacts) is completed.*

- [ ] **M·S1** `SAAS-INC.02` Severity levels and first-response steps written down briefly
- [ ] **M·S1** `SAAS-INC.03` Support requests that need data access follow the internal-access rules in Section 6
- [ ] **C:RUN-AGENCY·S1** `SAAS-INC.04` Who is on call, when, and what is covered is agreed in writing (People, Sales, and Project Delivery decide; Development confirms technical feasibility)
- [ ] **C:RUN-CLIENT·S1** `SAAS-INC.05` Operations runbooks and training delivered; the client has the access and tools needed; the route back to the agency for escalation is defined, if agreed `(extends CORE-DOC.02)`
- [ ] **M·S2** `SAAS-INC.06` Customer communication route during incidents (status page or email) ready before the first incident
- [ ] **M·S2** `SAAS-INC.07` Support tooling shows what support needs (tenant, plan, recent errors) without raw database access
- [ ] **M·S2** `SAAS-INC.08` Serious incidents reviewed afterwards, with the fixes tracked to completion
- [ ] **O·S2** `SAAS-INC.09` Public status page
- [ ] **O·S2** `SAAS-INC.10` In-product feedback or support widget
- [ ] **O·S3** `SAAS-INC.11` Incident history and uptime reporting available to customers

## 10. Releasing and changing a live product

*What this verifies: that new versions can ship while customers are using the product, and that a bad release can be undone.*

- [ ] **M·S1** `SAAS-REL.01` Database changes are backwards-compatible with the version currently running (add first, remove later), so a release can be rolled back
- [ ] **M·S2** `SAAS-REL.02` Large data migrations are done in batches, can be resumed, and can be observed; tested on production-sized data
- [ ] **M·S2** `SAAS-REL.03` Risky changes ship behind feature flags or an equivalent, with a plan to remove each flag
- [ ] **M·S2** `SAAS-REL.04` Customer-affecting changes (behaviour, pricing, API) announced in advance as agreed
- [ ] **O·S2** `SAAS-REL.05` Gradual or canary rollout
- [ ] **O·S2** `SAAS-REL.06` Customer-visible changelog
- [ ] **O·S2** `SAAS-REL.07` Automatic rollback when error rates rise after a release
- [ ] **O·S3** `SAAS-REL.08` Per-tenant opt-in for major changes

## 11. SaaS security hardening

*What this verifies: the extra protections a multi-customer product needs beyond [`../core.md`](../core.md) (`CORE-SEC`). The most common serious flaw is one customer reaching another's records.*

- [ ] **M·S1** `SAAS-SEC.01` Authorization checked on every request at tenant, role, and object level, and tested with cross-tenant and cross-role cases
- [ ] **M·S1** `SAAS-SEC.02` No shared accounts or secrets between tenants or environments; production data and credentials never used outside production `(extends CORE-SEC.07)`
- [ ] **M·S1** `SAAS-SEC.03` A secret-rotation procedure exists and has been exercised once `(extends CORE-SEC.07)`
- [ ] **C:UPLOADS·S1** `SAAS-SEC.04` Customer-uploaded files are validated and served so that they cannot attack other customers (for example from a separate domain or with safe headers) `(extends MOD-UPL.01)`
- [ ] **C:AI·S1** `SAAS-SEC.05` Customer data never mixed across tenants in prompts, retrieval, caches, or training `(extends MOD-AI.10)`
- [ ] **M·S2** `SAAS-SEC.06` Rate limiting and abuse protection on sign-up, sign-in, password reset, and invitation endpoints
- [ ] **M·S2** `SAAS-SEC.07` Dependencies, container images, and infrastructure scanned repeatedly, with a rule for fixing critical findings `(extends CORE-SEC.08)`
- [ ] **M·S2** `SAAS-SEC.08` Encryption in transit everywhere (including internal traffic that crosses networks) and at rest for databases, backups, and file storage `(extends CORE-SEC.13)`
- [ ] **M·S2** `SAAS-SEC.09` Security events logged where the team can review them, with alerts for obvious abuse patterns
- [ ] **M·S2** `SAAS-SEC.10` Written threat model covering tenant isolation, billing, admin tools, and integrations `(extends CORE-SEC.17)`
- [ ] **O·S3** `SAAS-SEC.11` Independent penetration test before enterprise sales, with findings tracked to closure `(extends CORE-SEC.20)`
- [ ] **O·S3** `SAAS-SEC.12` Vulnerability disclosure programme or bug bounty
- [ ] **O·S3** `SAAS-SEC.13` Customer-managed encryption keys

## 12. Enterprise and compliance readiness

*What this verifies: that larger customers' security reviews can be answered from facts, not guesses. Legal decides which commitments the business makes; Development supplies the technical controls and the evidence.*

- [ ] **M·S3** `SAAS-ENT.01` Security questionnaire answers drawn from one maintained set of technical facts, not written from scratch each time
- [ ] **M·S3** `SAAS-ENT.02` Evidence of technical controls kept (for example backup restore tests, penetration test results, vulnerability fixes, access reviews)
- [ ] **M·S3** `SAAS-ENT.03` A method exists to review who has access to production and to remove access promptly when people leave (how often is decided per project with Legal)
- [ ] **M·S3** `SAAS-ENT.04` List of third-party services that receive customer data, kept current, to support customer data-processing terms
- [ ] **C:REGULATED·S3** `SAAS-ENT.05` Controls required by the applicable regime identified with Legal, not assumed
- [ ] **O·S3** `SAAS-ENT.06` Preparation for a recognised framework (for example SOC 2 or ISO 27001), only if customers require it and the founders decide
- [ ] **O·S3** `SAAS-ENT.07` Public trust or security page
- [ ] **O·S3** `SAAS-ENT.08` Uptime and service-level reports

## 13. Product analytics, feedback and cost control

*What this verifies: that you can see how the product is used and what it costs to serve each customer, so growth does not quietly lose money.*

- [ ] **M·S1** `SAAS-ANA.01` Product events defined for the key actions (for example sign-up completed, core feature used), with no personal data in tracking unless approved (see [`./web.md`](./web.md) `WEB-ANL` for consent)
- [ ] **C:AI·S1** `SAAS-ANA.02` Per-tenant limits on AI usage so one customer cannot exhaust the budget `(extends MOD-AI.02)`
- [ ] **M·S2** `SAAS-ANA.03` Cost to serve a tenant or plan understood (infrastructure and third-party usage, including AI usage), so prices are not set below cost (Finance owns pricing)
- [ ] **M·S2** `SAAS-ANA.04` Budget alerts or limits on cloud and third-party usage
- [ ] **O·S2** `SAAS-ANA.05` Internal usage dashboards
- [ ] **O·S2** `SAAS-ANA.06` Customer health or churn signals
- [ ] **O·S3** `SAAS-ANA.07` In-product feature request channel

## 14. Testing specific to SaaS

*What this verifies: that the rules unique to SaaS (tenant separation, entitlements, billing states) are protected by tests, not just by care.*

- [ ] **M·S1** `SAAS-TST.01` Automated tests cover tenant isolation, entitlement rules, billing state changes, and the main customer workflow
- [ ] **M·S1** `SAAS-TST.02` Multi-tenant scenarios tested: two tenants with similar data, and one person belonging to two tenants
- [ ] **M·S2** `SAAS-TST.03` Billing lifecycle tested end to end using the provider's test clocks or an equivalent (trial end, renewal, failed payment, cancellation)
- [ ] **M·S2** `SAAS-TST.04` Migrations tested against production-sized, anonymised data
- [ ] **O·S2** `SAAS-TST.05` Automated end-to-end tests run before each release
- [ ] **O·S3** `SAAS-TST.06` Performance regression tests
- [ ] **O·S3** `SAAS-TST.07` Tests that keep past vulnerabilities from coming back

## 15. Handover, ownership and continuity

*What this verifies: that someone is always able to keep the product running, and that nothing depends on one person or one forgotten account.*

- [ ] **M·S1** `SAAS-HND.01` Everything needed to keep the product running is recorded with its owner and payer: cloud account, billing provider, email provider, domain, monitoring, error tracking, source code, AI provider
- [ ] **M·S1** `SAAS-HND.02` Anything only one person can operate is identified, with a plan to remove that dependency
- [ ] **C:RUN-CLIENT·S1** `SAAS-HND.03` Handover covers running the product, not only its features, and the client has been trained and has signed off
- [ ] **C:RUN-AGENCY·S1** `SAAS-HND.04` Support and maintenance terms in place before launch, including what is not covered (Project Delivery and Sales own the terms)
- [ ] **M·S2** `SAAS-HND.05` Operations runbook covers: deploy, roll back, restore, rotate secrets, add or remove a tenant, handle a billing-webhook failure, handle a data-deletion request `(extends CORE-OPS.04)`
- [ ] **M·S2** `SAAS-HND.06` Emergency access defined and logged, for when normal access is unavailable
- [ ] **M·S3** `SAAS-HND.07` Continuity plan: what happens to the product and customer data if the operator becomes unavailable
- [ ] **O·S2** `SAAS-HND.08` Decision log for key architecture choices kept current

---

## Completion summary (fill in per project)

Target stage: ____  Tenancy model: ____  Operator: ____

| Section | Items that apply | Done | N/A (reason noted) | Open | Notes |
|---|---|---|---|---|---|
| 1 Product definition and plans | | | | | |
| 2 Multi-tenancy and isolation | | | | | |
| 3 Sign-up and account management | | | | | |
| 4 Billing and subscriptions | | | | | |
| 5 Customer data lifecycle | | | | | |
| 6 Administration, access, audit | | | | | |
| 7 Customer-facing API | | | | | |
| 8 Reliability and scale | | | | | |
| 9 Incidents and support | | | | | |
| 10 Releasing a live product | | | | | |
| 11 Security hardening | | | | | |
| 12 Enterprise readiness | | | | | |
| 13 Analytics and cost | | | | | |
| 14 SaaS testing | | | | | |
| 15 Handover and continuity | | | | | |
| Core, Modules & Web Type (`../core.md`, `../modules/`, `./web.md`) | | | | | |

**Proposed stage gates.** Launch at a stage only when every M item and every active C item for that stage and the earlier stages is Done, or N/A with a reason, or a documented exception the client has accepted in writing. This applies to the assembled `CORE`, `MOD-*`, and `WEB` checklists as well as this file.

## Decisions this checklist depends on (not made here)

- Default technology stack ([`ENG-Q01`](../../open-questions.md))
- Client-owned versus agency-managed cloud and hosting accounts ([`ENG-Q02`](../../open-questions.md))
- AI tools approved for client code ([`ENG-Q06`](../../open-questions.md))
- On-call staffing and compensation ([`ENG-Q08`](../../open-questions.md))
- Multi-client staging database and runtime isolation ([`ENG-Q18`](../../open-questions.md))
- Autonomous LLM agent tool guardrails ([`ENG-Q19`](../../open-questions.md))
- Solo-developer continuity and bus-factor floor ([`ENG-Q20`](../../open-questions.md))
- Hard monthly spend caps on third-party AI provider dashboards ([`ENG-Q21`](../../open-questions.md))
- Organization-managed contractor account lifecycle ([`ENG-Q22`](../../open-questions.md))
- Who runs a client's SaaS after launch, and on what terms (Project Delivery, Sales, People)
- Availability promises, if any (Sales, Project Delivery, Legal)
- Data retention and deletion periods (Legal and the client)
- Subscription pricing, tax, and invoicing rules (Finance, Legal)
- Whether the tags and stage assignments above are accepted as proposed

## References to verify during the research step

Named as reference points only, not adopted standards: OWASP guidance on access control and multi-tenant security, billing provider documentation on webhooks and test clocks, and, only where customers ask for them, frameworks such as SOC 2 and ISO 27001. Applicable privacy and data-protection laws are for Legal to determine.
