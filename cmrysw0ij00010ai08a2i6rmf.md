---
title: "How to Add a Restore Purchases Button (iOS + Android)"
seoTitle: "How to Add a Restore Purchases Button (iOS + Android)"
seoDescription: "Add a Restore Purchases button to a Despia mobile app with RevenueCat Customer Center. Refresh active entitlements and handle cancellation or failure."
datePublished: 2026-07-24T10:31:46.079Z
cuid: cmrysw0ij00010ai08a2i6rmf
slug: how-to-add-a-restore-purchases-button-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2fc44298-3fa5-4137-b759-c0996cfff537.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2fc44298-3fa5-4137-b759-c0996cfff537.png
tags: android-app-development, ios, android, webview, pwa, ios-app-development, revenuecat, appreview

---

If someone reinstalls your iOS or Android app, how do they recover a subscription without buying it again? In a Despia app using RevenueCat, put a visible **Restore Purchases** control on the paywall or account screen. It opens Customer Center, where the user can start a restore.

Use the [web app publishing walkthrough](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) to install a test build on each platform before checking Restore Purchases.

## What does Restore Purchases mean?

Restore Purchases checks for eligible purchases you already made through the store so the app can unlock them again. It doesn’t charge you again, cancel a subscription or issue a refund.

An active subscription or a permanent upgrade can qualify. Restoring won’t renew an expired subscription. For consumable items such as credits, keep the remaining balance in your account system. A store restore alone can’t reconstruct how many you’ve spent.

If you paid on the website, sign in with the account that bought the plan. If you paid through the store, check the purchasing store account and the app account. [RevenueCat’s restore guide](https://www.revenuecat.com/docs/getting-started/restoring-purchases) explains how your transfer settings affect a purchase already associated with another customer.

## Configure the store and Customer Center

Link each store product to the intended RevenueCat entitlement. Enable the restore option in Customer Center and use a Despia build configured with the correct RevenueCat project and platform keys. If you use signed-in accounts, establish the correct RevenueCat identity before opening the sheet.

Install `despia-native` from NPM. Import it once in your client module. Register these callbacks before the first tap. If the app already uses them, add the branches there so you don’t replace its other handlers.

```javascript
import despia from 'despia-native'

window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}

window.onRevenueCatCenter = activity => {
  if (activity.event === 'restoreCompleted' || activity.event === 'dismissed') {
    despia('revenuecat://customer')
  }
  if (activity.event === 'restoreFailed') console.warn(activity.errorCode)
}
```

Replace `premium` with your entitlement ID. Use the result to update your interface. Keep backend authorization separate. If the customer request fails, show a retry option instead of concluding the user has no subscription.

## Connect the button

Put this in the existing click handler inside the installed app.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://center')
```

Opening the sheet doesn’t restore anything by itself. The customer selects Restore. Closing the sheet without restoring can still trigger a refresh. Neither dismissal nor a completed restore proves that a particular subscription is active.

## Check three outcomes

1. Restore with an account that owns a restorable product. Check for the expected active entitlement.
2. Close Customer Center without starting a restore. Confirm the app doesn’t show a success message.
3. Try an expired subscription without any other active grant. Check that the app doesn’t unlock paid features from a historical transaction.

The [Despia RevenueCat reference](https://setup.despia.com/payments/revenuecat/reference) distinguishes legacy purchase history from a restore request. For Apple’s rule on restorable purchases, see [Guideline 3.1.1](https://developer.apple.com/app-store/review/guidelines/). [Build your app with Despia](https://despia.com/) to test the flow on both stores.

If App Review could not find the control, [check the restore button against the Guideline 3.1.1 feedback](https://blog.despia.com/restore-purchases-button-missing-fix-guideline-3-1-1) using a fresh install.