---
title: "Mobile Criteria: Section 6 — Permissions, Privacy and Store Disclosures (MOB-PRV)"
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
---

# Mobile Criteria: Section 6 — Permissions, Privacy and Store Disclosures (`MOB-PRV`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `MOB-PRV.01`–`MOB-PRV.10`. Not approved agency policy until marked `status: approved`.

---

### MOB-PRV.01 - Only permissions the features need are requested, each with a clear reason string
- **Tag:** M — Prevents app store rejections and user distrust caused by unexplained or unused OS permissions.
- **Why required:** Both Apple and Google reject builds that declare unused permissions or display vague/blank iOS `Info.plist` usage descriptions (`NSCameraUsageDescription`, etc.).
- **Satisfied when:** Merged `AndroidManifest.xml` permissions and iOS `Info.plist` `NS*UsageDescription` keys match the feature-to-permission table (`MOB-PLT.06`) 1-to-1, with zero placeholder strings and zero unused permissions.
- **Evidence:** Backup configuration screenshot/file and dated restore-drill verification log.
- **Reference values:** Apple App Store Review Guidelines Sec 5.1.1 (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** User-facing reason copy for each OS permission prompt (Development with client/Marketing).
- **N/A when:** Apps requesting zero runtime or manifest permissions beyond standard internet access.
- **See also:** Verified alongside `MOB-PLT.06` and `MOB-UXA.07`.
- **Basis:** `GAP: repo is silent` on OS permission-string hygiene; verified at Apple App Store Review Guidelines. Confidence: `EXTERNAL`.

### MOB-PRV.02 - The app still works, with reduced features, when a permission is refused
- **Tag:** M — Prevents crashes, infinite permission loops, or dead-end screens when users deny OS permissions.
- **Why required:** Users frequently deny camera, location, or notification prompts; apps that crash, freeze, or block unrelated features when a permission is denied fail QA and store review.
- **Satisfied when:** Manual/automated tests on real devices (`MOB-TST.03`) confirm denying or revoking each optional/feature permission leaves the rest of the app usable and displays a non-blocking explanation with a deep link to OS Settings when the user retries that feature.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Apple App Store Review Guidelines Sec 5.1.1(iv) (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Exact degraded UX when a core hardware permission (e.g., QR scanner camera) is denied (Development).
- **N/A when:** Apps requesting zero runtime permissions.
- **See also:** Verified by `MOB-TST.03`.
- **Basis:** `GAP: repo is silent` on permission-refusal handling; verified at Apple Guidelines. Confidence: `EXTERNAL`.

### MOB-PRV.03 - Privacy policy link in the app and on each store listing, matching what the app actually collects
- **Tag:** M — Meets mandatory Apple App Store and Google Play listing rules and prevents legal/disclosure mismatches.
- **Why required:** Both stores require a working, publicly accessible privacy policy URL in the store metadata and inside the app (where accounts/data collection exist), and reject apps whose behavior contradicts their policy.
- **Satisfied when:** The client-approved privacy policy URL returns HTTP `200` publicly, is linked in App Store Connect / Google Play Console AND inside the app settings/onboarding screen, and Legal/client has confirmed it covers all collected data and third-party SDKs (`MOB-SEC.07`).
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Apple Guidelines Sec 5.1.1(i); Google Play User Data Policy (`https://support.google.com/googleplay/android-developer/`, Google, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Privacy policy content and legal wording (Legal and client).
- **N/A when:** Never N/A for public store releases (`PRIVATE-DIST` apps follow client internal legal policy).
- **See also:** Connected to `MOB-SEC.07` and `MOB-PRV.04`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 7, Legal handoff). Confidence: `REPO`.

### MOB-PRV.04 - Each store's privacy and data-collection disclosures filled in accurately, including data collected by third-party SDKs
- **Tag:** M — Prevents store rejection or removal due to inaccurate Privacy Nutrition Labels or Google Data Safety forms.
- **Why required:** Teams often declare only their own backend API fields and forget crash, analytics, or auth SDKs that collect IP addresses, device IDs, or diagnostics—triggering store policy violations.
- **Satisfied when:** App Store Privacy Nutrition Labels and Google Play Data Safety form entries are completed, cross-checked against the third-party SDK inventory (`MOB-SEC.07`) and backend data map, and approved by Legal/client before submission.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Apple App Privacy Details (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28); Google Play Data Safety (`https://support.google.com/googleplay/android-developer/`, Google, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Legal sign-off on data-linked vs. tracking classifications (Legal and client).
- **N/A when:** `PRIVATE-DIST` internal apps distributed outside Apple App Store and Google Play.
- **See also:** Depends on `MOB-SEC.07`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 2 & Sec 5, "Apple Privacy Nutrition Labels and Google Data Safety forms completed"). Confidence: `REPO`.

### MOB-PRV.05 - Tracking and analytics consent prompts shown where the platform or law requires them (Legal decides)
- **Tag:** M — Complies with Apple App Tracking Transparency (ATT) and regional privacy consent laws before firing tracking SDKs.
- **Why required:** Accessing IDFA or cross-app tracking without Apple's ATT prompt causes immediate App Store rejection, and firing non-essential analytics before consent violates regional laws where applicable.
- **Satisfied when:** Legal specifies whether ATT and/or regional analytics consent applies; where required, tracking/IDFA SDKs stay disabled until explicit user opt-in, verified in staging network logs.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Apple Guidelines Sec 5.1.2(i) App Tracking Transparency (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Whether ATT or GDPR/DPDP consent prompts are legally required for the app's SDKs and target regions (Legal).
- **N/A when:** App uses zero cross-app tracking / IDFA and Legal confirms no consent prompt is required.
- **See also:** Connects to `MOB-MNT.07` (analytics with consent).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 7); `security-and-privacy-engineering.md` (Sec 2). Confidence: `REPO`.

### MOB-PRV.06 - In-app account deletion provided where the stores require it for apps that create accounts (verify current store rules)
- **Tag:** C:ACCOUNTS — Prevents mandatory Apple and Google Play rejections for apps that support account creation.
- **Why required:** Both Apple (Guideline 5.1.1(v)) and Google Play User Data Policy reject apps that allow account creation without an easily discoverable in-app account deletion path (mere deactivation is rejected).
- **Satisfied when:** Authenticated users can initiate permanent account and personal-data deletion from inside the app settings/profile screen (with Sign in with Apple token revocation if used, plus a public web deletion URL configured in Google Play Console), verified end to end in staging.
- **Evidence:** Store console/CI build configuration and signed release artifact log.
- **Reference values:** Apple Guidelines Sec 5.1.1(v) (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28); Google Play User Data Policy account deletion (`https://support.google.com/googleplay/android-developer/`, Google, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Legal data-retention exceptions (e.g., tax/invoice records retained vs. user profile purged) disclosed during deletion (Legal and client).
- **N/A when:** `ACCOUNTS` flag is off (app does not create user accounts).
- **See also:** Connects to `MOB-OFF.06` (local data cleared on account removal).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 2 & Sec 4, "App Store Rejection Surprises"). Confidence: `REPO`.

### MOB-PRV.07 - Use of camera, microphone, location, contacts, photos, or health data justified, minimised, and explained to the user at use
- **Tag:** C:SENSITIVE-PERMS — Prevents over-broad background access, privacy violations, and Google/Apple sensitive-permission rejections.
- **Why required:** Requesting background location, full photo-library access, or contact lists when a foreground/one-time picker works triggers strict store review scrutiny and exposes excessive user data.
- **Satisfied when:** Each sensitive permission uses the narrowest OS scope available (e.g., OS photo picker vs. full library, foreground/approximate location vs. background/precise where the feature works without background/precise access), shows an in-app explanation before the OS prompt (`MOB-UXA.07`), and is justified in store declarations.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Apple Guidelines Sec 5.1.1; Google Play Permissions policy (`https://support.google.com/googleplay/android-developer/`, Google, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Whether background or precise access is genuinely required by a core feature (Development with Legal).
- **N/A when:** `SENSITIVE-PERMS` flag is off.
- **See also:** Connects to `MOB-PRV.01` and `MOB-UXA.07`.
- **Basis:** `GAP: repo is silent` on sensitive mobile permission scoping; verified at Apple/Google policies. Confidence: `EXTERNAL`.

### MOB-PRV.08 - Personal data stored and sent only as needed, with retention and deletion handled on the server (see web Section 7)
- **Tag:** C:PII — Minimizes breach exposure and ensures server-side retention/deletion matches Legal commitments.
- **Why required:** Collecting unneeded profile fields or keeping user records indefinitely after account deletion violates data-minimization principles and increases breach liability.
- **Satisfied when:** Collected personal fields are mapped to a specific product requirement, retention and deletion schedules are documented with Legal/client, and server deletion jobs/endpoints remove or anonymize expired records.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** OWASP MASVS (`MASVS-PRIVACY`) (`https://mas.owasp.org/MASVS/`, OWASP Foundation, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Exact retention windows and legal retention exceptions (Legal and client).
- **N/A when:** `PII` flag is off.
- **See also:** Overlaps `security-and-privacy-engineering.md` (Sec 2) and `data-databases-and-test-data.md` (Sec 2); connects to `MOB-SEC.05`.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/security-and-privacy-engineering.md` (Sec 2); `data-databases-and-test-data.md`. Confidence: `REPO`.

### MOB-PRV.09 - Rules for children's data and age settings identified with Legal before design is finalised
- **Tag:** C:MINORS — Prevents severe regulatory penalties (e.g., COPPA/GDPR-K) and Apple Kids / Google Play Families policy bans.
- **Why required:** Apps directed at or accessible to children face strict bans on behavioral ads, third-party analytics SDKs, and unverified data collection that require architectural changes if discovered late.
- **Satisfied when:** Legal documents applicable children's/age-gate rules and approved/prohibited SDKs before UI and data-model design freezes, and store age-rating / Families declarations match those rules.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Apple Guidelines Sec 1.3 Kids Category (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28 — reference, not policy; time-sensitive: verify before adoption).
- **Decide per project:** Target age group, parental-gate requirement, and prohibited SDKs (Legal and client).
- **N/A when:** `MINORS` flag is off (app is not directed at or intended for children).
- **See also:** none
- **Basis:** `GAP: repo is silent` on children's data / COPPA; verified at Apple Kids Category policy. Confidence: `EXTERNAL`.

### MOB-PRV.10 - Privacy settings screen where users can see and change what is shared
- **Tag:** O — Gives users transparent self-service control over optional analytics, marketing notifications, and profile visibility.
- **Why worth doing:** Reduces support requests and reinforces user trust around optional data sharing and consent withdrawal.
- **Do it when:** App offers optional telemetry, personalized recommendations, or social/profile sharing controls.
- **Satisfied when:** An in-app Privacy Settings screen displays active consent toggles and persists changes immediately to both local SDKs and server preferences.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **See also:** `MOB-PRV.05` (consent prompts) and `MOB-PSH.05` (notification preferences).
- **Basis:** `GAP: repo is silent` on in-app privacy settings UI; verified at OWASP MASVS (`MASVS-PRIVACY`). Confidence: `EXTERNAL`.
