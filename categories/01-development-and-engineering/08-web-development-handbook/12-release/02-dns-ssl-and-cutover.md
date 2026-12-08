---
title: "DNS, SSL, and Cutover"
document_type: topic
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "./README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# DNS, SSL, and Cutover

## 1. Purpose & Scope
Execute domain cutover smoothly with minimal downtime and zero broken HTTPS.

## 2. Roles & Handoffs
Tech Lead / DevOps manages DNS & SSL; Client provides registrar access if client-owned.

## 3. When It Applies
All launches involving custom domains or migrations.

## 4. Core Standards & Rules
- Lower DNS TTL (e.g., to 300s) 24–48 hours before cutover where possible.
- Verify SSL certificate provisioning, apex/www canonical redirect, and legacy `301` redirects immediately after switch.

## 5. Practical Steps
1. Snapshot existing DNS records (A, AAAA, CNAME, MX, TXT/SPF/DKIM) before any edit.
2. Apply cutover records and verify propagation + HTTPS.

## 6. Verification Criteria
- [ ] Domain resolves over HTTPS with valid certificate and intact MX/email records.

## 7. Evidence & Artifacts
- Pre-cutover DNS snapshot and post-cutover `dig`/HTTPS verification.

## 8. Common Pitfalls & Open Questions
- Overwriting MX or TXT/SPF records during website DNS cutover and breaking client email!

## Verification Checkbook (`WEB-INF` — 18 items)

- [ ] **M** `WEB-INF.01` Ownership of domain, DNS, hosting, and every account recorded. *Verify:* account register.
- [ ] **M** `WEB-INF.02` Registrar, DNS, hosting, cloud, repository, and analytics consoles all have multi-factor authentication. *Verify:* settings screenshots.
- [ ] **M** `WEB-INF.03` Domain lock and auto-renew on; expiry dates tracked. *Verify:* registrar settings.
- [ ] **M** `WEB-INF.04` DNS records documented; certificate authority restriction record (CAA) set. *Verify:* DNS lookup.
- [ ] **M** `WEB-INF.05` No dangling DNS records pointing at removed services (subdomain takeover). *Verify:* DNS review.
- [ ] **M** `WEB-INF.06` Certificate valid, auto-renewing, with an alert if renewal fails. *Verify:* certificate test and alert test.
- [ ] **M** `WEB-INF.07` Only modern TLS versions and strong settings. *Verify:* TLS scan.
- [ ] **M** `WEB-INF.08` Servers, images, and platform kept patched; patch process defined. *Verify:* patch record.
- [ ] **M** `WEB-INF.09` Database and admin tools in private networks or behind access controls. *Verify:* external scan.
- [ ] **M** `WEB-INF.10` Firewall allows only needed ports. *Verify:* port scan.
- [ ] **M** `WEB-INF.11` Cloud roles follow least privilege; no shared root accounts. *Verify:* role list.
- [ ] **M** `WEB-INF.12` Hosting sized for expected load with known limits, quotas, and costs. *Verify:* capacity note.
- [ ] **M** `WEB-INF.13` Email-related DNS records correct if the domain sends or receives mail. *Verify:* record checker.
- [ ] **C:HIGHTRAFFIC** `WEB-INF.14` CDN and caching rules defined, with cache-invalidation steps. *Verify:* header and purge test.
- [ ] **C:HIGHTRAFFIC** `WEB-INF.15` Bot and denial-of-service protection configured. *Verify:* settings and test.
- [ ] **C:MIGRATION** `WEB-INF.16` DNS lifetime lowered before cutover; old host kept until the switch is proven. *Verify:* change record.
- [ ] **O** `WEB-INF.17` Infrastructure defined as code. *Verify:* repository.
- [ ] **O** `WEB-INF.18` Web application firewall. *Verify:* settings.
