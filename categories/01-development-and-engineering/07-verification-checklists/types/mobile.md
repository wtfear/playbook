---
title: "Mobile App Development Checklist"
document_type: checklist
category: 01-development-and-engineering
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "../README.md"
  - "../core.md"
  - "./saas.md"
  - "./ai-applications-and-agents.md"
  - "../modules/backend-and-apis.md"
  - "../modules/authentication-and-authorization.md"
  - "../modules/payments-and-ecommerce.md"
  - "../modules/email-sms-and-messaging.md"
  - "../../open-questions.md"
---

# Mobile App Development Checklist

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** The tags and items below are proposals for the founders to review. Nothing here is approved company policy until it is marked `status: approved`.

> [!IMPORTANT]
> **The playbook owns the rule; this checklist only verifies it. If they disagree, fix the checklist.**

**Purpose.** Verify that a mobile app (iOS, Android, or cross-platform) has covered what is specific to apps: many devices and OS versions, unreliable networks, code that users hold and can inspect, app-store rules, and releases that cannot be recalled. Generic work (requirements, backend, database, testing, handover) is not repeated here.

**Use together with the layered checklist system.** A mobile app almost always has a backend. Assemble this file alongside [`../core.md`](../core.md) and the applicable [`../modules/`](../README.md#4-flag-registry-global-non-colliding) and [`./`](../README.md#types-types) checklists:

| Mobile Project Area | Also Complete in Layered System |
| :--- | :--- |
| Requirements, estimation, architecture, QA, release, handover | [`../core.md`](../core.md) (`CORE-REQ`, `CORE-EST`, `CORE-ARC`, `CORE-SEC`, `CORE-VAL`, `CORE-REL`, `CORE-HST`, `CORE-ENV`, `CORE-TST`, `CORE-UAT`, `CORE-RLS`, `CORE-OPS`, `CORE-DOC`, `CORE-MNT`, `CORE-AID`) |
| Backend, database, authentication, integrations, messaging, uploads, localization | [`../modules/backend-and-apis.md`](../modules/backend-and-apis.md) (`MOD-API`), [`../modules/database-and-data.md`](../modules/database-and-data.md) (`MOD-DB`), [`../modules/authentication-and-authorization.md`](../modules/authentication-and-authorization.md) (`MOD-AUTH`), [`../modules/third-party-integrations.md`](../modules/third-party-integrations.md) (`MOD-INT`), [`../modules/email-sms-and-messaging.md`](../modules/email-sms-and-messaging.md) (`MOD-MSG`), [`../modules/file-uploads.md`](../modules/file-uploads.md) (`MOD-UPL`), [`../modules/languages-and-regions.md`](../modules/languages-and-regions.md) (`MOD-I18N`) |
| External payments / physical goods (`EXTPAY`) | [`../modules/payments-and-ecommerce.md`](../modules/payments-and-ecommerce.md) (`MOD-PAY`) |
| Subscription product with customers or tenants | [`./saas.md`](./saas.md) (`SAAS-*`) and [`../modules/multi-tenancy.md`](../modules/multi-tenancy.md) (`MOD-MTN`) |
| AI features or standalone AI/agent app | [`../modules/ai-features.md`](../modules/ai-features.md) (`MOD-AI`), and [`./ai-applications-and-agents.md`](./ai-applications-and-agents.md) (`AIA-*`) if AI-native/agentic |

Skip web-only sections (`WEB-SEO`, `WEB-CMS`, browser-only `WEB-FE`). Where two assembled files cover the same topic, the stricter requirement wins.

---

## 0. How to use this checklist

1. Copy this file into the project. Do not tick the master copy.
2. Select the **platform choices** and tick the **`C:FLAG` triggers** that apply.
3. Work through the sections. Tick an item only when you can point to evidence (a link, test result, screenshot, or document).
4. If an item does not apply, write `N/A` and a one-line reason. Never delete an item.
5. If you change an item's tag for this project, write why.
6. Add project-specific items at the end of a section with the prefix `X-` (for example `X-SEC.01`).
7. Fill in the completion summary at the end.

| Tag | Meaning |
|---|---|
| **M** | Mandatory. Must be Done, or N/A with a reason. |
| **C:FLAG** | Mandatory when that flag is ticked for this project; otherwise skip. |
| **O** | Optional or recommended. Skipping needs no justification. |

Where another part of the agency decides a rule (Legal, Finance, Sales, Project Delivery, People), the item says so. Development ticks the technical side only.

**Platform Choices (tick one or both; informs `MOB-PLT`, `MOB-REL`, and `MOB-STO` platform scope)**

- [ ] **IOS** - ships on iOS
- [ ] **ANDROID** - ships on Android

**`C:FLAG` Triggers (tick every one that applies; aligned with the global [Flag Registry](../README.md#4-flag-registry-global-non-colliding))**

- [ ] **CROSSPLATFORM** - one shared codebase for both platforms (`MOB-PLT.09`)
- [ ] **ACCOUNTS** - users create accounts or sign in (`MOB-SEC.12`, `MOB-PRV.06`, plus `MOD-AUTH`)
- [ ] **OFFLINE** - must work, or partly work, without a network (`MOB-OFF.01`–`04`)
- [ ] **PUSH** - sends push notifications (`MOB-PSH.01`–`07`, `MOB-TST.08`)
- [ ] **IAP** - sells digital goods or subscriptions inside the app (`MOB-IAP.01`–`06`)
- [ ] **EXTPAY** - takes payments for physical goods or services through an outside payment provider (`MOB-IAP.07`, plus `MOD-PAY`)
- [ ] **SENSITIVE-PERMS** - uses camera, microphone, location, contacts, photos, or health data (`MOB-PRV.07`)
- [ ] **PII** - collects or stores personal data (`MOB-PRV.08`, plus `MOD-DB`)
- [ ] **PRIVATE-DIST** - distributed privately (internal, enterprise, or invite-only) instead of the public stores (allows `N/A (private distribution)` on `MOB-STO.01`–`07`)
- [ ] **WEBVIEW** - shows web content inside the app (`MOB-SEC.11`)
- [ ] **DEEPLINKS** - opens from links or other apps (`MOB-SEC.10`, `MOB-TST.09`)
- [ ] **MINORS** - may be used by children (Legal decides the rules; `MOB-PRV.09`)
- [ ] **AI** - has AI features (activates [`../modules/ai-features.md`](../modules/ai-features.md))

---

## 1. Platform and product decisions

*What this verifies: that the big choices (which platforms, how it is built, who owns the accounts) are made deliberately and written down, since they are expensive to change later.*

- [ ] **M** `MOB-PLT.01` Target platforms chosen with the reason (iOS, Android, or both)
- [ ] **M** `MOB-PLT.02` Build approach chosen and recorded with the reason (native, cross-platform, web-based wrapper, or installable web app), including its limits for this project's features
- [ ] **M** `MOB-PLT.03` Minimum supported OS versions and the device support list agreed
- [ ] **M** `MOB-PLT.04` Developer accounts for each store registered under the right owner (client or agency), with the owner recorded
- [ ] **M** `MOB-PLT.05` Distribution method chosen (public store, beta channel, or private distribution)
- [ ] **M** `MOB-PLT.06` Every device permission the app needs listed with the feature that needs it
- [ ] **M** `MOB-PLT.07` Which features need the network and which must work offline decided
- [ ] **M** `MOB-PLT.08` Store rules checked against the planned features before building (for example payments, account creation, content, permissions)
- [ ] **C:CROSSPLATFORM** `MOB-PLT.09` Framework's support status and update path checked, and native-code needs identified
- [ ] **O** `MOB-PLT.10` Tablet, foldable, or watch support decided explicitly

## 2. Mobile UX and accessibility

*What this verifies: that the app behaves the way phone users expect and works for people using assistive technology.*

- [ ] **M** `MOB-UXA.01` Platform design conventions followed (navigation, back behaviour, gestures)
- [ ] **M** `MOB-UXA.02` Layouts work across the supported screen sizes and orientations, including notches and system bars
- [ ] **M** `MOB-UXA.03` Touch targets large enough and spaced to tap reliably
- [ ] **M** `MOB-UXA.04` Loading, empty, error, and offline states designed for every main screen
- [ ] **M** `MOB-UXA.05` Works with the platform screen reader (VoiceOver on iOS, TalkBack on Android) for the main flows
- [ ] **M** `MOB-UXA.06` Respects system text-size, contrast, and reduced-motion settings
- [ ] **M** `MOB-UXA.07` Permission requests appear at the moment they are needed, with a clear reason shown first
- [ ] **M** `MOB-UXA.08` Keyboard, text input, and form behaviour tested (correct keyboard types, autofill, no hidden fields)
- [ ] **O** `MOB-UXA.09` Dark mode
- [ ] **O** `MOB-UXA.10` Haptics, widgets, or shortcuts where they add real value
- [ ] **O** `MOB-UXA.11` Usability test on real devices with real users

## 3. Device, OS and network compatibility

*What this verifies: that the app works on the phones people actually use, not only the developer's phone.*

- [ ] **M** `MOB-CMP.01` Device test list built from the supported OS versions, screen sizes, and at least one low-end device
- [ ] **M** `MOB-CMP.02` Tested on real devices, not only emulators
- [ ] **M** `MOB-CMP.03` Interruptions handled: incoming call, switching apps, low battery, locked screen, system permission changes
- [ ] **M** `MOB-CMP.04` Behaviour on slow, unstable, and lost networks tested, including switching between Wi-Fi and mobile data
- [ ] **M** `MOB-CMP.05` App recovers correctly after being killed by the system and restarted
- [ ] **M** `MOB-CMP.06` Time zone, language, region, and date and number formats tested
- [ ] **O** `MOB-CMP.07` Testing against upcoming OS beta versions
- [ ] **O** `MOB-CMP.08` Tablet and foldable layouts tested

## 4. Offline, local data and sync

*What this verifies: that data the user creates is never silently lost, and that data kept on the phone is handled safely.*

- [ ] **C:OFFLINE** `MOB-OFF.01` Offline behaviour defined per feature (read-only, queued actions, or blocked) and shown clearly to the user
- [ ] **C:OFFLINE** `MOB-OFF.02` Changes made offline are saved locally and sent later with retries
- [ ] **C:OFFLINE** `MOB-OFF.03` Conflict handling decided for when the same data was changed in two places
- [ ] **C:OFFLINE** `MOB-OFF.04` Sync is safe to repeat, with no duplicates created by retries
- [ ] **M** `MOB-OFF.05` Data kept on the device limited to what is needed; sensitive data stored encrypted or in the platform's secure storage
- [ ] **M** `MOB-OFF.06` Local data cleared on sign-out and on account removal
- [ ] **M** `MOB-OFF.07` Local database changes between app versions handled, so updating never loses or corrupts user data
- [ ] **O** `MOB-OFF.08` Background sync tuned to save battery and data

## 5. Mobile security

*What this verifies: that the app is safe even though anyone can download it, inspect it, and run it on a device they control. Treat everything inside the app package as discoverable.*

- [ ] **M** `MOB-SEC.01` No secrets, private keys, or privileged API keys embedded in the app `(extends CORE-SEC.07)`
- [ ] **M** `MOB-SEC.02` Tokens and credentials kept in the platform's secure storage, not plain files or preferences
- [ ] **M** `MOB-SEC.03` All security decisions enforced on the server; the app is never trusted to enforce permissions or prices `(extends MOD-API.01)`
- [ ] **M** `MOB-SEC.04` All network traffic uses TLS, with no insecure exceptions left in production builds `(extends CORE-SEC.01)`
- [ ] **M** `MOB-SEC.05` Logs, crash reports, and analytics contain no passwords, tokens, or personal data `(extends CORE-OPS.08, MOD-API.09)`
- [ ] **M** `MOB-SEC.06` Sensitive data excluded from device backups and screenshots of the app switcher where the data is sensitive
- [ ] **M** `MOB-SEC.07` Third-party libraries and SDKs reviewed for what data they collect and what permissions they add
- [ ] **M** `MOB-SEC.08` Debug features, test endpoints, and verbose logging removed from release builds `(extends CORE-SEC.10)`
- [ ] **M** `MOB-SEC.09` Reviewed against the current OWASP mobile application security guidance, noting how each area is handled or why it does not apply `(extends CORE-SEC.02)`
- [ ] **C:DEEPLINKS** `MOB-SEC.10` Links and inter-app requests validated, so a crafted link cannot trigger actions or leak data
- [ ] **C:WEBVIEW** `MOB-SEC.11` Embedded web content limited to trusted sources, with scripting bridges restricted to what is needed
- [ ] **C:ACCOUNTS** `MOB-SEC.12` Sessions can be ended from the server, and lost or stolen devices can be signed out `(extends MOD-AUTH)`
- [ ] **O** `MOB-SEC.13` Biometric unlock for sensitive actions
- [ ] **O** `MOB-SEC.14` Certificate pinning, with a rotation plan so a certificate change cannot lock every user out
- [ ] **O** `MOB-SEC.15` Detection of rooted or jailbroken devices, for high-risk apps
- [ ] **O** `MOB-SEC.16` Code obfuscation, for apps with valuable client-side logic
- [ ] **O** `MOB-SEC.17` Independent security test before launch for high-risk apps `(extends CORE-SEC.20)`

## 6. Permissions, privacy and store disclosures

*What this verifies: that the app asks for the minimum, tells users and the stores the truth, and does what it says. Legal decides the rules; Development makes the app match them.*

- [ ] **M** `MOB-PRV.01` Only permissions the features need are requested, each with a clear reason string
- [ ] **M** `MOB-PRV.02` The app still works, with reduced features, when a permission is refused
- [ ] **M** `MOB-PRV.03` Privacy policy link in the app and on each store listing, matching what the app actually collects
- [ ] **M** `MOB-PRV.04` Each store's privacy and data-collection disclosures filled in accurately, including data collected by third-party SDKs
- [ ] **M** `MOB-PRV.05` Tracking and analytics consent prompts shown where the platform or law requires them (Legal decides)
- [ ] **C:ACCOUNTS** `MOB-PRV.06` In-app account deletion provided where the stores require it for apps that create accounts (verify current store rules)
- [ ] **C:SENSITIVE-PERMS** `MOB-PRV.07` Use of camera, microphone, location, contacts, photos, or health data justified, minimised, and explained to the user at use
- [ ] **C:PII** `MOB-PRV.08` Personal data stored and sent only as needed, with retention and deletion handled on the server (see [`../modules/database-and-data.md`](../modules/database-and-data.md) `MOD-DB.15`–`16`)
- [ ] **C:MINORS** `MOB-PRV.09` Rules for children's data and age settings identified with Legal before design is finalised
- [ ] **O** `MOB-PRV.10` Privacy settings screen where users can see and change what is shared

## 7. Push notifications and background work

*What this verifies: that notifications reach the right people, respect their choices, and do not leak private information.*

- [ ] **C:PUSH** `MOB-PSH.01` Push provider set up for each platform, with its keys and certificates stored securely and their expiry dates tracked
- [ ] **C:PUSH** `MOB-PSH.02` Permission asked at a sensible moment, and the app works when it is refused
- [ ] **C:PUSH** `MOB-PSH.03` Notification content avoids sensitive data on the lock screen
- [ ] **C:PUSH** `MOB-PSH.04` Device tokens stored per user and device, refreshed, and removed when invalid or on sign-out
- [ ] **C:PUSH** `MOB-PSH.05` Notification types and user-controlled settings defined; users can switch types off
- [ ] **C:PUSH** `MOB-PSH.06` Tapping a notification opens the right screen, including when the app was closed
- [ ] **C:PUSH** `MOB-PSH.07` The app does not depend on a notification arriving (delivery is not guaranteed)
- [ ] **O** `MOB-PSH.08` Scheduled and quiet-hours handling
- [ ] **O** `MOB-PSH.09` Notification delivery and open rates measured

## 8. App and backend contract, and old versions in the wild

*What this verifies: that the backend keeps serving older app versions, and that a broken or unsafe version can be shut off. Once released, an app version stays on users' phones.*

- [ ] **M** `MOB-API.01` API versioned, and the backend keeps working for the older app versions still in use `(extends MOD-API.14)`
- [ ] **M** `MOB-API.02` A minimum supported app version can be enforced from the server, with a clear "please update" screen
- [ ] **M** `MOB-API.03` Remote switch (kill switch or feature flag) can disable a faulty or risky feature without a new release
- [ ] **M** `MOB-API.04` Timeouts, retries with backoff, and safe repeat of requests for unreliable networks `(extends MOD-API.05)`
- [ ] **M** `MOB-API.05` Payload sizes, pagination, and image sizes suit mobile data connections `(extends MOD-API.04)`
- [ ] **M** `MOB-API.06` Backend rate limits protect against abuse from modified or scripted clients `(extends MOD-API.10)`
- [ ] **M** `MOB-API.07` Backend tested against the oldest supported app version before every backend release
- [ ] **O** `MOB-API.08` Remotely adjustable settings for non-critical behaviour
- [ ] **O** `MOB-API.09` Gradual rollout of backend changes aligned with app versions

## 9. In-app purchases and payments

*What this verifies: that money flows follow each store's rules and that entitlements always match what was paid. Store rules and fees change; verify before relying on any assumption.*

- [ ] **C:IAP** `MOB-IAP.01` Store rules for digital goods and subscriptions checked for each platform, and the payment route chosen accordingly (Finance and Legal decide fees and terms)
- [ ] **C:IAP** `MOB-IAP.02` Purchases validated on the server, never only on the device
- [ ] **C:IAP** `MOB-IAP.03` Subscription state kept in step with the stores' notifications, including renewals, expiry, refunds, and failed renewals
- [ ] **C:IAP** `MOB-IAP.04` Restoring earlier purchases works
- [ ] **C:IAP** `MOB-IAP.05` Every purchase scenario tested in each store's test environment before release
- [ ] **C:IAP** `MOB-IAP.06` Access granted and removed correctly when a purchase is refunded or cancelled
- [ ] **C:EXTPAY** `MOB-IAP.07` Use of an outside payment provider confirmed as allowed for this kind of goods, with hosted checkout so card details never reach our servers (see [`../modules/payments-and-ecommerce.md`](../modules/payments-and-ecommerce.md) `MOD-PAY.01`–`10`) `(extends MOD-PAY.01)`
- [ ] **O** `MOB-IAP.08` Introductory offers, promo codes, and family sharing handled

## 10. Performance, battery and size

*What this verifies: that the app feels fast on ordinary phones and does not drain the battery or the data plan.*

- [ ] **M** `MOB-PRF.01` Start-up time, screen transitions, and scrolling checked on the low-end test device
- [ ] **M** `MOB-PRF.02` Memory use checked, with no growth when screens are opened and closed repeatedly
- [ ] **M** `MOB-PRF.03` Battery and data use checked for background activity, location, and polling
- [ ] **M** `MOB-PRF.04` Images and media sized and cached for mobile
- [ ] **M** `MOB-PRF.05` App download size reviewed and unused code and assets removed
- [ ] **M** `MOB-PRF.06` Crash and slow-start targets for this project agreed with the client
- [ ] **O** `MOB-PRF.07` Performance profiling on each release
- [ ] **O** `MOB-PRF.08` Real-user performance monitoring

## 11. Build, signing and release

*What this verifies: that you can always build and ship a fix, and that no one can publish as you. Losing a signing key can mean losing the ability to update the app.*

- [ ] **M** `MOB-REL.01` Signing keys and certificates stored securely, backed up, and their owner and recovery route recorded
- [ ] **M** `MOB-REL.02` Release builds are reproducible from version control with documented steps
- [ ] **M** `MOB-REL.03` Separate development, staging, and production builds, each pointing at its own backend
- [ ] **M** `MOB-REL.04` Version and build numbers managed consistently
- [ ] **M** `MOB-REL.05` Release goes through the test channel (internal testing, beta) before the public store
- [ ] **M** `MOB-REL.06` Staged or phased rollout used for public releases, with a way to pause it
- [ ] **M** `MOB-REL.07` A hotfix path exists, including how to request an expedited store review
- [ ] **M** `MOB-REL.08` Release notes written for users and for the team
- [ ] **M** `MOB-REL.09` Expiry dates of certificates, provisioning profiles, and keys tracked with reminders
- [ ] **O** `MOB-REL.10` Automated build and release pipeline
- [ ] **O** `MOB-REL.11` Over-the-air updates for the non-native parts, within each store's rules

## 12. Store listing and review

*What this verifies: that the app will pass store review and be found by users. A rejected release delays everything, and reviewers apply rules strictly. When `PRIVATE-DIST` is ticked, public-store listing items (`MOB-STO.01`–`07`) may be marked `N/A (private distribution)`, and private-distribution signing and access controls apply instead.*

- [ ] **M** `MOB-STO.01` Store listing complete: name, description, screenshots, icon, category, age rating, support contact
- [ ] **M** `MOB-STO.02` Review notes written, including a working demo account and steps to reach every feature that needs a login or special setup
- [ ] **M** `MOB-STO.03` App checked against each store's current review guidelines before submission
- [ ] **M** `MOB-STO.04` Content, images, fonts, and music in the app and listing are licensed for use, with required third-party attributions included (Legal decides licensing)
- [ ] **M** `MOB-STO.05` Export-compliance and similar declarations that the stores ask for answered accurately (Legal decides)
- [ ] **M** `MOB-STO.06` Regions of availability chosen deliberately
- [ ] **M** `MOB-STO.07` Rejection plan: who responds, how fast, and what changes are ready
- [ ] **O** `MOB-STO.08` Store listing text and screenshots tested in more than one language or variant
- [ ] **O** `MOB-STO.09` Search keywords and listing optimisation (coordinated with Marketing)

## 13. Mobile testing

*What this verifies: the mobile-specific cases that general testing misses. Core testing is in [`../core.md`](../core.md) (`CORE-TST`).*

- [ ] **M** `MOB-TST.01` Tests run on the real-device list from Section 3 `(extends CORE-TST)`
- [ ] **M** `MOB-TST.02` Install, update from the previous version, uninstall, and reinstall tested, with data preserved or removed as designed
- [ ] **M** `MOB-TST.03` Permission denial, revoked permissions, and "ask next time" cases tested
- [ ] **M** `MOB-TST.04` Offline, flight mode, and poor-network behaviour tested end to end
- [ ] **M** `MOB-TST.05` Screen reader walkthrough of the main flows on both platforms where relevant
- [ ] **M** `MOB-TST.06` Crash and error reporting confirmed working in a release build
- [ ] **M** `MOB-TST.07` Release build tested, not only the debug build
- [ ] **C:PUSH** `MOB-TST.08` Notifications tested with the app open, in the background, and closed
- [ ] **C:DEEPLINKS** `MOB-TST.09` Links tested from several sources (browser, message, email) with the app installed and not installed
- [ ] **O** `MOB-TST.10` Automated interface tests for the core journeys
- [ ] **O** `MOB-TST.11` Beta testers on varied real devices
- [ ] **O** `MOB-TST.12` Device-farm testing across many models

## 14. Monitoring and platform upkeep

*What this verifies: that after launch you notice problems early and keep up with yearly OS and store changes, which can break an app that nobody touched.*

- [ ] **M** `MOB-MNT.01` Crash reporting and release health monitored, with alerts that reach a real person `(extends CORE-OPS.01, CORE-OPS.02)`
- [ ] **M** `MOB-MNT.02` Store reviews and ratings monitored, with a route for responding
- [ ] **M** `MOB-MNT.03` Calendar of store and platform requirements kept (minimum SDK or API targets, new OS releases, policy changes)
- [ ] **M** `MOB-MNT.04` Dependencies and SDKs updated on a schedule decided for this project, with security updates prioritised `(extends CORE-SEC.08, CORE-OPS.07)`
- [ ] **M** `MOB-MNT.05` Developer account renewals, certificates, and push keys tracked with reminders
- [ ] **O** `MOB-MNT.06` Testing against each new OS beta before it ships
- [ ] **O** `MOB-MNT.07` Product analytics with consent (see [`./web.md`](./web.md) `WEB-ANL`)

## 15. Handover and ownership

*What this verifies: that the client can keep publishing the app without the agency, and that nothing depends on a single person's laptop or account.*

- [ ] **M** `MOB-HND.01` Developer accounts, store listings, and signing keys owned by or transferred to the client as agreed, with a recorded transfer
- [ ] **M** `MOB-HND.02` Push, analytics, crash-reporting, and backend project accounts listed with owner and payer
- [ ] **M** `MOB-HND.03` Build and release instructions followed successfully by someone other than the author
- [ ] **M** `MOB-HND.04` Release runbook covers: new release, hotfix, forced update, kill switch, key renewal
- [ ] **M** `MOB-HND.05` Handover sign-off covers store access and signing, not only the code
- [ ] **O** `MOB-HND.06` Short walkthrough video of the release process

---

## Completion summary (fill in per project)

| Section | Items that apply | Done | N/A (reason noted) | Open | Notes |
|---|---|---|---|---|---|
| 1 Platform decisions | | | | | |
| 2 UX and accessibility | | | | | |
| 3 Compatibility | | | | | |
| 4 Offline and local data | | | | | |
| 5 Mobile security | | | | | |
| 6 Permissions and privacy | | | | | |
| 7 Push notifications | | | | | |
| 8 App and backend contract | | | | | |
| 9 Purchases and payments | | | | | |
| 10 Performance | | | | | |
| 11 Build, signing, release | | | | | |
| 12 Store listing and review | | | | | |
| 13 Mobile testing | | | | | |
| 14 Monitoring and upkeep | | | | | |
| 15 Handover | | | | | |
| Companion checklists | | | | | |

**Proposed go-live gate:** every M item and every active C item is Done, or N/A with a reason, or a documented exception the client has accepted in writing. This applies to the companion checklists as well.

## Decisions this checklist depends on (not made here)

- Default technology stack and cross-platform framework ([`ENG-Q01`](../../open-questions.md))
- Multi-client staging database and runtime isolation ([`ENG-Q18`](../../open-questions.md))
- Autonomous LLM agent tool guardrails ([`ENG-Q19`](../../open-questions.md))
- Solo-developer continuity and bus-factor floor ([`ENG-Q20`](../../open-questions.md))
- Hard monthly spend caps on third-party AI provider dashboards ([`ENG-Q21`](../../open-questions.md))
- Organization-managed contractor account lifecycle ([`ENG-Q22`](../../open-questions.md))
- Who owns developer accounts and signing keys (client or agency)
- Store fees and payment route for digital goods (Finance, Legal)
- Privacy and children's data rules (Legal)
- Support and update commitments after launch (Project Delivery, Sales)
- Whether the tags above are accepted as proposed

## References to verify during the research step

Named as reference points only, not adopted standards: OWASP mobile application security guidance, Apple and Google store review and developer policies (these change often), and platform accessibility guidance. Applicable privacy laws are for Legal to determine.
