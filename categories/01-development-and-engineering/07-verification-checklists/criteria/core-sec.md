---
title: "Criteria: Core Security (CORE-SEC)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../04-engineering-standards/environments-configuration-and-secrets.md"
  - "../../04-engineering-standards/dependencies-and-software-supply-chain.md"
---

# Criteria: Core Security (`CORE-SEC`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed background criteria for `CORE-SEC.01`–`CORE-SEC.20`. Not approved agency policy until marked `status: approved`.

---

### CORE-SEC.01 - Whole site served over HTTPS; HTTP redirects to HTTPS
- **Tag:** M — Plaintext HTTP exposes credentials and session tokens on any untrusted network.
- **Why required:** Serving pages or APIs over unencrypted HTTP exposes login credentials, session cookies, and user data to network interception and content tampering.
- **Satisfied when:** Requesting `http://` on the production domain returns a permanent redirect (`301` or `308`) to `https://`, the TLS certificate validates without browser warnings, and HSTS (`Strict-Transport-Security`) is enabled where all subdomains support HTTPS.
- **Evidence:** HTTP response/header capture or validator output from staging/production.
- **Reference values:** TLS 1.3 recommended in `04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); OWASP HTTP Headers Cheat Sheet recommends `Strict-Transport-Security: max-age=31536000; includeSubDomains` (`https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html`, OWASP Foundation, accessed 2026-11-28 — reference, not policy; verify before adoption).
- **Decide per project:** Whether `preload` or `includeSubDomains` can be safely enabled on HSTS depending on client legacy subdomains (Development with client).
- **N/A when:** Purely local offline CLI/desktop tools with no web endpoint (never N/A for deployed websites or web APIs).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Cryptographic Baseline"). Confidence: `REPO`.

### CORE-SEC.02 - Reviewed against the current OWASP Top 10 risk categories, noting how each is handled or why it does not apply
- **Tag:** M — Prevents whole classes of common web vulnerabilities from being overlooked in ad-hoc checks.
- **Why required:** Ad-hoc security checks miss entire classes of common web vulnerabilities (such as Broken Access Control, Injection, or Misconfiguration) that attackers routinely exploit first.
- **Satisfied when:** A brief 10-line review note in the project PR or docs lists each category of the current OWASP Top 10 (2025 edition) and records either the concrete control implemented or a one-line N/A reason.
- **Evidence:** Store console/CI build configuration and signed release artifact log.
- **Reference values:** OWASP Top 10:2025 (current edition, in which A01 Broken Access Control absorbs SSRF) (`https://owasp.org/Top10/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy; verify before adoption).
- **Decide per project:** Depth of formal threat modeling vs. checklist review per project risk tier (`01-engineering-governance/project-risk-and-tailoring.md`, Development).
- **N/A when:** Never N/A for production web deliverables.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "OWASP Top 10 Defenses"). Confidence: `EXTERNAL`.

### CORE-SEC.03 - Database queries parameterised; no SQL built by string concatenation
- **Tag:** M — Prevents SQL injection leading to full database exfiltration or destruction.
- **Why required:** Concatenating user-supplied strings directly into SQL queries allows attackers to execute arbitrary SQL commands, read entire databases, bypass authentication, or delete client records.
- **Satisfied when:** Code inspection and SAST scan confirm all database queries use parameterized placeholders (`$1`, `?`) or type-safe ORM query builders, with zero raw string interpolation/concatenation of user input into SQL statements (and dynamic sort/table identifiers validated against strict allow-lists).
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Reference values:** OWASP SQL Injection Prevention Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** none
- **N/A when:** Static sites or systems with zero SQL/NoSQL query execution.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "OWASP Top 10 Defenses"). Confidence: `REPO`.

### CORE-SEC.04 - Output encoded to prevent cross-site scripting; user-supplied HTML sanitised if allowed at all
- **Tag:** M — Prevents stored/reflected XSS account hijacking.
- **Why required:** Rendering unescaped user input in HTML, attributes, or URLs allows attackers to inject malicious JavaScript (XSS) to steal session tokens, hijack admin accounts, or deface the site.
- **Satisfied when:** Templates/UI components use context-aware auto-escaping by default, unsafe raw-HTML sinks (such as `dangerouslySetInnerHTML`, `v-html`, or `innerHTML`) are absent or strictly wrapped in a vetted allow-list HTML sanitizer (candidate examples: DOMPurify, sanitize-html), and `javascript:`/`data:` URLs are blocked in user-supplied links.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Reference values:** OWASP Cross Site Scripting Prevention Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether rich HTML input is permitted at all (Product/Development).
- **N/A when:** Pure backend JSON APIs with no HTML rendering (still must return `Content-Type: application/json` and `X-Content-Type-Options: nosniff`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `validation-across-lifecycle.md` (Sec 3). Confidence: `REPO`.

### CORE-SEC.05 - Security headers set (content security policy where feasible, content-type sniffing off, clickjacking protection, referrer policy)
- **Tag:** M — Mitigates clickjacking, MIME-sniffing execution, and unauthorized script injection at low cost.
- **Why required:** Missing browser security headers leave users exposed to clickjacking iframe attacks, MIME-sniffing script execution, and uncontrolled third-party script injection.
- **Satisfied when:** An HTTP response inspection (`curl -I` or browser DevTools on production/staging) shows `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (or CSP `frame-ancestors`), `Referrer-Policy` (such as `strict-origin-when-cross-origin`), and a `Content-Security-Policy` header (or documented reason if a third-party CMS/script blocks strict CSP).
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** OWASP HTTP Headers Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html`, OWASP Foundation, accessed 2026-11-28 — reference, not policy; verify before adoption).
- **Decide per project:** Allowed third-party domains in `Content-Security-Policy` and framing rules if the site is embedded by partners (Development with Marketing/Client).
- **N/A when:** Non-HTTP CLI/desktop tools.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 3, "Security Headers by Default"). Confidence: `REPO`.

### CORE-SEC.06 - Cookies marked Secure and, where possible, HttpOnly, with a SameSite value
- **Tag:** M — Protects session and preference cookies from interception, XSS theft, and cross-site transmission.
- **Why required:** Cookies lacking `Secure`, `HttpOnly`, and `SameSite` can be transmitted over cleartext HTTP, read by client-side JavaScript during an XSS flaw, or attached automatically to cross-site CSRF requests.
- **Satisfied when:** Browser DevTools Application/Cookies inspection confirms every authentication or session cookie carries `Secure`, `HttpOnly`, and `SameSite=Lax` or `SameSite=Strict` (or documented justification where `SameSite=None; Secure` is required for cross-site embeds).
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** none
- **Decide per project:** `SameSite=Lax` vs. `Strict` vs. `None` when cross-domain SSO or iframe embeds are required (Development).
- **N/A when:** Stateless sites/APIs that set zero cookies (confirm zero `Set-Cookie` headers are emitted).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "OWASP Top 10 Defenses"). Confidence: `REPO`.

### CORE-SEC.07 - Secrets kept out of the repository and client code; any leaked secret rotated
- **Tag:** M — Exposed keys in Git or client bundles lead to immediate account compromise and billing theft.
- **Why required:** API keys, database passwords, or signing secrets committed to Git history or bundled into client-side JavaScript can be extracted in seconds by automated bots, causing immediate account compromise or financial loss.
- **Satisfied when:** Automated secret scanner (candidate tool: Gitleaks) reports 0 findings across the repository working tree and Git history, client bundle inspection confirms zero private keys, and any previously exposed secret has a logged rotation confirmation.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** none
- **Decide per project:** Approved secret manager tool (`environments-configuration-and-secrets.md` Sec 5, Development).
- **N/A when:** Never N/A for any code repository.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2). Confidence: `REPO`.

### CORE-SEC.08 - Dependencies scanned for known vulnerabilities; critical ones fixed before launch
- **Tag:** M — Shipping known Critical CVEs exposes apps to automated public exploits.
- **Why required:** Shipping third-party libraries with known Critical/High CVEs exposes the application to public automated exploits even when first-party code is secure.
- **Satisfied when:** Package vulnerability scanner output (candidate tools: `npm audit`, `pip-audit`, Trivy, Dependabot) runs cleanly before release with zero unpatched Critical vulnerabilities (or documented non-exploitability/mitigation exception approved per `01-engineering-governance/exceptions-and-escalation.md`).
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Reference values:** none
- **Decide per project:** Blocking CVE severity threshold (Critical only vs. High+Critical, tracked in `dependencies-and-software-supply-chain.md` Sec 5, Development).
- **N/A when:** Zero external packages or static HTML-only sites with no build dependencies.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2 & 5); `security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-SEC.09 - Admin, database, and server access restricted; unused accounts, ports, and services closed
- **Tag:** M — Closes direct administrative and network attack paths.
- **Why required:** Leftover contractor accounts, open SSH/database ports, or unnecessary background services give attackers direct entry points to the server and client data.
- **Satisfied when:** Firewall/security-group rules expose only required public ports (typically 80/443), SSH/admin panels are IP-restricted or behind VPN/MFA, and the user access list contains only active authorized personnel.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Reference values:** none
- **Decide per project:** Access allowlists and named authorized admin users (Client/Project Delivery and Development).
- **N/A when:** Fully serverless/static PaaS deployments with no customer-managed OS ports or server instances (still verify admin user list in PaaS console).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/client-constraints-and-enterprise-access.md` (Sec 2, Least Privilege & Offboarding); partial `GAP: repo is silent` on OS port/service hardening. Confidence: `REPO`.

### CORE-SEC.10 - Default credentials, sample data, debug mode, and test endpoints removed from production
- **Tag:** M — Prevents trivial admin takeover and environment/route disclosure on launch.
- **Why required:** Leaving `DEBUG=true`, default CMS admin passwords, seeded test users, or `/test` endpoints in production leaks environment variables, internal routes, and easy admin login paths.
- **Satisfied when:** Production environment config confirms `DEBUG`/`NODE_ENV` is set to production mode, test/seed users are absent from the production database, and test/swagger-dev endpoints are disabled or access-restricted.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Whether API documentation endpoints remain public (`PUBLICAPI`) or disabled in production (Development).
- **N/A when:** Never N/A for production deployments.
- **Basis:** `GAP: repo is silent` (not explicitly listed in `security-and-privacy-engineering.md`). Confidence: `UNVERIFIED`.

### CORE-SEC.11 - Error messages and stack traces hidden from users
- **Tag:** M — Prevents leaking framework versions, file paths, and SQL internals to attackers.
- **Why required:** Raw stack traces, SQL errors, or file paths shown to end users reveal framework versions, database schemas, and internal structure that help attackers craft exploits.
- **Satisfied when:** Triggering an intentional 404, 400 validation error, and 500 server error in staging/production returns generic user-friendly pages or structured RFC 7807 error payloads containing zero stack traces, SQL statements, or internal file paths.
- **Evidence:** Monitoring/alert configuration or staging telemetry/log screenshot.
- **Reference values:** none
- **Decide per project:** Error response format (RFC 7807 for APIs per `api-and-integration-engineering.md`, custom HTML error page for web; Development).
- **N/A when:** Never N/A for user-facing web apps or APIs.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 3, "without exposing internal stack traces"); `api-and-integration-engineering.md` (Sec 2). Confidence: `REPO`.

### CORE-SEC.12 - Server-side request forgery (SSRF) considered wherever the server fetches user-supplied URLs
- **Tag:** M — Prevents attackers from pivoting through the server into cloud metadata or internal services.
- **Why required:** Allowing the server to fetch arbitrary user-supplied URLs (for example link previews, webhook callbacks, or image-by-URL imports) enables attackers to probe internal networks or steal cloud metadata credentials (`169.254.169.254`).
- **Satisfied when:** Either (1) the application fetches zero user-supplied URLs, or (2) all server-side URL fetchers enforce scheme allow-lists (`https` only), block private/loopback/link-local IP ranges after DNS resolution, disable HTTP redirects (or re-validate redirect targets), and are covered by a negative test against `127.0.0.1` / `169.254.169.254`.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** OWASP Server Side Request Forgery Prevention Cheat Sheet (`https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html`, OWASP Foundation, accessed 2026-11-28 — reference, not policy); absorbed into A01:2025 Broken Access Control in OWASP Top 10:2025.
- **Decide per project:** Allowed external domains/ports if URL fetching is a core product feature (Development).
- **N/A when:** Server never initiates outbound HTTP/network requests to user-supplied or dynamically constructed URLs/hostnames.
- **Basis:** `GAP: repo is silent` (SSRF is not currently mentioned in `security-and-privacy-engineering.md`). Confidence: `EXTERNAL`.

### CORE-SEC.13 - Personal data minimised and protected in transit and at rest
- **Tag:** M — Core privacy-by-design safeguard limiting breach blast radius.
- **Why required:** Storing unencrypted or excessive personal data violates GDPR/DPDP Act security-of-processing obligations and turns infrastructure leaks into reportable data breaches.
- **Satisfied when:** Production uses TLS in transit (`CORE-SEC.01`), provider-managed or disk/column encryption at rest is enabled on databases, backups, and object buckets, and stored fields match the minimized inventory in `CORE-REQ.07` / `MOD-DB.15`.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** AES-256 or ChaCha20-Poly1305 at rest and TLS 1.3 in transit cited in `04-engineering-standards/security-and-privacy-engineering.md` (Sec 2 — reference, not approved policy; verify before adoption).
- **Decide per project:** Whether customer-managed KMS keys or extra column-level encryption are required by client/Legal (`12-legal-security-and-risk-management`).
- **N/A when:** Application collects, transmits, and stores zero personal data (HTTPS in transit still applies via `CORE-SEC.01`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `data-databases-and-test-data.md` (Sec 2). Confidence: `REPO`.

### CORE-SEC.14 - Basic security testing done before launch (authentication, forms, access control, headers)
- **Tag:** M — Verifies runtime security controls actually work rather than assuming linters caught everything.
- **Why required:** Automated linters do not catch business-logic authorization flaws (IDOR), missing form validation, or misconfigured production headers.
- **Satisfied when:** A pre-launch test log records manual or automated verification of (1) unauthenticated access rejection on protected routes, (2) cross-user ID tampering (IDOR) rejection, (3) malformed/script form input rejection, and (4) live HTTP security headers (`CORE-SEC.05`).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** none
- **Decide per project:** Scope of additional testing per project risk tier (`project-risk-and-tailoring.md`, Development).
- **N/A when:** Never N/A for production launches.
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/08-verification-and-client-acceptance.md` (Sec 2, "Pre-release security verification"); `security-and-privacy-engineering.md` (Sec 5). Confidence: `REPO`.

### CORE-SEC.15 - Automated security scanning in the build pipeline (dependencies, secrets, static analysis)
- **Tag:** O
- **Why worth doing:** Catches leaked secrets, known vulnerable packages, and common code flaws automatically on every PR without manual review fatigue.
- **Do it when:** Tier 2 and Tier 3 ongoing builds or any repo with multiple contributors (`ci-cd-and-release-engineering.md` Sec 2).
- **Satisfied when:** CI workflow config runs automated secret scanning, dependency audit, and SAST checks on pull requests or release branches and records pass/fail status in PR checks.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2.1 & 2.2). Confidence: `REPO`.

### CORE-SEC.16 - WAF or CDN-level protection, and bot protection on public forms
- **Tag:** O
- **Why worth doing:** Absorbs automated credential stuffing, DDoS spikes, and spam form floods before traffic reaches origin compute or database resources.
- **Do it when:** Publicly exposed high-traffic sites, e-commerce checkouts, or sites experiencing bot/spam abuse.
- **Satisfied when:** DNS routes through a WAF/CDN proxy with managed rules enabled, and public forms enforce rate limiting, honeypot, or human verification challenge.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Basis:** `GAP: repo is silent` (form anti-spam/CAPTCHA is logged as `ABSENT (Sub-item Pending)` in `coverage-gap-register.md` GAP-11). Confidence: `UNVERIFIED`.

### CORE-SEC.17 - Threat-model session: list assets, attackers, and abuse cases
- **Tag:** O
- **Why worth doing:** Uncovers design-level abuse paths (such as coupon stacking, scraping, or privilege escalation) before code is written.
- **Do it when:** Tier 3 high-assurance systems, multi-tenant SaaS, payment flows, or autonomous AI agents.
- **Satisfied when:** A short Markdown note in the design doc lists critical assets, trust boundaries, likely attacker profiles, and mapped mitigations.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 3, "Lightweight Threat Modeling (STRIDE-lite)"). Confidence: `REPO`.

### CORE-SEC.18 - Vulnerability reporting contact (security.txt)
- **Tag:** O
- **Why worth doing:** Gives security researchers a clear, private channel to report flaws responsibly instead of posting exploits publicly.
- **Do it when:** Public SaaS products, client portals, or enterprise builds where security posture matters.
- **Satisfied when:** `https://<domain>/.well-known/security.txt` returns HTTP 200 with a valid `Contact:` and `Expires:` field conforming to RFC 9116.
- **Evidence:** HTTP response/header capture or validator output from staging/production.
- **Basis:** `GAP: repo is silent`. Confidence: `UNVERIFIED`.

### CORE-SEC.19 - Subresource integrity for third-party scripts
- **Tag:** O
- **Why worth doing:** Prevents a compromised third-party CDN from injecting malicious JavaScript into the client's site.
- **Do it when:** Loading pinned static scripts or stylesheets from external CDNs rather than self-hosting.
- **Satisfied when:** Every external `<script>`/`<link>` tag loading a versioned third-party asset includes a valid `integrity="sha384-..."` (or `sha256`/`sha512`) and `crossorigin="anonymous"` attribute, or third-party assets are self-hosted.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Basis:** `GAP: repo is silent`. Confidence: `UNVERIFIED`.

### CORE-SEC.20 - Independent penetration test for high-risk projects
- **Tag:** O
- **Why worth doing:** Provides independent third-party assurance against complex chained exploits before regulated or high-value launches.
- **Do it when:** Tier 3 regulated systems (fintech, healthcare, enterprise SaaS) when contracted and funded by the client.
- **Satisfied when:** An external security assessor delivers a penetration test report, and all Critical/High findings are remediated and re-tested (or formally accepted in writing by the client/Legal).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 7 & 8, "independent third-party penetration test"). Confidence: `REPO`.
