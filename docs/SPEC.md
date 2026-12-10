# Mac Remote blueprint (formerly TailView)

Version 1, 2026-10-30. Owner: Alex. Update this file when features, pricing, permissions, or distribution change.

## 1. The product in one minute

Mac Remote (formerly TailView; renamed for App Store search on 2026-11-07, shipping in iOS 1.0.1) lets an iPhone or iPad view and control the owner's Mac over Tailscale, with Mac sound on the device and the device microphone on the Mac. It is for people who need to return to a running Mac app away from the keyboard. The Mac host is free; iOS is a free download with a seven-day trial and a $9.99 US one-time permanent unlock. Both sides use Apache 2.0 source. Public release is in preparation, not approved or available merely because an App Store record exists.

## 2. Premise and hook

- **Premise:** a task is still running on the Mac, but the owner is on their phone or iPad. Existing work on this tool demonstrates this personal need; external demand is still an assumption.
- **Hook:** show a real task being checked and completed on the actual Mac from an iPhone, with pairing and consent visible. Land on the setup page and let people try their own Mac before buying.

## 2a. The bet

The first audience is Mac owners already comfortable with Tailscale. The key result is useful control of the existing desktop without a hosted remote-desktop account. Risks are setup friction, variable audio/network behavior, and willingness to pay once; the feedback path tests those directly.

## 3. The offer and price

- Free iOS download. Pair and finish setup before choosing a trial.
- Explicit free non-consumable `com.10x.tailview.ios.trial7`, named **7-day Trial**. It starts on the original verified transaction, lasts seven days, and never auto-charges.
- Non-consumable `com.10x.tailview.ios.lifetime`, **Lifetime Unlock**, $9.99 US base price; use Apple's localized price in the app.
- Expiry stops viewing, remote input, and audio, including an active session. Saved configuration, pairing, help, purchase, and restore remain available. Restore never restarts the trial; refunded/revoked access must not remain unlocked.
- Verified purchase results and transaction updates change access before the transaction is finished. A refresh started before that event cannot overwrite it. Launch, foreground, and restore still reconcile with Apple's current entitlements; historical purchases alone never grant access.
- Free Mac companion. No subscription, RevenueCat, external checkout, or custom license service. Development access is separate and must not enter the release entitlement path. Family Sharing is not promised.

## 4. Unit costs and margin

Session processing and bandwidth run on the user's devices/network. No TailView-hosted relay, account backend, or usage billing is provisioned. Apple distribution fees, commissions, and taxes apply to the developer's actual agreement; no net-margin estimate is asserted here. Tailscale's plans are separate. Static Pages hosting and public source do not add a paid hosting platform.

## 5. Getting customers

Launch through the product/setup page, source repository, and intended App Store listing. The initial demonstration must show a useful remote task and the real setup. Broader outreach and growth campaigns are outside this launch implementation; no traffic or conversion target is invented.

## 6. Feedback path

Use the explicit seven-day trial on a person's own Mac. Ask where setup first became unclear and whether the remote task succeeded before asking whether they would buy. GitHub Issues is the public support route; no credentials, screen contents, or raw logs belong there. Alex owns outbound communication.

## 7. Platforms and infrastructure

macOS 14+ host, iOS/iPadOS 17+ viewer, Tailscale on both, TCP 47820 bound to Tailscale IPv4. Optional BlackHole 2ch is installed separately. Source: `MacHost/`, `IOSViewer/`, `Shared/`, widgets/live controls. Direct Mac distribution uses Developer ID, hardened runtime, notarization, and a stapled DMG (current: Mac Remote 1.0.1 (31), GitHub release `v1.0.1-mac`). iOS uses App Store Connect record `6828728093`; 1.0 (`20261030110510`) and both purchases were first submitted on 2026-11-07 and are waiting for review, with automatic release on approval. Listing (en-US and the es-MX second keyword field) and review notes: [app-store-metadata.md](release/app-store-metadata.md). Website: `https://alexmorris10x.github.io/tailview/`.

## 8. Brand and look

The app is named **Mac Remote**: App Store name "Mac Remote Desktop & Control", subtitle "Control your Mac from iPhone", home-screen and in-app name "Mac Remote", and the free Mac companion is also "Mac Remote". Bundle IDs, product IDs, keychain items, code identifiers and the repo keep `tailview` so pairings and purchases carry over; the Debug build stays TailView Dev. Store copy mentions Tailscale only as "works with Tailscale". It uses the violet-screen/pointer icon, native SwiftUI controls, and plain labels such as **Start sharing**, **Pair Mac**, and **Start 7-day free trial**. The website's device illustration is labeled as an illustration, not an app screenshot.

## 9. Rules for anyone changing it

Sharing starts only after Mac consent; remote control also requires explicit consent on both sides and macOS Accessibility. Audio is on by default with no settings: when a paired viewer connects, Mac sound plays on the device and the device microphone reaches the Mac (through BlackHole 2ch, selected as the Mac's input while a paired viewer is connected and restored afterwards). Both recover on their own after interruptions, route changes and reconnects. The viewer bar has one Mic mute and one Speaker mute per session; audio moves to whichever paired device is opened. Pause persists, revocation removes access, and pairing codes expire after five minutes/first use. Never embed real credentials, claim always-direct networking, or treat source availability as an audit. Preserve Dev/Release identities and verify purchases through StoreKit.

## 10. Features

| Feature | Current state | Main source |
| --- | --- | --- |
| Setup, timed pairing, saved devices, pause/revoke | Implemented | `MacHost/HostModel.swift`, `HostConsent.swift`, `IOSViewer/ViewerModel.swift` |
| Trial, permanent unlock, restore, stream expiry | Implemented; Apple runtime acceptance pending | `PurchaseAccess.swift`, `Shared/TrialAccessRules.swift`, `StreamAccessGate.swift` |
| Main-screen view and two paired viewers | Implemented | `ScreenCapture.swift`, `VideoServer.swift`, `RemoteScreenView.swift` |
| Pointer, keyboard, modifiers, text paste, window controls | Implemented behind consent | `ControlInjector.swift`, `RemoteKeyboardInput.swift`, `ViewerView.swift` |
| One audio owner (the device last opened), Mac sound and microphone always on with automatic recovery; mic follows iOS input (AirPods/headset) | Implemented | `AudioRoutingController.swift`, `AudioSink.swift`, `ViewerModel.swift` |
| Widgets, Live Activity, advanced display controls | Implemented with OS limits | `LiveActivity/`, `LiveControls/`, `MacHost/DisplayControl/` |
| App Store rating request: when the third remote session lasting 2+ minutes ends with the app in front, at most once per app version; never over the purchase, trial or expired-access screens | Implemented (1.0.1) | `IOSViewer/ReviewPrompt.swift`, `ViewerView.swift` |
| Contact Alex (app standard part 9): Settings › Support is the second section, with "Tell me anything: a bug, a wish, a complaint. I read every message and ship fixes fast.", **Message Alex on Telegram** (https://t.me/alexmorris10x), a copyable Support ID (StoreKit `appTransactionID` on iOS 18.4+, else the original ID of the first purchase; hidden when neither exists), **Copy Support Details** (app, version and build, iOS, device model, purchase state, Support ID), Support and Privacy Policy. Mac Remote Access carries the same Telegram link beside Support | Implemented (1.0.1, build 65) | `IOSViewer/ContactAlex.swift`, `ViewerView.swift`, `PurchaseView.swift` |
| Getting the Mac app: with no saved Mac, setup step 2 "Get the free Mac app" offers **Send Mac Download Link** (share sheet: AirDrop, Messages, Mail to your Mac), **Copy Link** and the setup guide. The link is `mac.html`, one page with the Download for Mac button (the current notarized DMG), three steps and the Tailscale note; `setup.html` step 2 has the same button | Implemented (1.0.1, build 66) | `IOSViewer/ViewerView.swift`, `docs/site/mac.html`, `docs/site/setup.html` |

## 11. Screens

Mac setup shows Tailscale, Screen Recording, **Start sharing**, BlackHole 2ch only when it is missing, control consent, and paired-device revocation; no audio options or diagnostic status lines. iOS setup permits **Pair Mac** before access purchase. **Mac Remote Access** contains trial, localized permanent price, and **Restore Purchases**. The connected viewer has the remote screen, toolbar, and the Mic and Speaker mutes; Settings owns consent and lock-screen preferences, with no audio options or status lines. The keyboard button remains tappable when control is unavailable: it offers explicit device consent or explains the Mac control and Accessibility requirements. Keyboard focus resumes after settings and purchase sheets, and the button reflects the visible software keyboard.

## 12. Quality bar

A fresh setup must pair without spending trial time, disclose each permission, and stop sessions on pause/revoke/expiry. Purchase cancellation, pending approval, verification failure, restore, and revocation must not grant unintended access. Pure trial/consent/transport/audio checks passed. Five local StoreKit scenarios passed on an unlocked physical iPhone: trial/original-deadline restoration, lifetime/restoration/refund, pending approval, cancellation, and catalog failure. Local tests wait for StoreKit’s entitlement snapshots after mutations. Declined Ask to Buy retry remains unresolved because the local service replayed a failed transaction as a verified update during restore and also returned error 2010 on retry. The full suite and Apple sandbox/TestFlight behavior remain unverified. Clean customer setup, Apple sandbox purchase/restore, screenshots, and exercising the reviewer-owned Mac setup remain in [TODO](TODO.md). The complete own-Mac review instructions are saved in App Store Connect; reviewer acceptance is unverified. Corrected build `20261030110510` is processed, has its export-compliance answer saved, and is selected for version 1.0 in App Store Connect. iOS 26.5 is now installed after iOS 27 simulator overloads, but T3 does not enumerate the new simulator profiles or paired physical iPhone. Screenshots and physical sandbox validation remain blocked by that device-tool limitation.

## 13. Standard parts

| Part | Status |
| --- | --- |
| Dev/production; XcodeGen | Separate identities and schemes; implemented |
| Payments | Direct StoreKit non-consumables; deliberate exception to subscription defaults |
| Internal accounts; transactional email | No account or email backend; Dev access is not customer revenue |
| Public page | Live on GitHub Pages; notarized Mac download published (`mac.html` is the page to send to a Mac; update its DMG link with each Mac release); App Store link pending |
| Analytics; feedback pass; waitlist | No tracking SDK or waitlist; explicit free trial supplies evaluation access |
| Referrals; affiliates | Not now |
| Blueprint and backlog | This file and TODO are canonical |

## 14. Not now

Windows/Linux hosts, hosted accounts/relays, multi-monitor selection, file transfer, subscriptions, and growth-system integrations. Advanced display controls remain optional and do not replace a locked Mac.

## 15. Decisions and remaining questions

**Decided (2026-10-30):** free trial followed by one permanent purchase, free Mac host, setup before trial, explicit consent, Apache 2.0 source, direct notarized Mac distribution. **Assumptions:** Tailscale setup is acceptable and the remote result earns a purchase. **Account status:** the Developer Program agreement is accepted; Paid Apps and Free Apps agreements are Active. **Release gates:** working Apple purchase runtime, remaining store assets, exercised review access, and Alex's submission/release decision; see TODO.
