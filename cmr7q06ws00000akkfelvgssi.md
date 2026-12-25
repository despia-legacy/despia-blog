---
title: "Vue.js In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Vue.js In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Use RevenueCat with Despia in a Vue.js mobile app. Learn how to retain customer state across Vue routes without relying on a webhook for each request."
datePublished: 2026-07-05T11:41:15.397Z
cuid: cmr7q06ws00000akkfelvgssi
slug: vue-js-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/79425f4a-e3ae-40e0-84ac-4e01b0325d52.png
tags: vuejs, webview, vue, revenuecat

---

If your Vue mobile app shows a paywall again after a route change, check where you keep your subscription state. Despia can request the RevenueCat customer from the installed app so Vue can refresh the account view on demand.

## Two decisions, no event pipeline

A route guard can request current access when a screen opens. For work that must run before anyone returns to Vue, use a backend event handler.

## Create the paywall in RevenueCat and connect Despia

Configure this once. The products and paywall live in RevenueCat, and Despia activates them by compiling the SDK into a build.

RevenueCat side:

1.  Open a project at app.revenuecat.com. The free tier covers you up to a monthly revenue threshold.
    
2.  Add an App Store app carrying your iOS bundle id, an App Store Connect API key with App Manager access, and an in-app purchase key.
    
3.  Add a Play Store app with the matching package name and your Google Play service account JSON.
    
4.  Create your entitlements (`premium`, `no_ads`, whatever you unlock), import the store products, and attach each to its entitlement.
    
5.  Assemble the products into an offering such as `default`, then design the paywall for that offering in RevenueCat's paywall editor.
    
6.  Copy out the iOS and Android public SDK keys.
    

Despia side: in the Editor go to App, Settings, Integrations, RevenueCat, paste both keys, and start a fresh build. The SDK cannot activate over the air, so a rebuild is required, otherwise purchases fail without a sound and entitlement checks return empty.

Add the SDK with `npm install despia-native`, then open the paywall from Vue with a single call:

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  despia(`revenuecat://launchPaywall?external_id=${encodeURIComponent(userId)}&offering=default`)
}
```

Prefer RevenueCat's native paywall over building your own in Vue. The native paywalls show localized prices in each user's currency, ship as templates designed for conversion, and can be changed from the RevenueCat dashboard without a rebuild. See the [reference](https://setup.despia.com/payments/revenuecat/reference) for alternative setups.

## Keep Vue purchase state current across routes

Register the callback in client code that survives route changes. Write the result to your existing reactive account state instead of logging it. Clear the displayed grant when the account changes. Test by leaving the payment route while the request is pending.

Read `premium` in a persistent Vue client module so the response can reach both the paywall and the account view. Reuse your SDK import.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Switch accounts with a cached Vue route open. Ensure the prior customer’s plan disappears from that route. Keep [customer information](https://setup.despia.com/payments/revenuecat/reference) separate from route state. Let users retry a failed check without triggering [a restore](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). The SDK may return cached data.

## Verify paid access on the server

On your Vue app’s backend, authenticate each protected request and map that account to the RevenueCat customer. Hiding a component with `v-if` only changes what the page renders. Check the response from the protected endpoint after signing out.

## What you trade off

Skipping webhooks means losing the instant push. A cancellation will not cut a live session or send a lapse email on the same second; you learn about it at the next check, which is the next request anyway. When a feature truly needs real-time state, add a webhook then, on top of this rather than ahead of it.

## Ship your Vue app to the stores

Despia ships your Vue app as a real iOS and Android binary, native purchases and restores included, from the codebase you already have.

[Read the full RevenueCat setup guide at setup.despia.com](https://setup.despia.com/payments/revenuecat/introduction)