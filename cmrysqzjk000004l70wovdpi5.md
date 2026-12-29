---
title: "Base44 Restore Purchases: Fix Guideline 3.1.1"
seoTitle: "Base44 Restore Purchases: Fix Guideline 3.1.1"
seoDescription: "Choose the correct restore flow for a Base44 iOS build or a Despia mobile app using RevenueCat. Check accounts and troubleshoot missing access."
datePublished: 2026-07-24T10:27:51.551Z
cuid: cmrysqzjk000004l70wovdpi5
slug: base44-restore-purchases-fix-guideline-3-1-1
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d4749e27-ba80-43bc-9d68-102099ae5da2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d4749e27-ba80-43bc-9d68-102099ae5da2.png
tags: android-app-development, ios, android, ios-app-development, revenuecat, base44, appreview

---

Looking for the right way to restore a subscription in a Base44 mobile app? Check which build you submitted. The restore control needs to use the billing system that handled the purchase.

To put the fixed paywall on your test phone, [follow the Base44 store build instructions](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) for iOS or Android.

## Did you generate the iOS files in Base44?

Use [Base44’s restoring purchases instructions](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores). Base44 supports Apple In-App Purchase in its iOS build. Adding the Despia NPM package to that project alone won’t install RevenueCat in an existing binary.

## Did you build the Base44 app with Despia and RevenueCat?

Configure Customer Center in RevenueCat and make Restore available. In Base44, ask the builder to install `despia-native` and add a **Restore Purchases** button to the plan screen. Keep it available to returning customers who currently appear to be on the free plan.

Use this in the Base44 client after sign-in. Keep the import at module scope. The callback should belong to one active billing screen.

Show the result beside the current Base44 account. In the React component that owns billing, import `useState` and declare `const [message, setMessage] = useState('')`. Render `<p role="status">{message}</p>` under the button. Import the SDK once at the top of the client file.

```javascript
import despia from 'despia-native'
```

Put this part in the existing Restore button’s click handler. It assumes your signed-in customer listener is already registered and refreshes the visible plan. If you already handle Customer Center events centrally, add the cases there.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) {
  window.onRevenueCatCenter = activity => {
    if (activity.event === 'restoreFailed') {
      setMessage('Could not restore. Check the store account and try again.')
    }
    if (activity.event === 'restoreCompleted') {
      setMessage('Restore finished. Checking your current plan…')
      despia('revenuecat://customer')
    }
    if (activity.event === 'dismissed') despia('revenuecat://customer')
  }
  despia('revenuecat://center')
}
```

This partial event tells the account page when to request updated customer information.

```json
{"event":"restoreCompleted"}
```

A restore and a dismissal can each trigger a refresh. Use those reads to update the view. Never increment a balance for each callback. Clear the status when the account changes.

The user selects Restore in the sheet. Follow the [Customer Center callback example](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) to refresh access after restore or dismissal. The legacy purchase history query cannot trigger this flow.

## Check the account before granting access

Compare the signed-in Base44 account with the RevenueCat identity used at purchase. Check the store account on the test device too. If a restore completes but the paid screen stays locked, check the product’s entitlement mapping in RevenueCat and the active IDs returned by `revenuecat://customer`. Verify protected actions on your backend.

Give App Review the exact path to the button. Check [Guideline 3.1.1](https://developer.apple.com/app-store/review/guidelines/) and the [Despia billing documentation](https://setup.despia.com/payments/revenuecat/reference) before submitting your [Despia build](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-restore-purchases-fix-guideline-3-1-1&utm_content=home_1).
