---
title: "Lovable Restore Purchases: Fix Guideline 3.1.1"
seoTitle: "Lovable Restore Purchases: Fix Guideline 3.1.1"
seoDescription: "Fix a missing Restore Purchases control in a Lovable iOS app built with Despia. Check paywall visibility and open RevenueCat Customer Center."
datePublished: 2026-07-24T10:30:25.265Z
cuid: cmrysua5e000009j47g6ve1sh
slug: lovable-restore-purchases-fix-guideline-3-1-1
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3e375d91-7332-49f4-9f70-33d765c58e1d.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3e375d91-7332-49f4-9f70-33d765c58e1d.png
tags: android-app-development, ios, android, ios-app-development, revenuecat, lovable, appreview

---

If Apple can’t find Restore Purchases in your Lovable mobile app, start by opening the paywall in the submitted build. A link that exists only on your published website won’t help a reviewer who cannot reach it from that screen.

For an iPhone test, [publish the Lovable app to TestFlight through Despia](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) and verify the restore button with a test purchase.

## Check which app you submitted

These instructions apply when your Lovable project runs inside a Despia build configured for RevenueCat. A Lovable browser preview cannot open that native sheet. If you shipped a different runtime, use its purchase integration.

## Connect the Lovable paywall

In Lovable, locate the component that renders the subscription options. Put **Restore Purchases** beside them, outside any condition that only renders for current subscribers. A returning customer may have no active entitlement in the UI yet.

Install the NPM package `despia-native` in your web project. Place the import in the client module and the listener in the persistent billing view after it mounts.

Add `<button type="button" id="managePlan">Restore Purchases</button>` and `<p id="restoreStatus" role="status"></p>` to the installed app’s plan screen. In React, set the matching elements’ IDs and register the code once after they mount.

```javascript
import despia from 'despia-native'

const manage = document.querySelector('#managePlan')
const status = document.querySelector('#restoreStatus')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
manage.hidden = !isDespia
if (isDespia) {
  window.onRevenueCatCenter = activity => {
    if (activity.event === 'restoreStarted') status.textContent = 'Restoring…'
    if (activity.event === 'restoreFailed') status.textContent = 'Restore failed. Try again.'
    if (activity.event === 'restoreCompleted' || activity.event === 'dismissed') {
      status.textContent = 'Checking your plan…'
      despia('revenuecat://customer')
    }
  }
  window.onRevenueCatCustomer = customer => {
    const ids = customer?.entitlements?.active
    status.textContent = customer?.ok && Array.isArray(ids)
      ? (ids.includes('premium') ? 'Premium active' : 'No Premium plan found')
      : 'Unable to check your plan. Try again.'
  }
  manage.onclick = () => {
    despia('revenuecat://center')
  }
}
```

For example, a dismissal can produce `{"event":"dismissed"}` even if nothing was restored. That’s why the label uses the subsequent customer response. Replace `premium` with your own entitlement and merge these updates into any existing listeners instead of registering duplicate callbacks.

Enable restoration in RevenueCat Customer Center. The user initiates the restore there. Keep the [customer and restore callbacks](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) in the app’s persistent client code so navigating away from the paywall won’t leave a stale component responsible for the result.

## Reproduce the review path

Start from a signed-out installation. Follow the exact sign-in steps you give App Review. Open the plan selection screen without buying anything. Verify that the restore control appears, opens Customer Center and offers restoration. If the control disappears after a route change, check the conditions around the subscription component first.

Read [Apple’s guidance on restorable purchases](https://developer.apple.com/app-store/review/guidelines/) and the [Despia Customer Center reference](https://setup.despia.com/payments/revenuecat/reference). [Build your Lovable project with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=lovable-restore-purchases-fix-guideline-3-1-1&utm_content=home_1) to check the submitted flow on iPhone.
