---
title: "Automation and Business Systems Development Checklist"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "./ai-applications-and-agents.md"
  - "../modules/third-party-integrations.md"
  - "../modules/email-sms-and-messaging.md"
  - "../modules/backend-and-apis.md"
  - "../../02-service-specialties/automation-and-business-systems.md"
  - "../../04-engineering-standards/reliability-and-resilience.md"
  - "../../04-engineering-standards/environments-configuration-and-secrets.md"
---

# Automation and Business Systems Development Checklist

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** The tags and items below are proposals for the founders to review. Nothing here is approved company policy until it is marked `status: approved`. The playbook owns each rule; this checklist only verifies it. If they disagree, fix the checklist.

**Background criteria:** *Pending Stages 2–3 (`criteria/type-automation.md`).*

**Purpose.** Verify that an automation (workflows between business tools, scheduled jobs, document processing, messaging, record updates) has covered what is specific to automation: it runs unattended, touches several systems, fails silently if nobody is watching, and often acts on money, customers, and records. Whether it is built in a low-code platform or in code, the same questions apply.

**Use together with the other checklists.**

| Automation project area | Also complete |
|---|---|
| Requirements, estimation, architecture | [`../core.md`](../core.md) (`CORE-REQ`, `CORE-EST`, `CORE-ARC`) |
| Custom code: backend, database, input validation, errors | [`../modules/backend-and-apis.md`](../modules/backend-and-apis.md) (`MOD-API`), [`../modules/database-and-data.md`](../modules/database-and-data.md) (`MOD-DB`), [`../core.md`](../core.md) (`CORE-VAL`, `CORE-REL`) |
| Security, integrations, email | [`../core.md`](../core.md) (`CORE-SEC`), [`../modules/third-party-integrations.md`](../modules/third-party-integrations.md) (`MOD-INT`), [`../modules/email-sms-and-messaging.md`](../modules/email-sms-and-messaging.md) (`MOD-MSG`) |
| Hosting, environments, source control, secrets | [`../core.md`](../core.md) (`CORE-HST`, `CORE-ENV`) |
| Testing, acceptance, release, operation, handover, maintenance | [`../core.md`](../core.md) (`CORE-TST`, `CORE-UAT`, `CORE-RLS`, `CORE-OPS`, `CORE-DOC`, `CORE-MNT`) |
| AI-assisted development of the project itself | [`../core.md`](../core.md) (`CORE-AID`) |
| Steps that use a language model | [`./ai-applications-and-agents.md`](./ai-applications-and-agents.md) (`AIA-*`) |

Skip the web-only sections (UX, SEO, CMS, domain pages) unless the project has a web interface. Where two files cover the same topic, the stricter requirement wins.

---

## 0. How to use this checklist

1. Copy this file into the project. Do not tick the master copy.
2. Fill in the **project decisions** table, then tick the **flags** that apply.
3. Work through the sections. Tick an item only when you can point to evidence (a link, test run, screenshot, or document).
4. If an item does not apply, write `N/A` and a one-line reason. Never delete an item.
5. If you change an item's tag for this project, write why.
6. Add project-specific items at the end of a section with the prefix `X-` (for example `X-REL.01`).
7. Fill in the completion summary at the end.

| Tag | Meaning |
|---|---|
| **M** | Mandatory. Must be Done, or N/A with a reason. |
| **C:FLAG** | Mandatory when that flag is ticked for this project; otherwise skip. |
| **O** | Optional or recommended. Skipping needs no justification. |

Where another part of the agency decides a rule (Legal, Finance, Sales, Project Delivery, People), the item says so. Development ticks the technical side only.

**Project decisions (fill in per project; leave nothing assumed)**

| Decision | Value for this project | Who decides |
|---|---|---|
| Process owner on the client side (a named person) | | Client |
| Volume and frequency the automation must handle, including peaks | | Client |
| How quickly each run must complete | | Client |
| Actions that need human approval, and any amount limits | | Client and Finance |
| Who gets alerted when a run fails, and how fast they must respond | | Client, Project Delivery |
| How long execution data and logs are kept | | Legal and the client |
| Platform and who owns its account and billing | | Client and founders |
| How the process runs manually if the automation is switched off | | Client |

**Flags (tick every one that applies)** *(registered in [Flag Registry](../README.md#4-flag-registry-global-non-colliding))*

- [ ] **LOWCODE** - built in a low-code or no-code automation platform
- [ ] **CUSTOMCODE** - built as custom scripts or services
- [ ] **SCHEDULED** - runs on a schedule
- [ ] **EVENTDRIVEN** - runs when an incoming event or webhook arrives
- [ ] **APPROVAL** - includes human approval steps
- [ ] **MESSAGING** - sends email, WhatsApp, SMS, or chat messages to people outside the team
- [ ] **FINANCIAL** - touches money, invoices, orders, or accounting records
- [ ] **RECORDS** - creates or changes records in business systems (CRM, ERP, databases)
- [ ] **DOCUMENTS** - reads documents, forms, or emails
- [ ] **AISTEP** - includes steps that use a language model
- [ ] **PII** - handles personal data
- [ ] **SELFHOSTED** - the automation platform runs on servers we manage
- [ ] **MULTICLIENT** - the agency hosts automations for several clients on one platform

---

## 1. Process discovery and scope

*What this verifies: that the right process is being automated, that it is understood as it really runs, and that there is a way back to manual if it fails.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 1 & 7), [`01-technical-intake-and-handoff.md`](../../03-delivery-lifecycle/01-technical-intake-and-handoff.md) (Sec 2), [`02-discovery-and-requirements.md`](../../03-delivery-lifecycle/02-discovery-and-requirements.md) (Sec 2).

- [ ] **M** `AUT-DSC.01` Current process mapped as it really happens: steps, people, systems, data, and the exceptions
- [ ] **M** `AUT-DSC.02` Volume, frequency, and peak load measured or estimated, with the basis written down
- [ ] **M** `AUT-DSC.03` The most common exceptions and special cases listed, with a decision for each (automate, route to a person, or reject)
- [ ] **M** `AUT-DSC.04` What stays manual is stated explicitly
- [ ] **M** `AUT-DSC.05` Success measures set with a baseline (time per task, error rate, cost)
- [ ] **M** `AUT-DSC.06` A named process owner on the client side who decides how the process should work
- [ ] **M** `AUT-DSC.07` The process is sound before automating it; a broken process is fixed or the risk accepted in writing
- [ ] **M** `AUT-DSC.08` A written manual fallback exists for when the automation is switched off or fails
- [ ] **M** `AUT-DSC.09` The system of record for each piece of data is identified
- [ ] **O** `AUT-DSC.10` A short time-and-cost comparison of automating against leaving it manual

## 2. Design and platform choice

*What this verifies: that the workflow is designed to cope with real-world messiness and can be understood by the next person.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 1, 3, 8), [`architecture-and-technical-decisions.md`](../../04-engineering-standards/architecture-and-technical-decisions.md) (Sec 2), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2).

- [ ] **M** `AUT-DES.01` Platform choice (low-code or code) recorded with reasons, its limits for this project, and how workflows can be exported if the platform changes
- [ ] **M** `AUT-DES.02` Trigger design chosen and recorded (event, schedule, or manual start), with why
- [ ] **M** `AUT-DES.03` Workflow diagram drawn, showing the normal path, the error paths, and the human steps
- [ ] **M** `AUT-DES.04` Field-by-field data mapping between systems written down
- [ ] **M** `AUT-DES.05` Duplicate prevention designed: a unique key per item, so a repeated event or rerun does not repeat the action
- [ ] **M** `AUT-DES.06` Rules for conflicts decided where the same data can change in two systems (which one wins)
- [ ] **M** `AUT-DES.07` Naming and notes inside workflows make each step understandable without asking the author
- [ ] **O** `AUT-DES.08` Reusable sub-workflows for repeated logic
- [ ] **O** `AUT-DES.09` Simplest design tried first before adding branching and special cases

## 3. Credentials, access and ownership

*What this verifies: that nothing stops working because an employee left, and that no one can use the automation's access for something else.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2–5), [`environments-configuration-and-secrets.md`](../../04-engineering-standards/environments-configuration-and-secrets.md) (Sec 2), [`client-constraints-and-enterprise-access.md`](../../04-engineering-standards/client-constraints-and-enterprise-access.md) (Sec 2).

- [ ] **M** `AUT-CRD.01` Automations run under dedicated service accounts, never a person's own login
- [ ] **M** `AUT-CRD.02` Each connection limited to the narrowest permissions the task needs
- [ ] **M** `AUT-CRD.03` Credentials stored in the platform's secret store, not in workflow settings, exports, screenshots, chat, or code
- [ ] **M** `AUT-CRD.04` Accounts for connected systems owned by the client, or ownership recorded where the agency owns them
- [ ] **M** `AUT-CRD.05` Token expiry and refresh handled, with an alert before a credential expires
- [ ] **M** `AUT-CRD.06` The list of who can view or edit workflows kept short and reviewed, with access removed when people leave
- [ ] **M** `AUT-CRD.07` Multi-factor authentication on the platform and on connected admin accounts
- [ ] **M** `AUT-CRD.08` A rotation procedure for credentials exists and has been tried once
- [ ] **O** `AUT-CRD.09` Separate credentials for test and production

## 4. Reliability and error handling

*What this verifies: that the automation survives the usual problems (slow services, repeated events, partial failures) and never fails silently.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2–5), [`reliability-and-resilience.md`](../../04-engineering-standards/reliability-and-resilience.md) (Sec 2–3), [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 2–3).

- [ ] **M** `AUT-REL.01` Every step safe to run twice without duplicating its effect
- [ ] **M** `AUT-REL.02` Retries use waiting between attempts and a limit
- [ ] **M** `AUT-REL.03` Rate limits and quotas of connected systems known and respected
- [ ] **M** `AUT-REL.04` Timeouts set on every call to another system
- [ ] **M** `AUT-REL.05` Partial failure in a batch handled: failed items are recorded and reported while the rest continue, as agreed
- [ ] **M** `AUT-REL.06` Failed runs kept in a queue or list where they can be inspected and rerun
- [ ] **M** `AUT-REL.07` Long lists from source systems fully read, with no silent cut-off at a page limit
- [ ] **M** `AUT-REL.08` Duplicate, missing, and out-of-order events handled
- [ ] **M** `AUT-REL.09` Concurrent runs controlled, so a new run does not clash with one still working
- [ ] **C:SCHEDULED** `AUT-REL.10` Schedules checked for time zones, daylight-saving changes, and overlap with the previous run
- [ ] **C:EVENTDRIVEN** `AUT-REL.11` Incoming webhooks authenticated and not guessable, and tolerate retries from the sender
- [ ] **M** `AUT-REL.12` Behaviour defined when a connected system changes its interface or is unavailable for a long time
- [ ] **O** `AUT-REL.13` Circuit breaker that pauses a workflow when a dependency keeps failing

## 5. Data quality and validation

*What this verifies: that bad, missing, or surprising data is caught at the door instead of being passed into business systems.*

**Source playbooks:** [`validation-across-lifecycle.md`](../../04-engineering-standards/validation-across-lifecycle.md) (Sec 2), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2).

- [ ] **M** `AUT-DAT.01` Incoming data checked for required fields, types, and formats before any step acts on it
- [ ] **M** `AUT-DAT.02` Missing or malformed data routed to a person or a holding list, not guessed or dropped
- [ ] **M** `AUT-DAT.03` Values normalised where systems differ (dates, phone numbers, currencies, names, units)
- [ ] **M** `AUT-DAT.04` Duplicate records detected before creation
- [ ] **M** `AUT-DAT.05` Transformations tested on real sample data, including odd cases
- [ ] **M** `AUT-DAT.06` Rules decided for not overwriting newer data with older data
- [ ] **M** `AUT-DAT.07` Counts reconcile between source and destination after a run
- [ ] **M** `AUT-DAT.08` Text from outside never run as code or formula in downstream systems (formula, script, and markup injection)
- [ ] **C:PII** `AUT-DAT.09` Personal data passed between steps limited to what each step needs
- [ ] **M** `AUT-DAT.10` Retention of platform execution data set so records of past runs do not keep personal or sensitive data longer than agreed
- [ ] **O** `AUT-DAT.11` Data-quality report sent to the process owner

## 6. Messages to people outside the team

*What this verifies: that the automation cannot embarrass the client or break messaging rules. A wrong or repeated message cannot be unsent.*

**Source playbooks:** [`messaging-bots-and-conversational-agents.md`](../../02-service-specialties/messaging-bots-and-conversational-agents.md) (Sec 2–4), [`04-engineering-standards/security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2).

- [ ] **C:MESSAGING** `AUT-MSG.01` Test mode sends only to approved test recipients; real sending is switched on deliberately
- [ ] **C:MESSAGING** `AUT-MSG.02` Duplicate-send prevention tested
- [ ] **C:MESSAGING** `AUT-MSG.03` Consent, opt-out, and contact preferences honoured (Legal decides the rules)
- [ ] **C:MESSAGING** `AUT-MSG.04` Channel rules respected (for example approved message templates, sending windows, provider limits)
- [ ] **C:MESSAGING** `AUT-MSG.05` Message content and wording approved by the client before go-live
- [ ] **C:MESSAGING** `AUT-MSG.06` Failed, bounced, and rejected messages detected and handled
- [ ] **C:MESSAGING** `AUT-MSG.07` Replies from recipients go to a person or system that handles them
- [ ] **C:MESSAGING** `AUT-MSG.08` No sensitive data in message text unless the channel and the client allow it
- [ ] **O** `AUT-MSG.09` Daily or per-run sending limits

## 7. Money and record-changing automations

*What this verifies: that changes to important records are limited, approved where needed, recorded, and reversible. Finance and Legal decide accounting and tax rules.*

**Source playbooks:** [`data-databases-and-test-data.md`](../../04-engineering-standards/data-databases-and-test-data.md) (Sec 2, money precision & transactions), [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2, audit logs), [`e-commerce-and-transactional-web.md`](../../02-service-specialties/e-commerce-and-transactional-web.md) (Sec 2 & 7).

- [ ] **C:RECORDS** `AUT-REC.01` Every change to a business record logged: what, when, by which workflow run, and the before and after values
- [ ] **C:RECORDS** `AUT-REC.02` A way to reverse or correct a bad run is designed and tested
- [ ] **C:RECORDS** `AUT-REC.03` The workflow tested against a sandbox or copy before touching live data
- [ ] **C:RECORDS** `AUT-REC.04` Deletions avoided, or require approval and keep a recoverable copy
- [ ] **C:FINANCIAL** `AUT-REC.05` Approval required above amounts agreed per project, with no way for the workflow to bypass it
- [ ] **C:FINANCIAL** `AUT-REC.06` Duplicate payment, invoice, or order prevention tested
- [ ] **C:FINANCIAL** `AUT-REC.07` Money handled as exact amounts, never floating-point numbers, with the currency kept with each value
- [ ] **C:FINANCIAL** `AUT-REC.08` Reconciliation against the accounting or payment system defined
- [ ] **C:FINANCIAL** `AUT-REC.09` Tax and invoice rules identified (Finance and Legal decide; Development implements)
- [ ] **O** `AUT-REC.10` Separate people for creating and approving high-value actions

## 8. Monitoring and alerting

*What this verifies: that someone finds out quickly when it breaks, and also when it quietly stops running.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2, 4, 5), [`observability-and-operational-readiness.md`](../../04-engineering-standards/observability-and-operational-readiness.md) (Sec 2–3), [`backup-recovery-and-incident-engineering.md`](../../04-engineering-standards/backup-recovery-and-incident-engineering.md) (Sec 2).

- [ ] **M** `AUT-MON.01` Failure alerts reach a real person and include the workflow, run, record, and error
- [ ] **M** `AUT-MON.02` An alert fires when an expected run does not happen (the silent-stop case)
- [ ] **M** `AUT-MON.03` Run history is accessible to the people who support it
- [ ] **M** `AUT-MON.04` Alerts grouped so repeated failures do not flood the team and get ignored
- [ ] **M** `AUT-MON.05` Platform usage and quotas monitored (task counts, API limits, plan limits, billing)
- [ ] **M** `AUT-MON.06` Credential and token expiry alerts in place
- [ ] **M** `AUT-MON.07` Alert recipients and escalation contacts written down
- [ ] **C:SELFHOSTED** `AUT-MON.08` Platform server health, disk space, and backups monitored
- [ ] **O** `AUT-MON.09` Weekly or monthly summary of runs, failures, and volume for the process owner
- [ ] **O** `AUT-MON.10` Dashboard of volume and time saved

## 9. Security and privacy

*What this verifies: that automation, which holds access to many systems, cannot become a way into them.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2–3, Sec 7), [`security-and-privacy-engineering.md`](../../04-engineering-standards/security-and-privacy-engineering.md) (Sec 2), [`environments-configuration-and-secrets.md`](../../04-engineering-standards/environments-configuration-and-secrets.md) (Sec 2).

- [ ] **M** `AUT-SEC.01` Data flow map: which systems and vendors see which data
- [ ] **M** `AUT-SEC.02` Vendor terms and data location checked for the data that passes through (Legal decides acceptability)
- [ ] **M** `AUT-SEC.03` The platform's editing interface not exposed to the public internet without strong authentication
- [ ] **M** `AUT-SEC.04` Webhook and form endpoints protected by a secret or signature, and unknown senders rejected
- [ ] **M** `AUT-SEC.05` Steps that run code or commands reviewed, with outside input never inserted into them
- [ ] **M** `AUT-SEC.06` Secrets and personal data kept out of logs, notes, and exported workflow files
- [ ] **C:SELFHOSTED** `AUT-SEC.07` Self-hosted platform kept updated, served over HTTPS, protected by login, limited to needed network access, and backed up
- [ ] **C:SELFHOSTED** `AUT-SEC.08` Platform update procedure and rollback tested
- [ ] **O** `AUT-SEC.09` Independent review of the highest-risk workflows

## 10. Steps that use AI

*What this verifies: that language-model steps cannot send wrong or manipulated results straight into business systems.*

**Source playbooks:** [`ai-applications-and-agents.md`](../../02-service-specialties/ai-applications-and-agents.md) (Sec 2–4), [`llmops-and-model-governance.md`](../../04-engineering-standards/llmops-and-model-governance.md) (Sec 2), [`./ai-applications-and-agents.md`](./ai-applications-and-agents.md).

- [ ] **C:AISTEP** `AUT-AIS.01` The AI step's output is checked or validated before any later step acts on it
- [ ] **C:AISTEP** `AUT-AIS.02` Important decisions or irreversible actions based on AI output pass through a person or a fixed rule
- [ ] **C:AISTEP** `AUT-AIS.03` Text the AI processes (emails, documents, messages) treated as untrusted, so it cannot give the workflow instructions
- [ ] **C:AISTEP** `AUT-AIS.04` Cost limit per run and a fallback when the model fails or is unavailable
- [ ] **C:AISTEP** `AUT-AIS.05` Accuracy measured on a set of real examples, and re-measured when the prompt or model changes
- [ ] **C:AISTEP** `AUT-AIS.06` Remaining AI checks completed in [`./ai-applications-and-agents.md`](./ai-applications-and-agents.md)

## 11. Testing and rollout

*What this verifies: that the automation is tried against real cases and run alongside the manual process before it is trusted.*

**Source playbooks:** [`testing-and-quality-engineering.md`](../../04-engineering-standards/testing-and-quality-engineering.md) (Sec 2), [`08-verification-and-client-acceptance.md`](../../03-delivery-lifecycle/08-verification-and-client-acceptance.md) (Sec 2), [`09-release-readiness-and-deployment.md`](../../03-delivery-lifecycle/09-release-readiness-and-deployment.md) (Sec 2).

- [ ] **M** `AUT-TST.01` Test plan built from the real process, using real sample data including exceptions
- [ ] **M** `AUT-TST.02` Tested in a test environment or with test accounts, never first on live data
- [ ] **M** `AUT-TST.03` Failure paths tested on purpose (service down, bad data, expired credential, rate limit, duplicate event)
- [ ] **M** `AUT-TST.04` Run alongside the manual process for a period agreed per project, and the outputs compared
- [ ] **M** `AUT-TST.05` Rollout started with limited volume, then widened
- [ ] **M** `AUT-TST.06` Acceptance by the process owner using their own cases
- [ ] **M** `AUT-TST.07` Switch-off and return to the manual process rehearsed
- [ ] **M** `AUT-TST.08` Peak volume tested
- [ ] **O** `AUT-TST.09` Automated tests for custom-code steps and transformations

## 12. Versioning, change and documentation

*What this verifies: that the next person can understand, change, and safely update the automation, including when the platform itself changes.*

**Source playbooks:** [`source-control-and-change-integration.md`](../../04-engineering-standards/source-control-and-change-integration.md) (Sec 2), [`technical-documentation.md`](../../04-engineering-standards/technical-documentation.md) (Sec 2), [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 5).

- [ ] **M** `AUT-DOC.01` Workflows exported or kept in version control, with a change log
- [ ] **M** `AUT-DOC.02` Separate test and production environments with a defined way to promote changes
- [ ] **M** `AUT-DOC.03` Documentation covers: process diagram, data mapping, list of connected systems, credential locations (never the secrets), and known limits
- [ ] **M** `AUT-DOC.04` Failure runbook covers the common cases: expired token, rate limit, duplicate, failed run replay, platform outage
- [ ] **M** `AUT-DOC.05` Platform version and node or connector versions recorded, with a way to test updates before applying them
- [ ] **M** `AUT-DOC.06` Third-party systems and their status pages and change notices listed
- [ ] **O** `AUT-DOC.07` Short video walkthrough of the workflow and the runbook

## 13. Handover and operation

*What this verifies: that the client can run, pause, and move the automation without the agency, and knows what it costs as volume grows.*

**Source playbooks:** [`10-handover-and-support-transition.md`](../../03-delivery-lifecycle/10-handover-and-support-transition.md) (Sec 2), [`11-operation-maintenance-and-technical-closure.md`](../../03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md) (Sec 2), [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 3 & 7).

- [ ] **M** `AUT-HND.01` Platform account, billing, and workspace owned as agreed, with owner and payer recorded
- [ ] **M** `AUT-HND.02` All credentials, connections, and webhooks listed with owner and expiry dates
- [ ] **M** `AUT-HND.03` Process owner trained on what the automation does, its limits, and how to report problems
- [ ] **M** `AUT-HND.04` Safe way to pause and restart the automation documented
- [ ] **M** `AUT-HND.05` Support and maintenance terms stated, including what is not covered (Project Delivery owns the terms)
- [ ] **M** `AUT-HND.06` Running cost and how it grows with volume explained to the client
- [ ] **M** `AUT-HND.07` Export of workflows and data possible if the client leaves the platform
- [ ] **O** `AUT-HND.08` Scheduled review of the automation against the process, since processes change

## 14. Hosting automations for several clients

*What this verifies: that one client's data, credentials, and workflows can never reach another's.*

**Source playbooks:** [`automation-and-business-systems.md`](../../02-service-specialties/automation-and-business-systems.md) (Sec 2, multi-client credential separation), [`client-constraints-and-enterprise-access.md`](../../04-engineering-standards/client-constraints-and-enterprise-access.md) (Sec 2), [`12-retirement-and-client-exit.md`](../../03-delivery-lifecycle/12-retirement-and-client-exit.md) (Sec 2).

- [ ] **C:MULTICLIENT** `AUT-MCL.01` Separate workspace, instance, or folder and credentials per client
- [ ] **C:MULTICLIENT** `AUT-MCL.02` Staff access limited to the clients they work on
- [ ] **C:MULTICLIENT** `AUT-MCL.03` Run history and logs kept separate per client
- [ ] **C:MULTICLIENT** `AUT-MCL.04` Platform and usage costs allocated per client
- [ ] **C:MULTICLIENT** `AUT-MCL.05` Offboarding procedure: revoke access, export, delete, and confirm
- [ ] **O** `AUT-MCL.06` Shared templates kept free of client data

---

## Completion summary (fill in per project)

| Section | Items that apply | Done | N/A (reason noted) | Open | Notes |
|---|---|---|---|---|---|
| 1 Process discovery | | | | | |
| 2 Design | | | | | |
| 3 Credentials and ownership | | | | | |
| 4 Reliability | | | | | |
| 5 Data quality | | | | | |
| 6 Messages to people | | | | | |
| 7 Money and records | | | | | |
| 8 Monitoring | | | | | |
| 9 Security | | | | | |
| 10 AI steps | | | | | |
| 11 Testing and rollout | | | | | |
| 12 Versioning and documentation | | | | | |
| 13 Handover | | | | | |
| 14 Multiple clients | | | | | |
| Companion checklists | | | | | |

**Proposed go-live gate:** every M item and every active C item is Done, or N/A with a reason, or a documented exception the client has accepted in writing. This applies to the companion checklists as well.

## Decisions this checklist depends on (not made here)

- Default automation platform and technology stack ([`ENG-Q01`](../../open-questions.md))
- Client-owned versus agency-managed platform accounts ([`ENG-Q02`](../../open-questions.md))
- AI tools approved for client data ([`ENG-Q06`](../../open-questions.md))
- On-call staffing and compensation ([`ENG-Q08`](../../open-questions.md))
- Messaging consent rules (Legal)
- Approval limits and accounting rules (client, Finance)
- Whether the tags above are accepted as proposed

## References to verify during the research step

Named as reference points only, not adopted standards: platform documentation on rate limits, retries, and execution data retention, messaging provider policies (these change often), and OWASP guidance on injection and access control. Applicable laws are for Legal to determine.
