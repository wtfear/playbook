---
title: "Mobile Criteria: Section 5 — Mobile Security (MOB-SEC)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../types/mobile.md"
  - "../../02-service-specialties/mobile-applications.md"
  - "../../04-engineering-standards/security-and-privacy-engineering.md"
  - "../../04-engineering-standards/environments-configuration-and-secrets.md"
  - "../../04-engineering-standards/dependencies-and-software-supply-chain.md"
---

# Mobile Criteria: Section 5 — Mobile Security (`MOB-SEC`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `MOB-SEC.01`–`MOB-SEC.17`. Not approved agency policy until marked `status: approved`.

---

### MOB-SEC.01 - No secrets, private keys, or privileged API keys embedded in the app
- **Tag:** M — Prevents attackers from extracting backend credentials by decompiling the app binary.
- **Why required:** Anyone can download an `.ipa` or `.apk`/`.aab` and extract strings, environment bundles, or JS code; embedded admin keys, signing secrets, or third-party secret keys give attackers direct access to backend systems and paid APIs.
- **Satisfied when:** Secret-scanning and binary string inspection on the release build confirm zero private keys, service-role tokens, or privileged API keys are bundled; any third-party calls requiring secret keys route through our backend.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **Reference values:** OWASP MASVS (`MASVS-STORAGE` / `MASVS-CRYPTO`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which public client identifiers (e.g., OAuth client ID, public analytics write key) are intentionally client-side and domain/bundle-restricted (Development).
- **N/A when:** Never N/A for mobile deliverables.
- **See also:** Overlaps/tightens web/core secret hygiene (`environments-configuration-and-secrets.md`, Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2, "Zero Secret Leaks"); `security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### MOB-SEC.02 - Tokens and credentials kept in the platform's secure storage, not plain files or preferences
- **Tag:** M — Protects session tokens and refresh credentials from extraction via backups or file inspection.
- **Why required:** Storing auth tokens in `UserDefaults`, `SharedPreferences`, `AsyncStorage`, or unencrypted SQLite leaves credentials readable in plain XML/plist files on backups or compromised devices.
- **Satisfied when:** Code inspection confirms all auth tokens, refresh tokens, and sensitive local secrets use iOS Keychain or Android Keystore-backed encrypted storage (e.g., EncryptedSharedPreferences / `expo-secure-store` — candidate examples, not a decision), with zero tokens written to plain preferences or localStorage.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** OWASP MASVS (`MASVS-STORAGE-1`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Specific secure-storage library wrapper per framework (Development).
- **N/A when:** Stateless apps with zero authentication tokens or local user credentials.
- **See also:** Extends `MOB-OFF.05` (local data encryption).
- **Basis:** `GAP: repo is silent` on mobile Keychain/Keystore APIs; verified at OWASP MASVS (`MASVS-STORAGE`). Confidence: `EXTERNAL`.

### MOB-SEC.03 - All security decisions enforced on the server; the app is never trusted to enforce permissions or prices
- **Tag:** M — Stops modified clients or intercepted API requests from bypassing authorization or tampering with prices.
- **Why required:** Attackers can hook client code at runtime or replay API calls directly from a proxy; hiding buttons in the UI or sending client-computed totals/roles allows privilege escalation and payment fraud.
- **Satisfied when:** Backend integration tests verify every protected endpoint derives user identity and role from the verified server session/token and computes prices, entitlements, and access rules server-side, rejecting tampered client payloads with `401`/`403`/`422`.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** OWASP MASVS (`MASVS-AUTH`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** none
- **N/A when:** Fully offline standalone apps with zero backend API or payment/entitlement checks.
- **See also:** Overlaps server-side authorization (`api-and-integration-engineering.md`, Sec 2; `validation-across-lifecycle.md`, Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/api-and-integration-engineering.md` (Sec 2); `security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### MOB-SEC.04 - All network traffic uses TLS, with no insecure exceptions left in production builds
- **Tag:** M — Prevents cleartext credential and payload interception on public Wi-Fi or cellular networks.
- **Why required:** Leaving `NSAllowsArbitraryLoads: true` (iOS ATS) or `usesCleartextTraffic="true"` (Android) in release builds lets attackers intercept or modify traffic via network proxies and rogue hotspots.
- **Satisfied when:** Release `Info.plist` and `AndroidManifest.xml` / `network_security_config.xml` contain zero cleartext or wildcard ATS exceptions for production builds, and proxy/network inspection confirms all API and asset requests use HTTPS/TLS.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** OWASP MASVS (`MASVS-NETWORK-1`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether local `localhost` cleartext is permitted strictly in debug build variants only (Development).
- **N/A when:** Apps that make zero network requests.
- **See also:** Tightens standard HTTPS requirement (`security-and-privacy-engineering.md`, Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "Cryptographic Baseline"). Confidence: `REPO`.

### MOB-SEC.05 - Logs, crash reports, and analytics contain no passwords, tokens, or personal data
- **Tag:** M — Prevents sensitive user data and session credentials from leaking to third-party crash/analytics vendors or device logs.
- **Why required:** Unfiltered HTTP interceptors, exception stack traces, and analytics payloads frequently capture `Authorization` headers, passwords, or PII and ship them to crash-reporting dashboards or system logs (`logcat` / Console).
- **Satisfied when:** Release builds disable verbose HTTP body/header logging, crash/analytics SDKs configure PII/token scrubbing (before-send hooks or field redaction), and a sample crash/log inspection in staging confirms zero tokens, passwords, or raw PII appear.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** OWASP MASVS (`MASVS-STORAGE-2`, `MASVS-PRIVACY`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Exact list of sensitive fields redacted in telemetry pipelines (Development with Legal).
- **N/A when:** Never N/A for apps with logging, crash reporting, or analytics.
- **See also:** Extends `observability-and-operational-readiness.md` (Sec 2, secret-free logs) and `MOB-PRV.08`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/observability-and-operational-readiness.md` (Sec 2); `security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### MOB-SEC.06 - Sensitive data excluded from device backups and screenshots of the app switcher where the data is sensitive
- **Tag:** M — Prevents sensitive screens and local files from leaking via cloud backups or background task-switcher thumbnails.
- **Why required:** By default, Android (`android:allowBackup="true"`) and iOS iCloud backups can copy app data off the device, and the OS saves an unblurred screenshot when backgrounding—exposing banking, health, or confidential records.
- **Satisfied when:** For apps handling sensitive data (per project risk classification), `allowBackup` is disabled or scoped (`fullBackupContent`/`dataExtractionRules`) and iOS backup-exclusion attributes are set on sensitive files, AND a privacy overlay (`FLAG_SECURE` on Android / blur view on iOS `willResignActive`) is verified by backgrounding sensitive screens.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** OWASP MASVS (`MASVS-STORAGE-2`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which screens and local files are classified as sensitive per project risk tier (`01-engineering-governance/project-risk-and-tailoring.md`, Development with client/Legal).
- **N/A when:** Public content/utility apps that store or display zero sensitive user or business data (note `N/A` reason).
- **See also:** Related to `MOB-OFF.05`.
- **Basis:** `GAP: repo is silent` on mobile backups and app-switcher masking; verified at OWASP MASVS (`MASVS-STORAGE`). Confidence: `EXTERNAL`.

### MOB-SEC.07 - Third-party libraries and SDKs reviewed for what data they collect and what permissions they add
- **Tag:** M — Stops hidden SDK trackers or manifest-merged permissions from violating privacy disclosures or store rules.
- **Why required:** Mobile SDKs (ads, analytics, crash tools) routinely merge extra Android permissions into the final manifest or collect device identifiers silently, causing store rejections and undisclosed data sharing.
- **Satisfied when:** A dependency/SDK inventory lists every third-party mobile SDK, its purpose, merged OS permissions (verified via merged `AndroidManifest.xml` / iOS `Info.plist`), and collected data types matching `MOB-PRV.04`, with unused SDKs removed.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** OWASP MASVS (`MASVS-CODE`, `MASVS-PRIVACY`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Acceptable SDK list per client privacy/licensing posture (Development with Legal).
- **N/A when:** Apps with zero third-party SDKs beyond the core platform SDK.
- **See also:** Tightens `dependencies-and-software-supply-chain.md` (Sec 2) and connects directly to `MOB-PRV.04`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `REPO`.

### MOB-SEC.08 - Debug features, test endpoints, and verbose logging removed from release builds
- **Tag:** M — Prevents development shortcuts, mock logins, or staging switches from shipping to end users.
- **Why required:** Developer menus, mock-auth bypasses, React Native/Flutter debug inspectors, or verbose console logs left in release builds allow trivial account takeover and expose internal endpoints.
- **Satisfied when:** Release build configuration (`Release` scheme / `minifyEnabled` / production flavor) strips dev menus, test endpoints, and debug flags via compile-time guards, verified by inspecting and smoke-testing the signed release binary (`MOB-TST.07`).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** OWASP MASVS (`MASVS-CODE-2`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** none
- **N/A when:** Never N/A for release builds.
- **See also:** Parallels web/backend debug removal (`security-and-privacy-engineering.md`, Sec 2) and `MOB-TST.07`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `environments-configuration-and-secrets.md` (Sec 2). Confidence: `REPO`.

### MOB-SEC.09 - Reviewed against the current OWASP mobile application security guidance, noting how each area is handled or why it does not apply
- **Tag:** M — Ensures mobile-specific attack surfaces (local storage, IPC, resilience) are systematically checked rather than relying on web-only checklists.
- **Why required:** Web Top 10 checks miss mobile-specific risks such as insecure Keychain usage, exported Android components, deep-link hijacking, and binary tampering.
- **Satisfied when:** A brief review note in the project PR or docs lists all 8 OWASP MASVS categories (`MASVS-STORAGE`, `CRYPTO`, `AUTH`, `NETWORK`, `PLATFORM`, `CODE`, `RESILIENCE`, `PRIVACY`) and records either the concrete control implemented or a one-line N/A reason.
- **Evidence:** Store console/CI build configuration and signed release artifact log.
- **Reference values:** OWASP MASVS (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Target MASVS resilience depth based on project risk tier (`01-engineering-governance/project-risk-and-tailoring.md`, Development).
- **N/A when:** Never N/A for mobile deliverables.
- **See also:** Mobile counterpart to OWASP Top 10 review (`security-and-privacy-engineering.md`, Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2, "OWASP Top 10 Defenses"); OWASP MASVS. Confidence: `EXTERNAL`.

### MOB-SEC.10 - Links and inter-app requests validated, so a crafted link cannot trigger actions or leak data
- **Tag:** C:DEEPLINKS — Blocks malicious apps or links from hijacking routes, injecting parameters, or triggering sensitive actions without confirmation.
- **Why required:** Unvalidated custom URL schemes (`myapp://`), Android exported activities/intents, or unverified universal links let attackers spoof screens, exfiltrate tokens via redirect parameters, or trigger state-changing actions.
- **Satisfied when:** Universal Links (`apple-app-site-association`) and Android App Links (`assetlinks.json`) are domain-verified, all incoming link routes/query parameters pass strict allow-list validation before navigation, and sensitive actions require authenticated in-app confirmation, verified by `MOB-TST.09`.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** OWASP MASVS (`MASVS-PLATFORM-1`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Supported deep-link domains and allow-listed route patterns (Development).
- **N/A when:** `DEEPLINKS` flag is off (app registers zero custom URL schemes, universal links, or exported deep-link intent filters).
- **See also:** Verified by `MOB-TST.09`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 3, "Deep Linking & Universal Links"). Confidence: `REPO`.

### MOB-SEC.11 - Embedded web content limited to trusted sources, with scripting bridges restricted to what is needed
- **Tag:** C:WEBVIEW — Prevents untrusted web pages inside a WebView from executing native device bridges or stealing session data.
- **Why required:** Enabling JavaScript bridges (`addJavascriptInterface` / `WKScriptMessageHandler`) or file-URL access on arbitrary URLs lets malicious web content invoke native app functions or read local files.
- **Satisfied when:** WebViews enforce an explicit HTTPS origin allow-list before loading, disable local file access (`allowFileAccess=false`) unless explicitly required, and expose JS-to-native bridges only to allow-listed first-party origins.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** OWASP MASVS (`MASVS-PLATFORM-2`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Allow-listed WebView domains and whether external links open in system browser / SFSafariViewController / Custom Tabs (Development).
- **N/A when:** `WEBVIEW` flag is off (app embeds zero WebViews).
- **See also:** none
- **Basis:** `GAP: repo is silent` on mobile WebView hardening; verified at OWASP MASVS (`MASVS-PLATFORM`). Confidence: `EXTERNAL`.

### MOB-SEC.12 - Sessions can be ended from the server, and lost or stolen devices can be signed out
- **Tag:** C:ACCOUNTS — Allows users or admins to revoke access immediately when a phone is lost, stolen, or compromised.
- **Why required:** Long-lived client refresh tokens or stateless JWTs without server-side revocation leave an attacker with persistent account access even after the user changes their password or reports a lost phone.
- **Satisfied when:** Refresh tokens/sessions are tracked server-side so revoking a session (user "sign out all devices", password reset, or admin disable) invalidates future token refreshes and API calls, verified by an integration test.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** OWASP MASVS (`MASVS-AUTH`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Session/refresh-token lifetime and whether per-device session management UI is exposed (Development with client).
- **N/A when:** `ACCOUNTS` flag is off (app has no user sign-in or server sessions).
- **See also:** Related to `MOB-OFF.06` (clearing local data on sign-out).
- **Basis:** `GAP: repo is silent` on mobile remote session revocation; verified at OWASP MASVS (`MASVS-AUTH`). Confidence: `EXTERNAL`.

### MOB-SEC.13 - Biometric unlock for sensitive actions
- **Tag:** O — Adds device-bound step-up verification for payments, credential viewing, or high-value actions.
- **Why worth doing:** Prevents someone holding an unlocked phone from immediately transferring funds or viewing sensitive records.
- **Do it when:** App handles financial transactions, health data, or high-sensitivity admin actions.
- **Satisfied when:** Biometric prompt uses platform cryptographic key binding (`LocalAuthentication` / `BiometricPrompt` CryptoObject) rather than a boolean UI check, with secure fallback to PIN/password.
- **Evidence:** Monitoring/alert configuration or staging telemetry/log screenshot.
- **See also:** `MOB-SEC.02` (Keychain/Keystore).
- **Basis:** `GAP: repo is silent` on biometric auth; verified at OWASP MASVS (`MASVS-AUTH`). Confidence: `EXTERNAL`.

### MOB-SEC.14 - Certificate pinning, with a rotation plan so a certificate change cannot lock every user out
- **Tag:** O — Blocks active TLS interception on compromised networks/devices when high-risk threat models require it.
- **Why worth doing:** Prevents MITM attacks even if a user installs a rogue root CA certificate on their device.
- **Do it when:** High-risk fintech, healthcare, or regulated apps where threat model justifies the operational risk of pin expiry.
- **Satisfied when:** Pinning targets the intermediate/backup public key (SPKI) with at least one backup pin configured, and a documented pin-rotation runbook is tested before launch.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **See also:** `MOB-SEC.04` (TLS baseline) and `MOB-API.02` (forced update fallback).
- **Basis:** `GAP: repo is silent` on certificate pinning; verified at OWASP MASVS (`MASVS-NETWORK`). Confidence: `EXTERNAL`.

### MOB-SEC.15 - Detection of rooted or jailbroken devices, for high-risk apps
- **Tag:** O — Surfaces or restricts execution on compromised OS environments where sandbox protections are disabled.
- **Why worth doing:** Rooted/jailbroken devices bypass OS app-sandbox isolation and make runtime hooking trivial.
- **Do it when:** High-risk financial, DRM, or regulated apps where client integrity checks are required.
- **Satisfied when:** Integrity check (e.g., Play Integrity API / App Attest — candidate examples, not a decision) runs at launch/sensitive actions and executes the agreed policy (warn, restrict, or block).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `MOB-SEC.09` (`MASVS-RESILIENCE`).
- **Basis:** `GAP: repo is silent` on root/jailbreak detection; verified at OWASP MASVS (`MASVS-RESILIENCE`). Confidence: `EXTERNAL`.

### MOB-SEC.16 - Code obfuscation, for apps with valuable client-side logic
- **Tag:** O — Raises the cost of reverse engineering proprietary algorithms or client code.
- **Why worth doing:** Unobfuscated Java/Kotlin/Dart/JS binaries expose class names, method symbols, and business logic cleanly in decompilers.
- **Do it when:** App contains proprietary client-side algorithms, licensing checks, or high-value IP.
- **Satisfied when:** Release build enables R8/ProGuard (Android) or symbol stripping/obfuscation (iOS/cross-platform) with symbol mapping files archived per release for crash de-obfuscation.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **See also:** `MOB-SEC.08` (release build hardening) and `MOB-REL.02`.
- **Basis:** `GAP: repo is silent` on code obfuscation; verified at OWASP MASVS (`MASVS-RESILIENCE`). Confidence: `EXTERNAL`.

### MOB-SEC.17 - Independent security test before launch for high-risk apps
- **Tag:** O — Provides third-party verification of mobile binary, API, and storage defenses before public exposure.
- **Why worth doing:** Internal developers rarely test mobile binaries with reverse-engineering and proxy-tampering toolkits.
- **Do it when:** App handles regulated data, payments, or enterprise contracts requiring third-party assurance.
- **Satisfied when:** An independent penetration test report covering the mobile binary and backend APIs is delivered and all Critical/High findings are fixed or formally waived.
- **Evidence:** Automated security/dependency scan report or dated audit summary in PR/CI.
- **See also:** Parallels high-risk penetration testing (`security-and-privacy-engineering.md`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `01-engineering-governance/project-risk-and-tailoring.md`. Confidence: `REPO`.
