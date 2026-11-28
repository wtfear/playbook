---
title: "Criteria: Core Client Validation and Acceptance (CORE-UAT)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../03-delivery-lifecycle/08-verification-and-client-acceptance.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
---

# Criteria: Core Client Validation and Acceptance (`CORE-UAT`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-UAT.01`–`CORE-UAT.08` (Mandatory on Tier 2–3; `O` on Tier 1). Not approved agency policy until marked `status: approved`.

---

### CORE-UAT.01 - Client reviews on staging against the acceptance criteria
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Ensures client acceptance tests real staging behavior against agreed criteria rather than informal impressions.
- **Satisfied when:** Client reviewers execute UAT on the isolated staging build against the documented acceptance criteria (`CORE-REQ.06`) with test accounts/scenarios provided.
- **Evidence:** Staging UAT guide/scenarios + client review attendance or feedback log.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `HIGH`.

### CORE-UAT.02 - Feedback rounds tracked; each item fixed, deferred, or rejected with a reason
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents UAT feedback from getting lost in chat threads or causing open-ended pre-launch churn.
- **Satisfied when:** Every UAT feedback item is logged in the tracker with an explicit status (`fixed`, `deferred`, or `rejected` with rationale) reviewed with Project Delivery.
- **Evidence:** UAT feedback tracker showing zero untriaged items before sign-off.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2, "Defect Triage"). Confidence: `HIGH`.

### CORE-UAT.03 - Client confirms content, legal pages, and contact details are correct
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Prevents launching with placeholder copy, broken legal links, or wrong company addresses/emails.
- **Satisfied when:** Client explicitly confirms in writing that page copy, Privacy Policy, Terms of Service, and contact details/addresses on staging are accurate.
- **Evidence:** Written client confirmation via Project Delivery.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### CORE-UAT.04 - Client confirms analytics, forms, and notifications reach the right inboxes and accounts
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Catches misrouted lead forms or missing analytics events before real customer traffic arrives.
- **Satisfied when:** Test submissions on staging confirm form notifications, transactional emails, and analytics events arrive in the client's intended inboxes/properties.
- **Evidence:** Staging test-submission receipts + client confirmation note.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `HIGH`.

### CORE-UAT.05 - New requests during acceptance logged as change requests (Project Delivery manages them)
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Separates out-of-scope UAT feature requests from in-scope bug fixes so launch dates stay protected.
- **Satisfied when:** Any net-new feature request raised during UAT is logged as a Change Request and routed to Project Delivery for commercial/schedule approval rather than silently absorbed into the release.
- **Evidence:** Change-request log / Project Delivery triage note.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/02-discovery-and-requirements.md` (Sec 2) & Delivery boundary. Confidence: `HIGH`.

### CORE-UAT.06 - Written sign-off recorded before go-live
- **Tag:** M *(Tier 2–3; `O` on Tier 1)* — Establishes formal client approval to deploy to production and triggers commercial/warranty transition.
- **Satisfied when:** Authorized client representative provides written go-live approval (email, ticket sign-off, or signed acceptance form) archived with Project Delivery prior to production cutover.
- **Evidence:** Archived written client go-live sign-off.
- **Basis:** `categories/01-development-and-engineering/01-engineering-governance/review-gates-and-evidence.md` (Sec 2, Gate 3) & `08-verification-and-client-acceptance.md`. Confidence: `HIGH`.

### CORE-UAT.07 - Recorded demo or walkthrough for stakeholders who cannot attend
- **Tag:** O — Reduces repeated live walkthroughs and gives client teams a reusable training reference.
- **Satisfied when:** A recorded video walkthrough of core user and admin journeys is shared with client stakeholders alongside staging links.
- **Evidence:** Demo video link shared with Project Delivery/client.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `MEDIUM`.

### CORE-UAT.08 - Short pilot with a few real users
- **Tag:** O — Surfaces real-world usability or data-edge issues before broad rollout.
- **Satisfied when:** A limited pilot group uses the system in staging or gated production and feedback is triaged prior to full announcement.
- **Evidence:** Pilot feedback summary note.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `MEDIUM`.
