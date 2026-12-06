---
name: store-rejection-prevention
description: Pre-submission gate and lessons learned for getting a mobile app through Apple App Review and Google Play review without rejection. Use before the first upload of a new app, before any release that adds permissions, SDKs, ads, subscriptions, AI or new regions, after a rejection, or when asked "is this ready to submit / publish". Covers subscriptions and in-app purchases, privacy and Data safety answers, screenshots and metadata, third-party IP, account deletion, review notes, and the build-day mistakes that cost days.
---

# Store rejection prevention

Distilled from real releases of several indie apps (Android + iOS + Mac, free, ads, one-time purchase and subscription). Every rule below exists because it cost us a rejection, a lost build number, a blocked release or days of waiting. Nothing here is tied to one app.

Pair with `app-store-connect-release` (Apple console steps), `google-play-release` (Play console steps) and `fastlane-release-automation` (building and uploading). For a scripted code scan, the open playbook <https://github.com/mjmirza/app-store-compliance> can be run first; treat its output as advice, not proof (see "Scanner caveats").

## How to use

1. Work the **Gate checklist** top to bottom. Mark each item `verified` (you saw it in the console, the build or the code), `user-provided`, or `unresolved`.
2. Give the owner a verdict: **CLEAR** only when no item is `unresolved`; otherwise **BLOCKED** with a numbered fix list.
3. Uploading, submitting, pricing, agreements and account changes are the owner's explicit go-ahead. Never self-approve.
4. Never put keys, passwords, tokens, keystores, `.p8` files, provisioning profiles or sandbox-tester credentials in chat, notes, commits or logs. Refer to them by name only.

## Gate checklist

### A. What the app really does vs what you declare
- [ ] **Privacy answers match runtime behaviour.** Apple privacy labels, the privacy manifest, and Play Data safety must cover every SDK you ship (ads, analytics, crash reporting, purchases, push, auth, backend). List the SDKs from the dependency files, then answer; never answer from memory of an older build.
- [ ] After adding or updating any SDK, diff dependencies since the last declaration and re-answer if anything collects data.
- [ ] Privacy policy URL is live (HTTP 200), names every SDK and data type, and its **deletion wording matches** the Play Data safety answer and the in-app behaviour. Mismatch (policy says "email us to delete", form says "no deletion") is a classic flag.
- [ ] One contact email, chosen on purpose, identical in the policy, support page and both consoles.
- [ ] Ads: "contains ads" ticked; advertising-ID declaration answered; check the **merged release manifest** for the ad-ID permission rather than guessing. On iOS: ATT prompt text and tracking answers; in the EEA/UK, a consent flow (UMP) tested on a **release** build.
- [ ] Apple **privacy manifest** present for the app and required-reason APIs declared (for example user defaults, file timestamps, system boot time). Missing manifests are a mail-from-Apple warning at upload.
- [ ] Export compliance: set `ITSAppUsesNonExemptEncryption` correctly in `Info.plist`. Standard OS-provided TLS only means exempt (`false`); custom or proprietary crypto means you must answer the algorithms form honestly. Answering it once in the plist avoids a prompt on every build.
- [ ] Permissions: every permission in the merged manifest / Info.plist is used, justified in-app, and has a plain-language usage string (iOS) or declaration (Play). Remove unused ones; SDKs add permissions silently, so read the merged manifest.

### B. Accounts, sign-in and deletion
- [ ] If the app has accounts: **in-app account deletion** that really deletes (Apple 5.1.1(v), Play account-deletion URL). Sign in with Apple users: revoke the Apple token on deletion (server side).
- [ ] If sign-in exists, a **working demo account** with pre-populated data is in the review notes, and the backend stays up for the whole review window (reviewers test days later, from other regions).
- [ ] If the app offers third-party sign-in, Sign in with Apple is offered on iOS (4.8) unless an exemption applies.
- [ ] User-generated content: report, block, and community-rules agreement before first post (Apple 1.2); moderation contact in review notes.
- [ ] No accounts? Say so in the privacy policy and Data safety answer ("no account, nothing to delete").

### C. Subscriptions, in-app purchases and ads
- [ ] **Digital goods use StoreKit / Google Play Billing only.** No external payment links or "buy on our website" for in-app digital content.
- [ ] **Restore Purchases** is visible in the app (Apple 3.1.1), works after reinstall, and works on a fresh device.
- [ ] Paywall shows price, billing period, trial length and what happens at renewal **before** the purchase button; links to Terms of Use and Privacy Policy are inside the app, and the same links are in the store listing / description (Apple 3.1.2). Trial text must match the real offer.
- [ ] Every product: reference name, product ID, price in all territories you sell in, localisation, review screenshot and review notes (iOS). Status must be **Ready to Submit / Active**, not "Missing Metadata". The **first** IAP or subscription must be submitted *together with* an app version; attach it on the version page.
- [ ] Product IDs in code equal the console IDs exactly. IDs are permanent: decide naming once.
- [ ] Test a **real** purchase path before review: StoreKit config file locally, then Apple **Sandbox** tester on a device; Play **licence testers** on an internal track. A local StoreKit pass is not proof of a Sandbox or production pass; say which you ran.
- [ ] Test lifecycle: purchase, cancel, restore, expiry, re-subscribe, offline start, reinstall. If a paywall can block features, core pre-purchase functions (settings, help, restore, privacy) must stay reachable.
- [ ] If you use a purchase backend (for example RevenueCat), verify the production *and* sandbox server notification URLs, the store keys show **Valid**, and the entitlement the app checks exists in both environments.
- [ ] Price changes and territory changes are customer-facing and hard to undo: owner approves the exact value before you save.
- [ ] Rewarded ads: closing the ad early must not grant the reward; test on a release build.
- [ ] Android: handle refund / pending-purchase states if volume justifies it; acknowledge purchases within the window or Google refunds them.

### D. Listing, screenshots and metadata
- [ ] **Screenshots show the real app in use**, not marketing art alone, and nothing in them shows another company's trademark, characters, logos or game footage (Apple 4.1, 5.2). One borrowed brand in a screenshot caused a rejection for us.
- [ ] App name, subtitle, keywords and description contain **no other brand's name** and no claims the app cannot do. No "official", no "#1", no competitor names, no unreleased features (Apple 2.3).
- [ ] Third-party fan / guide / companion apps: assume they will be rejected for IP (4.1(a), 5.2.1) however neutral the wording; get written permission or use clearly original names, art and content. "Honest wording" fixes the hidden-feature problem, not the IP problem.
- [ ] Apple required sizes present for the devices you support: a current iPhone size set and a 13" iPad set if the app runs on iPad; Mac sets if Mac is enabled. Check exact pixel sizes in the console, as they change.
- [ ] Play: icon 512x512 PNG, feature graphic 1024x500, 2-8 phone screenshots; tablet screenshots if you declare tablet support. **Assigning** an image to the listing is a separate step from uploading it to the library; re-open the listing to confirm.
- [ ] No placeholder text, lorem ipsum, "coming soon" buttons, dead links or prototype copy anywhere in the shipped app.
- [ ] Features that exist only in a prototype are not shown or mentioned. Hidden or undisclosed functionality is a 2.3.1 rejection.
- [ ] Age rating questionnaire answered for the app as it behaves, in each store. If you override a calculated rating upward (for example for regional rules), record why.
- [ ] Category, availability (countries), price and content-rights answers saved; reload the page and confirm they persisted.
- [ ] Fonts, images, sounds and code are licensed for redistribution. We removed a commercial system font from an app before first upload.

### E. Review notes and communication
- [ ] Review notes written for a person who has never seen the app: what it is, how to reach each feature, demo account, how to trigger the purchase, anything that needs hardware or a companion app (provide a video or a test setup).
- [ ] Anything reviewers can't reach on their own (needs a Mac companion, a physical device, a region, a paid account) is explained, with a screen recording attached.
- [ ] Respond to a "2.1 information needed" message fast and completely; it is a request, not a rejection, but slow answers lead to one.
- [ ] Repeat violations escalate (Apple warns of Developer Program removal). After a rejection, fix the root cause and **review every other surface** (name, icon, screenshots, text) against the cited guideline before resubmitting, not just the one item named.

### F. Build and release mechanics
- [ ] **Test the R8 / release build on a real device before every Play upload.** A debug-only pass hid a launch crash from shrinking (database / work-manager classes stripped). Keep `mapping.txt` per release.
- [ ] Version name and **build number**: each upload needs a number higher than any previous upload for that app/platform, including builds that failed processing. Ask App Store Connect for the latest and add 1; do not guess.
- [ ] A build uploaded to TestFlight cannot be re-uploaded with the same number; a new exported IPA is a new build. Build number changes belong in a committed change, not an uncommitted edit.
- [ ] Build from a clean, committed state; record repo, branch and commit hash for every build you submit.
- [ ] iOS: App Store distribution profile exists for the bundle ID; if none exists locally, create it in the developer portal or use automatic signing with an API key (see `fastlane-release-automation`).
- [ ] Android: Play App Signing on; the upload key is kept off git and backed up somewhere safe; `applicationId` and iOS bundle ID are **permanent** once uploaded, so decide the name first (including a trademark search).
- [ ] Target API level is current for the year; the Play Console pre-launch report has no crashes.
- [ ] Wait for the build to show **Ready / Processed** in the console before picking it. "Uploaded" does not mean "processed".
- [ ] Choose release timing deliberately: manual vs automatic release after approval. Do not leave "automatic release" on by accident.
- [ ] Status words are different states, never interchange them: *uploaded, processed, in internal testing, submitted, in review, approved, released*.

### G. Google Play specifics we hit
- [ ] New **personal** developer accounts must run a closed test with at least 12 testers for 14 continuous days before production access. Start it early, it is calendar time, not work time. Re-check the current rule in the console.
- [ ] Developer verification and trader-status declarations (EEA / UK distribution) have dates; check Play Console banners and finish them before release.
- [ ] Production "changes in review" containing only availability changes does **not** include your build; confirm the build is actually part of the release.
- [ ] Staged rollout (for example 20% then 100%) for production; watch Android vitals after each step.
- [ ] Brand / OAuth verification (Google Sign-In consent screen) takes days; start it before launch week.

### H. Apple specifics we hit
- [ ] Submitting a new version while a previous build is "Waiting for Review": you can remove it from review and swap in a better build; do this before it moves to "In Review".
- [ ] Banner "Missing Compliance" on a build means the export-compliance question is unanswered; set the plist key to stop repeating it.
- [ ] Some sections (price, availability, category, age rating, content rights, app privacy) block submission until saved. Walk every sidebar section once.
- [ ] iPad: if the app runs on iPad it needs iPad screenshots; if you do not want that, restrict device families before the first upload.
- [ ] Mac App Store is a separate record, build and review from iOS; keep their numbers and notes separate.
- [ ] Sandbox tester accounts: create in App Store Connect, never store their passwords in notes; sign in on the device under Settings, not in the app.

## Scanner caveats (automated audit tools)
Code scanners only see code. In our runs they flagged a "missing privacy policy" that was live and saved in the console, flagged public ad IDs as "secrets", and flagged an Apple rule from a code comment on an Android-only app. Always check each finding against reality, correct false positives in writing, and keep the **human checks** list (policy live, Data safety matches runtime, IAP reachable by a reviewer, real screenshots, closed-test requirement, consent flow, `app-ads.txt` on your developer site if you run ads) as a separate half of the report.

## Final report format

Return: verdict (CLEAR / BLOCKED), a table of findings (item, store, guideline, severity, concrete fix, file or console page), what was **verified** vs **assumed**, the commit hash and build number checked, and the exact items the owner must do themselves (account, payment, identity, agreements, signing keys, submission).
