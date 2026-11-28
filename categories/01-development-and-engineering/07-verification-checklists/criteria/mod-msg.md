---
title: "Criteria: Email, SMS and Messaging Module (MOD-MSG)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../modules/email-sms-and-messaging.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
  - "../../02-service-specialties/messaging-bots-and-conversational-agents.md"
---

# Criteria: Email, SMS and Messaging (`MOD-MSG`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `MOD-MSG.01`–`MOD-MSG.12`. Not approved agency policy until marked `status: approved`.

---

### MOD-MSG.01 - Transactional email sent through a reputable provider, not the web server's own mail
- **Tag:** C:EMAIL — Prevents IP blacklisting and silent spam-folder drops caused by raw `sendmail`/app-server SMTP.
- **Satisfied when:** All transactional emails send via an authenticated ESP API/SMTP relay (e.g., Postmark, Resend, AWS SES — candidate examples) under client-owned billing (`ENG-Q17`), never local server `sendmail`.
- **Evidence:** ESP integration config + client account-ownership confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3) & `open-questions.md` (`ENG-Q17`). Confidence: `HIGH`.

### MOD-MSG.02 - SPF, DKIM, and DMARC records set for the sending domain and verified
- **Tag:** C:EMAIL — Proves domain authenticity to receiving mail servers and prevents domain spoofing.
- **Satisfied when:** DNS `TXT` records for `SPF`, `DKIM`, and `DMARC` (`p=quarantine` or `p=reject` where agreed, or baseline `p=none` with reporting) pass verification in the ESP console and DNS lookup.
- **Evidence:** DNS/ESP domain-verification screenshot or `dig` output.
- **Basis:** `categories/01-development-and-engineering/coverage-gap-register.md` (GAP-09) & RFC 7208/6376/7489 (`external`). Confidence: `HIGH`.

### MOD-MSG.03 - Sender and reply-to addresses set deliberately
- **Tag:** C:EMAIL — Ensures user replies route to monitored support inboxes rather than `noreply` black holes or developer emails.
- **Satisfied when:** Production `From` and `Reply-To` addresses use client-approved domain addresses verified in the ESP, with zero personal/developer emails in config.
- **Evidence:** Env/email config inspection showing approved `From`/`Reply-To`.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `HIGH`.

### MOD-MSG.04 - Forms that send email cannot be abused for header injection or spam relay
- **Tag:** C:EMAIL — Blocks attackers from injecting `Bcc:`/`Cc:` headers or turning contact forms into open spam relays.
- **Satisfied when:** User inputs are stripped of `\r`/`\n` before populating email headers, recipient addresses are server-fixed (never user-supplied for arbitrary relay), and public forms enforce rate limits (`MOD-API.10`).
- **Evidence:** Mailer/form validation code + newline-injection negative test.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### MOD-MSG.05 - Bounces and complaints handled
- **Tag:** C:EMAIL — Protects domain sender reputation by suppressing hard-bounced and spam-complained addresses automatically.
- **Satisfied when:** ESP bounce/complaint webhooks (or ESP suppression lists) mark hard-bounced/complained addresses as suppressed so future non-critical sends are skipped.
- **Evidence:** ESP suppression config or bounce-webhook handler test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3). Confidence: `MEDIUM`.

### MOD-MSG.06 - Messages sent through a queue with retries
- **Tag:** C:EMAIL — Prevents slow ESP API calls from timing out user HTTP requests or dropping messages during transient outages.
- **Satisfied when:** Outbound email/SMS/WhatsApp dispatches run via an async background queue with bounded exponential backoff + jitter (`MOD-API.06`).
- **Evidence:** Async queue worker config + retry/DLQ verification log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3, "Communications"). Confidence: `HIGH`.

### MOD-MSG.07 - Emails tested in major mail clients and checked for spam-folder delivery
- **Tag:** C:EMAIL — Catches broken HTML layouts and spam-triggering templates before launch.
- **Satisfied when:** Core transactional emails are rendered and verified across major clients (Gmail, Outlook, Apple Mail) and land in inbox (not spam) during staging QA.
- **Evidence:** Staging inbox delivery test screenshots/check log.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2). Confidence: `MEDIUM`.

### MOD-MSG.08 - Emails and notifications tested end to end
- **Tag:** C:EMAIL — Verifies dynamic variables, deep links, and trigger conditions work in staging.
- **Satisfied when:** End-to-end staging tests trigger each notification type (sign-up, reset, receipt, alert) and confirm accurate rendered data and working links.
- **Evidence:** Staging E2E notification QA checklist/log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/testing-and-quality-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-MSG.09 - Unsubscribe and consent handled for marketing messages (Legal decides the rules)
- **Tag:** C:EMAIL — Prevents anti-spam law violations (GDPR, CAN-SPAM, DPDP) on non-transactional messaging.
- **Satisfied when:** Marketing/promotional sends check explicit user opt-in consent and include a working one-click unsubscribe link honoring Legal-approved rules.
- **Evidence:** Legal consent sign-off + unsubscribe endpoint test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### MOD-MSG.10 - Messaging platform terms understood (for example WhatsApp Business template approval)
- **Tag:** C:EMAIL — Prevents last-minute launch blocks from unapproved WhatsApp/SMS templates or sender-ID registration.
- **Satisfied when:** Required SMS sender IDs / DLT / WhatsApp Business templates are submitted and approved in the client's vendor account prior to launch.
- **Evidence:** Approved template/sender-ID status screenshot (or N/A if email-only).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/messaging-bots-and-conversational-agents.md` (Sec 2 & 7). Confidence: `HIGH`.

### MOD-MSG.11 - Branded email templates tested across clients
- **Tag:** O — Ensures dark-mode, mobile, and Outlook table layouts render cleanly for branded campaigns.
- **Satisfied when:** Branded templates pass cross-client rendering previews (desktop, mobile, dark mode) with working fallback fonts/alt text.
- **Evidence:** Email rendering preview screenshots.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ux-ui-and-accessibility.md` (Sec 2). Confidence: `MEDIUM`.

### MOD-MSG.12 - Dashboard or alerts on sending reputation
- **Tag:** O — Alerts the team early if bounce or complaint rates spike.
- **Satisfied when:** ESP dashboard alerts notify the team when bounce or spam-complaint rates exceed vendor warning thresholds.
- **Evidence:** ESP reputation alert rule screenshot.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2). Confidence: `MEDIUM`.
