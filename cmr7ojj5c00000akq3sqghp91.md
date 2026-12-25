---
title: "Base44 In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Base44 In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Check RevenueCat access in a Base44 mobile app with Despia. Verify paid requests in a backend function without waiting for a webhook."
datePublished: 2026-07-05T11:00:18.512Z
cuid: cmr7ojj5c00000akq3sqghp91
slug: base44-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/ecbf0d76-f6ad-4e99-a9e6-98e9e402ef63.png
tags: mobileapp, revenuecat, base44

---

Want to sell subscriptions in a Base44 mobile app without maintaining a copy of every purchase? With Despia and RevenueCat, you can display the current plan in your Base44 project and verify paid requests in a backend function. This uses the Despia build, separate from Base44’s own iOS purchase integration.

## The two questions, and why neither needs a webhook

For on-demand access, separate the two decisions below. If a plan change must trigger work while the app is closed, consider [server-side webhooks](https://setup.despia.com/best-practices/backend/revenuecat/webhooks).

*   What should the app show this user. A display decision the device can answer on its own.
    
*   Should the server run this protected action. A trust decision only the server can make safely.
    

Use customer state for display and verify authorization on the server.

## Build the paywall in RevenueCat, then add the keys in Despia

Before any gating works, the products and the paywall live in RevenueCat, and Despia turns the integration on at build time. This is a one-time setup.

In RevenueCat at app.revenuecat.com:

1.  Create a project. It is free until you cross a monthly revenue threshold, so it never blocks a Base44 build in progress.
    
2.  Add an App Store app under Project settings, Apps, with your iOS bundle id and an App Store Connect API key that has App Manager access, plus an in-app purchase key.
    
3.  Add a Play Store app the same way, using the same package name as the bundle id and your Google Play service account JSON.
    
4.  Create your entitlements, one per unlock such as `premium`, then import your store products and attach each one to its entitlement.
    
5.  Group the products into an offering, say a `default` offering with a monthly and an annual package, and design the paywall against it in RevenueCat's paywall editor. Layout and pricing copy are set there, not in your app.
    
6.  Copy the iOS and Android public SDK keys from Project settings, API keys.
    

Then in the Despia Editor, open App, Settings, Integrations, RevenueCat, and paste both keys exactly. Trigger a fresh build afterwards. The RevenueCat SDK compiles into the binary, so it cannot arrive over the air, and until you rebuild the integration stays dormant even with the keys saved: purchases fail quietly and entitlement checks return nothing.

With the build done, install the SDK with `npm install despia-native` and open that paywall from your web layer:

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  despia(`revenuecat://launchPaywall?external_id=${encodeURIComponent(userId)}&offering=default`)
}
```

Use RevenueCat's native paywall rather than building one in Base44. It renders each user's price in their own currency, ships as conversion-focused templates, and can be restyled from the RevenueCat dashboard without another build. If you have a reason to run a custom purchase flow instead, the [reference](https://setup.despia.com/payments/revenuecat/reference) covers the alternatives.

## Check the Base44 account behind a subscription

Keep the Base44 user and RevenueCat identity aligned. Run the check after login finishes. If a restored customer sees the free plan, compare the ID associated with the original purchase and the identity active in the installed build.

Reuse the SDK import in the Base44 client. This lookup checks `premium` for the current customer. Verify protected data separately on the server.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Try a protected Base44 action as a second account after restoring the first account’s purchase. On a failed [customer lookup](https://setup.despia.com/payments/revenuecat/reference), let the user try again. Keep [the restore control](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) independent of the Base44 access check. The SDK may return cached data.

## Verify paid access on the server

In the Base44 backend function, derive the customer from the authenticated caller. Look up the active grant before returning paid data. Test a signed-out request, an expired plan and a valid subscriber separately.

## What you trade away

Skipping webhooks costs you the instant push. A cancellation will not cut a live session on the same second or auto-send a lapse email; you learn about it at the user's next check, which is usually their next request anyway. If you later need true real-time behaviour, add a webhook then as an extra layer. It is never the thing to debug before your first paying user.

## Ship your Base44 app to the stores

Your Base44 app runs as a real iOS and Android binary through Despia, with native purchases one call away and no native project to maintain.

[Read the full RevenueCat setup guide at setup.despia.com](https://setup.despia.com/payments/revenuecat/introduction)