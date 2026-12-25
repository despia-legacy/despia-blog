---
title: "React In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "React In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Use RevenueCat with Despia in a React mobile app. Learn how to handle component remounts without relying on a webhook for each request."
datePublished: 2026-07-05T11:36:42.094Z
cuid: cmr7puc0q000009kvhm7l3dwl
slug: react-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/e8812ef2-1f6a-4801-9181-4493d6f512b7.png
tags: reactjs, webview, mobile-app, webtoapp, react-web

---

When a React paywall works on the first visit but stops updating after navigation, check which component owns the RevenueCat callback. In a Despia build, you can request paid access information without waiting for a webhook to update your database.

## Skip the mirror, ask the source

React can render a pending view while the client waits for RevenueCat. Keep an error state separate from a successful read with no active plan. Otherwise a network problem can send paying customers back to checkout. Use webhooks if your backend needs to react independently of a user visit.

## Configure the paywall in RevenueCat and turn it on in Despia

One-time setup: RevenueCat holds the products and the paywall, and Despia compiles the SDK in at build time.

In RevenueCat:

1.  Create a project at app.revenuecat.com (free under a monthly revenue threshold).
    
2.  Add an App Store app with your iOS bundle id, an App Store Connect API key that has App Manager access, and an in-app purchase key.
    
3.  Add a Play Store app with your package name and a Google Play service account JSON.
    
4.  Create entitlements like `premium`, import your products, and map each product to an entitlement.
    
5.  Collect the products into an offering (`default`, with your monthly and annual packages) and lay out the paywall against it in RevenueCat's paywall editor.
    
6.  Copy the iOS and Android public SDK keys.
    

In the Despia Editor, under App, Settings, Integrations, RevenueCat, paste both keys and rebuild. The SDK is baked into the binary, so skipping the rebuild leaves the keys doing nothing: silent purchase failures and empty entitlement arrays.

Install the SDK with `npm install despia-native`, then trigger the paywall from a component:

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  despia(`revenuecat://launchPaywall?external_id=${encodeURIComponent(userId)}&offering=default`)
}
```

Reach for RevenueCat's native paywall before hand-building one in React. It localizes pricing into the user's currency, uses templates designed to convert, and is editable from the RevenueCat dashboard without shipping an update. The [reference](https://setup.despia.com/payments/revenuecat/reference) documents the alternatives if you need them.

## Avoid stale React state after a purchase

Keep one owner for the global callback. Register it in browser code before requesting the customer. If you attach it in a React effect, clean up only your own handler on unmount. Test development remounts and navigation back to the paywall.

Keep the existing import in the React client. In this example `premium` is the entitlement ID, which can differ from the plan’s display name.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Delay the first lookup and switch users. Ignore a late response for the previous React session. If the [customer check](https://setup.despia.com/payments/revenuecat/reference) fails, show a retry state in React. Keep [restoration](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) on a separate button. The SDK may return cached data.

## Verify paid access on the server

Inside your API route, verify the signed-in session and derive the RevenueCat customer from that session. Ignore any account selector supplied by the browser when deciding which user owns this request. Return paid data only after confirming the required grant.

## The honest tradeoff

Without a webhook you give up instant reaction. A cancellation will not sever a live session on the same second or auto-fire a dunning email; you see it at the next check, which is the next request in practice. Reach for a webhook only when a feature genuinely needs real-time state, and layer it on top of this rather than in front of it.

## Ship your React app to the stores

Despia turns your React app into a real iOS and Android binary, native purchases and restores included, from the single codebase you already maintain.

[Read the full RevenueCat setup guide at setup.despia.com](https://setup.despia.com/payments/revenuecat/introduction)