---
title: "Module: Email, SMS and Messaging (MOD-MSG)"
document_type: checklist
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../02-service-specialties/messaging-bots-and-conversational-agents.md"
---

# Module: Email, SMS and Messaging (`MOD-MSG`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** All `M` / `C` / `O` tags are **proposals** for founder review. Not approved policy until `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Applies when:** `EMAIL` flag is active.

## Email, SMS and Messaging

Verifies reputable ESP usage, DNS authentication (SPF, DKIM, DMARC), sender identity, header-injection prevention, bounce handling, queued delivery, spam-folder testing, and platform consent/template compliance. Prevents silent spam-folder drops, domain blacklisting, and header-injection relay abuse.

**Source playbooks:** [`api-and-integration-engineering.md`](../../04-engineering-standards/api-and-integration-engineering.md) (Sec 3), [`messaging-bots-and-conversational-agents.md`](../../02-service-specialties/messaging-bots-and-conversational-agents.md) (Sec 2 & 7), [`coverage-gap-register.md`](../../coverage-gap-register.md) (GAP-09).

- [ ] **C:EMAIL** `MOD-MSG.01` Transactional email sent through a reputable provider, not the web server's own mail
- [ ] **C:EMAIL** `MOD-MSG.02` SPF, DKIM, and DMARC records set for the sending domain and verified
- [ ] **C:EMAIL** `MOD-MSG.03` Sender and reply-to addresses set deliberately
- [ ] **C:EMAIL** `MOD-MSG.04` Forms that send email cannot be abused for header injection or spam relay
- [ ] **C:EMAIL** `MOD-MSG.05` Bounces and complaints handled
- [ ] **C:EMAIL** `MOD-MSG.06` Messages sent through a queue with retries
- [ ] **C:EMAIL** `MOD-MSG.07` Emails tested in major mail clients and checked for spam-folder delivery
- [ ] **C:EMAIL** `MOD-MSG.08` Emails and notifications tested end to end
- [ ] **C:EMAIL** `MOD-MSG.09` Unsubscribe and consent handled for marketing messages (Legal decides the rules)
- [ ] **C:EMAIL** `MOD-MSG.10` Messaging platform terms understood (for example WhatsApp Business template approval)
- [ ] **O** `MOD-MSG.11` Branded email templates tested across clients
- [ ] **O** `MOD-MSG.12` Dashboard or alerts on sending reputation
