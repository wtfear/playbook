---
title: "Criteria: Core Input Validation (CORE-VAL)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../core.md"
  - "../../04-engineering-standards/validation-across-lifecycle.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
---

# Criteria: Core Input Validation (`CORE-VAL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Objective 1-to-1 verification criteria for `CORE-VAL.01`–`CORE-VAL.12`. Not approved agency policy until marked `status: approved`.

---

### CORE-VAL.01 - Every input channel identified (forms, URL parameters, headers, cookies, uploads, API bodies, webhooks, imports)
- **Tag:** M — Prevents leaving secondary entry points (webhooks, CSV imports, query params) unvalidated while only validating UI forms.
- **Satisfied when:** Threat/validation review lists every active untrusted input channel in the project and confirms each routes through server-side validation.
- **Evidence:** Input-channel inventory note in PR/design doc.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.02 - Server-side validation on every input: type, length, format, allowed values, using allow-lists where possible
- **Tag:** M — Blocks malformed payloads, buffer/length abuse, and unexpected enum values at the server boundary.
- **Satisfied when:** Every server endpoint/action validates inputs against explicit schemas (type, min/max length, format, allow-listed enums) returning `400`/`422` on failure.
- **Evidence:** Server schema validators + negative validation unit/integration tests.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.03 - Client-side validation treated as a convenience only
- **Tag:** M — Prevents attackers from bypassing browser-only HTML/JS validation via `curl` or modified requests.
- **Satisfied when:** Automated tests send invalid payloads directly to server endpoints bypassing browser JS and confirm the server rejects them cleanly.
- **Evidence:** Direct-HTTP negative test log bypassing UI validation.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.04 - Validation failures return clear messages without exposing internals
- **Tag:** M — Helps legitimate users fix form errors while hiding stack traces, SQL errors, or internal schema details.
- **Satisfied when:** Invalid input responses return structured field-level error messages with HTTP `400`/`422` and zero stack traces or DB constraint strings.
- **Evidence:** Error response test output on invalid form/API inputs.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.05 - Spam and abuse controls on public forms (honeypot, rate limit, CAPTCHA, or similar)
- **Tag:** M — Stops automated bots from flooding lead forms, sign-ups, or email relays.
- **Satisfied when:** Every public unauthenticated form enforces rate limiting and/or bot-mitigation (honeypot, Turnstile/CAPTCHA, or provider check), verified in staging.
- **Evidence:** Rate-limit/bot-protection config + burst test log.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.06 - User values never concatenated into SQL, shell commands, file paths, or HTML
- **Tag:** M — Eliminates SQLi, command injection, path traversal, and XSS across all interpreters.
- **Satisfied when:** Code review and SAST confirm parameterized SQL, argument-array process invocation (no shell interpolation), safe path resolution, and escaped/encoded HTML.
- **Evidence:** SAST/lint scan pass + code review note.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.07 - User-supplied file names and paths cannot escape the intended folder (path traversal)
- **Tag:** M — Prevents `../` payloads from reading or overwriting arbitrary server files.
- **Satisfied when:** File operations either ignore user-supplied filenames (using generated UUIDs) or canonicalize paths and verify prefix containment inside the target directory, tested with `../` negative cases.
- **Evidence:** Path-handling code + `../` negative unit test pass.
- **Basis:** OWASP Path Traversal / Input Validation Cheat Sheet (`https://cheatsheetseries.owasp.org/`, OWASP, accessed 2026-11-28 — external reference, not policy). Confidence: `HIGH`.

### CORE-VAL.08 - Redirect targets taken from user input restricted to approved destinations (open redirect)
- **Tag:** M — Prevents attackers from abusing `next=` or `redirect=` parameters for phishing redirects.
- **Satisfied when:** Login/callback redirect parameters allow only relative paths (`/dashboard`) or hostnames on an explicit allow-list, rejecting external URLs in tests.
- **Evidence:** Redirect validator code + external-URL rejection test log.
- **Basis:** OWASP Unvalidated Redirects and Forwards Cheat Sheet (`https://cheatsheetseries.owasp.org/`, OWASP, accessed 2026-11-28 — external reference, not policy). Confidence: `HIGH`.

### CORE-VAL.09 - Inputs normalised (trimmed, Unicode handled, email and phone checks allow valid international formats)
- **Tag:** M — Prevents rejecting valid international names/emails/phones or creating duplicate accounts via whitespace differences.
- **Satisfied when:** String inputs trim surrounding whitespace and handle UTF-8 cleanly, and email/phone validators accept valid international formats (e.g., `+` country codes, long TLDs, Unicode names).
- **Evidence:** Normalization/validation unit tests with international fixtures.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 3). Confidence: `HIGH`.

### CORE-VAL.10 - Shared schema validation used on both front end and back end
- **Tag:** O — Keeps UI error feedback and server validation rules synchronized from a single source of truth.
- **Satisfied when:** Client forms and server endpoints import shared validation schemas (e.g., Zod/Valibot/JSON Schema — candidate examples).
- **Evidence:** Shared schema module path in repo.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/validation-across-lifecycle.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.11 - Rich text or Markdown handled with a vetted sanitiser
- **Tag:** O — Prevents stored XSS when users author formatted HTML or Markdown content.
- **Satisfied when:** Rich text/Markdown rendering passes through an allow-list HTML sanitizer (e.g., DOMPurify — candidate example) stripping `<script>`, event handlers, and `javascript:` URLs.
- **Evidence:** Sanitizer config + XSS payload unit test pass.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2). Confidence: `HIGH`.

### CORE-VAL.12 - Negative-case or fuzz tests for key forms
- **Tag:** O — Catches parser crashes and edge-case validation bugs before QA or users find them.
- **Satisfied when:** Automated test suite exercises empty, max-length, null-byte, special-character, and malformed-JSON inputs against critical forms/endpoints.
- **Evidence:** Negative/fuzz test suite output in CI.
- **Basis:** `categories/01-development-and-engineering/07-verification-checklists/testing/criteria/part-07-test-design-techniques.md` (`CORE-TDES.03`). Confidence: `HIGH`.
