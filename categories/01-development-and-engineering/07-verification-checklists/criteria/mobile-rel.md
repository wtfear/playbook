---
title: "Mobile Criteria: Section 11 — Build, Signing and Release (MOB-REL)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../types/mobile.md"
  - "../../02-service-specialties/mobile-applications.md"
  - "../../04-engineering-standards/ci-cd-and-release-engineering.md"
  - "../../04-engineering-standards/environments-configuration-and-secrets.md"
  - "../../03-delivery-lifecycle/09-release-readiness-and-deployment.md"
---

# Mobile Criteria: Section 11 — Build, Signing and Release (`MOB-REL`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Background criteria for `MOB-REL.01`–`MOB-REL.11`. Not approved agency policy until marked `status: approved`.

---

### MOB-REL.01 - Signing keys and certificates stored securely, backed up, and their owner and recovery route recorded
- **Tag:** M — Prevents permanent loss of the ability to ship app updates if a developer laptop fails or a contractor leaves.
- **Why required:** Losing an Android upload/signing keystore or Apple Distribution Certificate stranded on one machine can lock the client out of updating their existing app store listing.
- **Satisfied when:** Keystores (`.jks`), Apple certificates, provisioning profiles, and key passwords are stored in the client/agency encrypted vault and CI secret store (never in Git), backed up, and recorded in the credential inventory with owner and Google Play App Signing / Apple recovery route.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `02-service-specialties/mobile-applications.md` (Sec 2 & Sec 4, "Lost Keystores & Signing Keys").
- **Decide per project:** Client vs. agency custody during build vs. post-launch transfer (`MOB-HND.01`, Development with client).
- **N/A when:** Never N/A for signed mobile binaries.
- **See also:** Connects to `MOB-HND.01` and `environments-configuration-and-secrets.md` (Sec 2).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 2 & Sec 4); `environments-configuration-and-secrets.md` (Sec 2). Confidence: `REPO`.

### MOB-REL.02 - Release builds are reproducible from version control with documented steps
- **Tag:** M — Ensures any team engineer can rebuild an identical release artifact without relying on undocumented local machine state.
- **Why required:** "Works on one developer's Mac" release builds break when that engineer is unavailable during an urgent hotfix or OS update.
- **Satisfied when:** Following the documented build steps (or CI workflow) from a clean checkout on a second machine/runner produces a signed `.ipa` / `.aab` from committed lockfiles and pinned toolchain versions.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2, "Immutable Builds"); `04-engineering-standards/dependencies-and-software-supply-chain.md` (Sec 2, lockfiles).
- **Decide per project:** Toolchain pinning mechanism (e.g., `.tool-versions`, Xcode/Gradle versions in CI) (Development).
- **N/A when:** Never N/A for production mobile releases.
- **See also:** Connects to `MOB-HND.03` (verified by someone other than the author).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2); `dependencies-and-software-supply-chain.md` (Sec 2). Confidence: `REPO`.

### MOB-REL.03 - Separate development, staging, and production builds, each pointing at its own backend
- **Tag:** M — Prevents staging test builds from corrupting live production data or pointing production users at staging APIs.
- **Why required:** Shipping a build with a staging API URL or testing against production databases causes data corruption and broken user sessions.
- **Satisfied when:** Distinct build flavors/schemes (`dev`, `staging`, `prod` with distinct bundle IDs/applicationIds where agreed) load separate environment configs, and release CI blocks production builds from pointing at non-production API URLs or test payment keys.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2); `03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2).
- **Decide per project:** Whether `dev`/`staging` use distinct bundle IDs so they can be installed side-by-side with `prod` on test phones (Development).
- **N/A when:** Standalone offline apps with zero backend environments.
- **See also:** Parallels `environments-configuration-and-secrets.md` (Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/environments-configuration-and-secrets.md` (Sec 2); `03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `REPO`.

### MOB-REL.04 - Version and build numbers managed consistently
- **Tag:** M — Prevents store upload rejections caused by duplicate build numbers or mismatched crash-report versions.
- **Why required:** Both Apple App Store Connect and Google Play reject uploads with non-incrementing build/version codes (`versionCode` / `CFBundleVersion`), and inconsistent version strings make production crash triage impossible.
- **Satisfied when:** The project documents and enforces SemVer (`MAJOR.MINOR.PATCH`) for user-facing version names and strictly monotonic integer increments for store build numbers (`versionCode` / `CFBundleVersion`), tagged in Git on each release.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `04-engineering-standards/source-control-and-change-integration.md` (Sec 2, SemVer tags).
- **Decide per project:** Build-number automation source (CI run number vs. Git tag counter) (Development).
- **N/A when:** Never N/A for versioned mobile releases.
- **See also:** Connects to `source-control-and-change-integration.md` (Sec 2).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/source-control-and-change-integration.md` (Sec 2). Confidence: `REPO`.

### MOB-REL.05 - Release goes through the test channel (internal testing, beta) before the public store
- **Tag:** M — Catches release-build crashes, signing issues, and store metadata problems before real users install the update.
- **Why required:** Debug builds behave differently from release builds (code shrinking, ATS, entitlements); skipping TestFlight or Google Play Internal Testing exposes end users to startup crashes.
- **Satisfied when:** The exact signed release artifact is distributed via TestFlight and/or Google Play Internal/Closed Testing, smoke-tested on real devices (`MOB-TST.07`), and signed off by stakeholders before promoting to production review.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `02-service-specialties/mobile-applications.md` (Sec 3 & Sec 5, "TestFlight and Google Play Internal tracks verified by client stakeholders").
- **Decide per project:** Beta tester group and sign-off approver (Project Delivery with client).
- **N/A when:** Never N/A for public releases (`PRIVATE-DIST` still uses an internal pilot group before broad rollout).
- **See also:** Verified alongside `MOB-TST.07`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 3 & Sec 5). Confidence: `REPO`.

### MOB-REL.06 - Staged or phased rollout used for public releases, with a way to pause it
- **Tag:** M — Limits blast radius if a production bug or crash spike appears after store approval, since mobile releases cannot be rolled back.
- **Why required:** Unlike web servers, once users download a broken mobile binary it cannot be forced off their phones; phased rollouts let the team halt distribution before 100% of users update.
- **Satisfied when:** App Store Phased Release (7-day rollout) and Google Play Staged Rollout (starting at an agreed percentage < 100%) are enabled for public releases, and the release runbook documents who monitors crash rates (`MOB-MNT.01`) and how to pause the rollout.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** `04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2, rollback/containment); `03-delivery-lifecycle/09-release-readiness-and-deployment.md`.
- **Decide per project:** Initial staged-rollout percentage and pause/halt crash threshold (Development with Project Delivery).
- **N/A when:** `PRIVATE-DIST` apps or initial v1.0 launch with zero existing user base (note `N/A` reason).
- **See also:** Connects to `MOB-MNT.01` and `MOB-API.02`–`03` (minimum version / kill switch).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/ci-cd-and-release-engineering.md` (Sec 2); `03-delivery-lifecycle/09-release-readiness-and-deployment.md`. Confidence: `REPO`.

### MOB-REL.07 - A hotfix path exists, including how to request an expedited store review
- **Tag:** M — Ensures critical production crashes or security fixes can be built, tested, and submitted rapidly without ad-hoc chaos.
- **Why required:** Store review delays can leave users stranded on a broken build if nobody knows the hotfix branching path or Apple/Google expedited-review request process.
- **Satisfied when:** The release runbook (`MOB-HND.04`) documents the hotfix branch workflow (dual-merge back to main), fast-track CI build steps, and direct URLs/criteria for Apple Expedited App Review and Google Play urgent updates.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** `05-engagement-patterns/emergency-fixes.md` (Sec 2, minimal diff & dual-merge back).
- **Decide per project:** Who is authorized to trigger an expedited hotfix release (Project Delivery with Development).
- **N/A when:** Never N/A for live mobile apps.
- **See also:** Connects to `MOB-HND.04` and `05-engagement-patterns/emergency-fixes.md`.
- **Basis:** `categories/01-development-and-engineering/05-engagement-patterns/emergency-fixes.md` (Sec 2); `ci-cd-and-release-engineering.md`. Confidence: `REPO`.

### MOB-REL.08 - Release notes written for users and for the team
- **Tag:** M — Keeps store "What's New" accurate for users and gives engineering/support an audit trail of shipped changes.
- **Why required:** Generic "Bug fixes and improvements" notes fail user transparency expectations, while missing internal release notes leave support unable to correlate user issues with app versions.
- **Satisfied when:** Each release has user-facing store release notes approved for publishing AND internal release notes (linked Git tag, PRs/tickets, migration/backend dependencies) stored in the repository or tracker.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** `03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2, release notes).
- **Decide per project:** User-facing release note tone/approval owner (Marketing/Project Delivery with client).
- **N/A when:** Never N/A for production releases.
- **See also:** Connects to `MOB-REL.04` (Git tags).
- **Basis:** `categories/01-development-and-engineering/03-delivery-lifecycle/09-release-readiness-and-deployment.md` (Sec 2). Confidence: `REPO`.

### MOB-REL.09 - Expiry dates of certificates, provisioning profiles, and keys tracked with reminders
- **Tag:** M — Prevents silent build failures, broken push notifications, or expired enterprise distributions caused by lapsed certificates.
- **Why required:** Expired Apple Distribution Certificates, provisioning profiles, or APNs certificates break CI pipelines and push delivery abruptly if no renewal reminder exists.
- **Satisfied when:** Every signing certificate, provisioning profile, and push key/token has its expiry date recorded in the project/agency renewal tracker with automated calendar/task reminders set ahead of expiration.
- **Evidence:** Store console/CI build configuration and signed release artifact log.
- **Reference values:** `02-service-specialties/mobile-applications.md` (Sec 2); `03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md` (Sec 2).
- **Decide per project:** Lead time for renewal reminders and responsible owner (Development with Project Delivery).
- **N/A when:** Never N/A for signed mobile apps.
- **See also:** Connects to `MOB-MNT.05` and `MOB-PSH.01`.
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 2); `03-delivery-lifecycle/11-operation-maintenance-and-technical-closure.md`. Confidence: `REPO`.

### MOB-REL.10 - Automated build and release pipeline
- **Tag:** O — Eliminates manual signing/upload errors and speeds up beta and production releases.
- **Why worth doing:** Manual Xcode/Android Studio archive-and-upload steps are slow and error-prone across a 20-member team.
- **Do it when:** App ships recurring releases beyond a one-off prototype.
- **Satisfied when:** A CI workflow (e.g., Fastlane, EAS Build, or GitHub Actions — candidate examples, not a decision) builds, signs, and uploads `.ipa`/`.aab` artifacts to TestFlight and Google Play Internal Testing automatically from tagged commits or release branches.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **See also:** `MOB-REL.02` and `02-service-specialties/mobile-applications.md` (Sec 3).
- **Basis:** `categories/01-development-and-engineering/02-service-specialties/mobile-applications.md` (Sec 3 & Sec 5); `ci-cd-and-release-engineering.md`. Confidence: `REPO`.

### MOB-REL.11 - Over-the-air updates for the non-native parts, within each store's rules
- **Tag:** O — Enables fast JS/asset bug fixes between full store binary submissions for cross-platform frameworks.
- **Why worth doing:** Reduces hotfix turnaround time for minor UI/logic fixes without waiting days for full store review.
- **Do it when:** App uses a supported cross-platform OTA runtime (e.g., Expo Updates / EAS Update — candidate example, not a decision) and stays strictly within Apple/Google rules (no changing primary app purpose or bypassing store review for major features).
- **Satisfied when:** OTA update channel is pinned to native binary runtime/SDK compatibility versions, signed, and restricted to non-native JS/asset patches with rollback enabled.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **See also:** `MOB-PLT.09` (`CROSSPLATFORM`) and `MOB-REL.07`.
- **Basis:** `GAP: repo is silent` on OTA update guardrails; Apple Guidelines Sec 3.3.2 / Store rules (`https://developer.apple.com/app-store/review/guidelines/`, Apple, accessed 2026-11-28 — time-sensitive: verify before adoption). Confidence: `EXTERNAL`.
