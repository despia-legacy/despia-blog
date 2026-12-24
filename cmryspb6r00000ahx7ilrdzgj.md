---
title: "Restore Purchases Button Missing? Fix Guideline 3.1.1"
seoTitle: "Restore Purchases Button Missing? Fix Guideline 3.1.1"
seoDescription: "Troubleshoot App Store Guideline 3.1.1 when Restore Purchases is missing, hard to reach or returns no active subscription in a Despia app."
datePublished: 2026-07-24T10:26:33.337Z
cuid: cmryspb6r00000ahx7ilrdzgj
slug: restore-purchases-button-missing-fix-guideline-3-1-1
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/dbb538bd-1036-4460-b03f-77bcbafe0650.png
tags: android-app-development, ios, android, ios-app-development, revenuecat, appreview

---

Did App Review flag a missing restore option even though your app checks subscriptions at startup? [Apple’s Guideline 3.1.1](https://developer.apple.com/app-store/review/guidelines/) calls for a restore mechanism for restorable purchases. A background entitlement check can leave a returning customer with no way to initiate that action.

## Follow the reviewer’s route

Open the submitted version on a fresh install. Sign in with the review account, open the paywall and look for **Restore Purchases** before buying a plan. Check these failure points in order.

| Symptom | What to check |
| --- | --- |
| The button only appears after purchase | Move it outside the premium-only section. |
| The button closes the paywall but nothing else happens | Check whether it only reads local purchase history. |
| Customer Center opens without a restore option | Review the RevenueCat configuration for that project. |
| Restore completes but the screen stays locked | Check the store account, RevenueCat identity, product mapping and active entitlement IDs. |
| Dismissing the sheet shows a success message | Treat dismissal as a refresh opportunity, never as proof of purchase. |

## Verify what the button calls

For an installed Despia build with RevenueCat configured and the SDK imported, the click handler opens Customer Center with `despia('revenuecat://center')`. The customer then chooses Restore. See the [complete button and callback example](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) and the [Despia SDK reference](https://setup.despia.com/payments/revenuecat/reference).

## What to put in review notes

List the navigation steps from launch to the control. Describe the actual label and the next action inside the sheet. If the issue was visibility, explain which screen changed. If it was billing configuration, verify the fix in the submitted build before replying. Never promise a particular review outcome.

[Configure a Despia mobile build](https://despia.com/) to test your web app with native store billing.