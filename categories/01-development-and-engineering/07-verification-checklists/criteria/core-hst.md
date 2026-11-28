---
title: "Criteria: Core Domain, DNS, SSL and Hosting (CORE-HST)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../02-service-specialties/cloud-and-platform-engineering.md"
  - "../../04-engineering-standards/api-and-integration-engineering.md"
---

# Criteria: Core Domain, DNS, SSL and Hosting (`CORE-HST`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-HST.01`–`CORE-HST.13`. Not approved agency policy until marked `status: approved`.

---

### CORE-HST.01 - Ownership recorded for the domain, DNS, hosting, and each third-party account (client-owned or agency-owned)
- **Tag:** M — Prevents billing disputes and account stranding at launch or client exit (`ENG-Q02`, `ENG-Q09`).
- **Satisfied when:** Project handover/infra register records account owner and billing payer for domain registrar, DNS host, cloud hosting, and vendor accounts.
- **Evidence:** Account & billing ownership table in project docs.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (`ENG-Q02`, `ENG-Q09`) & `api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.02 - Registrar and DNS logins held by the right owner, with strong passwords and MFA
- **Tag:** M — Protects domain and DNS records against account takeover and traffic hijacking.
- **Satisfied when:** Registrar and DNS provider accounts use client-approved ownership, unique vault-stored credentials, and hardware/TOTP MFA enabled.
- **Evidence:** MFA-enabled account confirmation note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.03 - DNS records documented (A, AAAA, CNAME, MX, TXT)
- **Tag:** M — Enables rapid recovery or DNS migration without breaking email or subdomains.
- **Satisfied when:** Active `A`, `AAAA`, `CNAME`, `MX`, and `TXT` records are exported or documented in the project infra notes before launch.
- **Evidence:** Exported DNS zone file or record table in repo/runbook.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-documentation.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.04 - TLS certificate valid and auto-renewing, with an alert if renewal fails
- **Tag:** M — Prevents production outages caused by expired SSL/TLS certificates.
- **Satisfied when:** Production TLS certificate validates cleanly via managed auto-renewal (e.g., Let's Encrypt, ACM, Cloudflare — candidate examples) with expiry/renewal monitoring enabled.
- **Evidence:** TLS check output + cert-expiry monitor confirmation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.05 - HTTP to HTTPS redirect and one canonical host
- **Tag:** M — Prevents mixed-protocol sessions and duplicate `www` vs. apex hostname indexing.
- **Satisfied when:** `http://` redirects (`301`/`308`) to `https://`, and secondary host (`www` or apex) redirects cleanly to the single canonical hostname.
- **Evidence:** `curl -I` header output verifying canonical `301`/`308` redirects.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/criteria/core-sec.md` (`CORE-SEC.01`) & `web-seo.md` (`WEB-SEO.02`). Confidence: `HIGH`.

### CORE-HST.06 - Email-related DNS records correct if the domain sends or receives email
- **Tag:** M — Prevents breaking client corporate email or transactional mail deliverability during DNS changes.
- **Satisfied when:** `MX`, `SPF`, `DKIM`, and `DMARC` records are verified intact after DNS updates (and untouched for client mail servers during web host cutover).
- **Evidence:** `dig`/DNS lookup verification of `MX`/`TXT` records post-cutover.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/criteria/mod-msg.md` (`MOD-MSG.02`). Confidence: `HIGH`.

### CORE-HST.07 - Domain and certificate expiry dates tracked
- **Tag:** M — Gives advance notice before manual domain renewals or non-managed certs lapse.
- **Satisfied when:** Domain renewal date (and any manual cert expiry) is logged in the handover calendar / monitoring tool with client/Delivery owner.
- **Evidence:** Expiry entry in handover register or uptime monitor.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/10-handover-and-support-transition.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.08 - Hosting sized for expected traffic, with known limits and costs
- **Tag:** M — Prevents under-provisioned instances from crashing at launch or unbudgeted autoscaling surprises.
- **Satisfied when:** Selected hosting plan/tier documents CPU/RAM/bandwidth/DB limits and estimated monthly cost aligned with client expectations.
- **Evidence:** Hosting sizing & cost note in `ARCHITECTURE.md` / scoping doc.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.09 - Hosting region considered for latency and data-location rules
- **Tag:** M — Aligns server region with primary user geography and Legal data-residency requirements.
- **Satisfied when:** Production region is documented and confirmed against user latency needs and Legal/client data-residency constraints.
- **Evidence:** Region selection note in `ARCHITECTURE.md` + Legal confirmation if regulated.
- **Basis:** `categories/01-development-and-engineering/open-questions.md` (Sec 3.2, GDPR/DPDP). Confidence: `HIGH`.

### CORE-HST.10 - DNS TTL lowered before cutover, and the old host kept until the switch is proven
- **Tag:** C:MIGRATION — Minimizes DNS propagation lag during launch and allows instant rollback to the old host.
- **Satisfied when:** DNS TTL is lowered (e.g., to `300s`) ahead of migration cutover and the previous host remains live until post-cutover smoke checks pass.
- **Evidence:** Pre-cutover DNS TTL screenshot + cutover checklist log.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/modernization-and-migrations.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.11 - CDN and DDoS protection
- **Tag:** O — Improves global edge caching and absorbs volumetric traffic spikes.
- **Satisfied when:** Public traffic routes through an edge CDN/DDoS proxy with verified cache rules and SSL termination.
- **Evidence:** CDN DNS/proxy config screenshot.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/performance-and-capacity.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.12 - Infrastructure defined as code
- **Tag:** O — Makes cloud provisioning repeatable, peer-reviewed, and auditable.
- **Satisfied when:** Cloud resources are declared in versioned IaC files (e.g., Terraform, OpenTofu, Pulumi, CDK — candidate examples) reviewed via PR.
- **Evidence:** IaC directory in repo + PR plan/apply log.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/cloud-and-platform-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-HST.13 - Staging protected by a password
- **Tag:** O — Prevents search engines and unauthorized users from indexing or accessing pre-release staging builds.
- **Satisfied when:** Staging environment requires HTTP basic auth, VPN, or preview-auth login, and returns `noindex` headers.
- **Evidence:** Unauthenticated staging request returning `401`/`403` + `X-Robots-Tag: noindex`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `HIGH`.
