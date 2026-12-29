---
title: "Restore Purchases Button Missing? Fix Guideline 3.1.1"
seoTitle: "Restore Purchases Button Missing? Fix Guideline 3.1.1"
seoDescription: "Fix a missing Restore Purchases button under Apple Guideline 3.1.1. Test paywall scrolling and choose the right Despia or RevenueCat restore command."
datePublished: 2026-07-24T10:26:33.337Z
cuid: cmryspb6r00000ahx7ilrdzgj
slug: restore-purchases-button-missing-fix-guideline-3-1-1
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/73fbce9a-3ec0-4925-a8bf-c5c93a5d31e8.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/73fbce9a-3ec0-4925-a8bf-c5c93a5d31e8.png
tags: android-app-development, ios, android, ios-app-development, revenuecat, appreview

---

If Apple says your Restore Purchases button is missing, try opening the submitted build with an account that has no paid access. Can you reach Restore without starting a new purchase? Then check whether tapping it actually starts a restore or only reads the account’s current status.

[Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=restore-purchases-button-missing-fix-guideline-3-1-1&utm_content=home_1) provides different restore paths for [RevenueCat and direct store purchases](https://setup.despia.com/native-features/restore-purchase). Find the code that originally opened checkout. A restore action wired to the other billing integration can leave the account screen unchanged even if the user tapped the right button.

[Apple’s App Review Guideline 3.1.1](https://developer.apple.com/app-store/review/guidelines/) calls for a way to restore restorable in-app purchases. If you already check subscriptions at startup, a visible Restore Purchases action gives returning customers a way to ask the store to check again.

After checking restore behavior, use the Apple section of the [web app guide to store submission](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) to select the tested build.

## Why can I see Restore Purchases when App Review can’t?

Start from the screen the reviewer described. Use the review account, open the same plan selector and try the smallest screen your app supports. Look for a control hidden below the fold, behind a fixed footer or inside a section that only appears after you subscribe.

We built a small test paywall with 620 CSS pixels of plan information followed by two 48px buttons. The first button said Subscribe and the second said Restore Purchases. The page itself couldn’t scroll. We changed one property on the full-height paywall and tested it in Chromium 159 with Playwright.

| Viewport in CSS pixels | Overflow clipped | Vertical scrolling enabled |
| --- | --- | --- |
| 390 × 844 | Click confirmed | Click confirmed |
| 375 × 667 | Unreachable | Click confirmed |
| 320 × 568 | Unreachable | Click confirmed |

The button appeared in the page structure all six times. We scrolled the paywall to its limit, checked the button’s lower edge and confirmed clicks when reachable. This browser test measured access to a simulated button. It didn’t call StoreKit or restore a purchase.

For this full-screen layout, replacing `overflow-y: clip` with `overflow-y: auto` let the paywall scroll.

```text
.paywall {
  height: 100dvh;
  overflow-y: auto;
}
```

If you already have a scrolling sheet, check which container clips the content before adding another one. If the last button slides underneath a fixed navigation bar, use the [WebView safe area test](https://blog.despia.com/webview-safe-area-bottom-bar-cursor-codex) to measure the overlap.

## Which Despia command should the button call?

Use the purchase integration already configured in the installed app. The two examples below are alternatives. In a project using NPM, install `despia-native` if needed and import it once in your client module.

```javascript
import despia from 'despia-native'
```

### Despia In-App Purchase API

For the [direct purchase API](https://setup.despia.com/payments/in-app-purchase), follow the V3 staging setup with RevenueCat disabled. Register `window.onPurchaseEvent` and configure the product catalog on each new main document at your configured app origin. Wait for configuration to succeed before enabling the button.

Inside the installed app’s Restore Purchases click handler, call this command.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('iap://restore')
```

Look for `event === 'restore'` in `window.onPurchaseEvent`. Reconcile the returned `transactions` with the current account. An empty list is a valid result. For a routine entitlement check, use `iap://entitlements` separately. Apple may prompt for sign-in during a restore, so leave the restore request on the user’s tap.

### Despia with RevenueCat

If your installed app uses RevenueCat, configure the restore option in Customer Center and register the callbacks before opening it. Inside your button’s click handler, call this command.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://center')
```

The customer then chooses Restore in the native sheet. Handle `restoreCompleted` and `dismissed` in `window.onRevenueCatCenter` by requesting fresh customer information with `despia('revenuecat://customer')`. On a successful customer response, check the expected active entitlement. Handle `restoreFailed` separately so the customer can retry.

Closing Customer Center doesn’t prove a purchase exists. Reading local history alone doesn’t start a restore either. See the [complete RevenueCat callback example](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) and [Despia’s restore reference](https://setup.despia.com/native-features/restore-purchase).

## How do I verify the fix on an iPhone?

Install the build you plan to submit. Use test accounts and verify each outcome separately.

1. **A customer with an eligible purchase.** Reinstall, sign in with the appropriate app and store accounts, then restore. Verify the expected feature opens without buying it again.
2. **A customer without an eligible purchase.** Confirm the control is reachable. A completed check with nothing to restore should leave paid features locked.
3. **A customer who closes the sheet.** If you use Customer Center, dismiss it without restoring. Check that the app doesn’t announce a successful restore.
4. **A customer using larger text.** Reopen the paywall with a larger text setting and verify you can still reach and activate Restore.

If a store purchase is already associated with a different account, check [RevenueCat’s restore and transfer behavior](https://www.revenuecat.com/docs/getting-started/restoring-purchases) before changing access.

## What should I tell App Review?

Describe the path you verified in the submitted version. For example, if your app uses Customer Center and the fix was scrolling, your reply could read as follows.

> Open Settings, select Subscription and tap Restore Purchases below the plan options. In Customer Center, choose Restore. We updated the paywall so the Restore Purchases control remains reachable on smaller screens before a customer subscribes.

Replace the labels with the actual ones in your build. If your button starts the direct restore request, omit the Customer Center step. Include the tested build number and provide any required reviewer access through App Store Connect.

[Build your iOS app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=restore-purchases-button-missing-fix-guideline-3-1-1&utm_content=home_2) and use the [App Store submission checklist](https://blog.despia.com/publish-an-app-built-with-ai-to-the-app-store) to repeat the review path before resubmitting.
