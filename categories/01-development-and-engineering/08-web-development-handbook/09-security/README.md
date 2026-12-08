---
title: "09 — Security"
document_type: index
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../00-start-here/README.md"
---

> **PROPOSED DRAFT** — not approved company policy until marked approved.

# 09 — Security

Threat modelling, OWASP Top 10 review, injection/XSS, headers/TLS/cookies, secrets/access control, SSRF, rate limiting, security testing, supply chain, privacy/DSAR, and pre-release gate.

## Topics in This Section

| Topic | Focus |
| --- | --- |
| [Threat Modelling and Secure Design](./01-threat-modelling-and-secure-design.md) | Lightweight STRIDE-style risk check before building. |
| [OWASP Top 10 Review](./02-owasp-top-10-review.md) | Systematic check against common web application vulnerabilities. |
| [Injection and XSS Prevention](./03-injection-and-xss-prevention.md) | Parameterized queries, output encoding, and rich-text sanitization. |
| [Headers, TLS, and Cookies](./04-headers-tls-and-cookies.md) | HTTPS enforcement, security headers, CSP, and cookie flags. |
| [Secrets and Access Control](./05-secrets-and-access-control.md) | Least privilege, key rotation, and RBAC enforcement. |
| [SSRF and Path Traversal](./06-ssrf-and-path-traversal.md) | Protecting internal networks and filesystems from user-controlled URLs/paths. |
| [Rate Limiting and Bot Protection](./07-rate-limiting-and-bot-protection.md) | Preventing brute-force, credential stuffing, and spam abuse. |
| [Security Testing](./08-security-testing.md) | SAST, dependency audits, secret scanning, and targeted DAST/manual checks. |
| [Supply Chain and SRI](./09-supply-chain-and-sri.md) | Lockfiles, trusted registries, and Subresource Integrity for external scripts. |
| [Privacy and DSAR](./10-privacy-and-dsar.md) | Supporting data export, correction, and deletion requests. |
| [Pre-Release Security Gate](./11-pre-release-security-gate.md) | Final security go/no-go verification before production launch. |
