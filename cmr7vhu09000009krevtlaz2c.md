---
title: "RevenueCat on Base44: Why It Fails and the Fix"
seoTitle: "RevenueCat on Base44: Why It Fails and the Fix"
seoDescription: "RevenueCat cannot reach StoreKit inside a Base44 WebView, so the paywall fails. Here is why, and how Despia bridges Base44 to native billing."
datePublished: 2026-07-05T14:14:56.575Z
cuid: cmr7vhu09000009krevtlaz2c
slug: revenuecat-on-base44-why-it-fails-and-the-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/06bf0c46-79bc-4f5b-a5e1-ee6d89da91a0.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/06bf0c46-79bc-4f5b-a5e1-ee6d89da91a0.png
tags: webview, appstore, googleplay, revenuecat, base44, storekit, android-billing

---

If a RevenueCat paywall fails to open in your Base44 mobile app, check the installed runtime first. In [this RevenueCat community question](https://community.revenuecat.com/sdks-51/i-cannot-add-revenuecat-on-base44-as-a-subscription-paywall-please-help-7701), a builder ran into problems adding a third-party subscription integration. Here’s what to verify before changing your products.

For the [Despia route](https://despia.com/), install the version that contains the RevenueCat integration. Sign into the same Base44 account that selected the plan and open the paywall from that screen. If a paywall appears but contains no plans, check the offering before changing the bridge.

Compare your product setup with the identifiers you used to [register the Base44 app in both stores](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## Why RevenueCat cannot see the App Store from a Base44 app

[Base44’s store documentation](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores) distinguishes its iOS purchase integration from third-party SDKs. You can sell through Apple In-App Purchase in a Base44 build, but Base44 doesn’t support adding the RevenueCat plugin to that binary.

If your plan depends on RevenueCat, check which app was installed before debugging product identifiers. A web deployment cannot add a missing native SDK.

For the approach below, use the Despia build on the phone and configure the RevenueCat keys for the correct platforms.

## RevenueCat's own answer already described the solution

Read the staff reply closely and it says the thing that works: use a web-to-native wrapper that supports RevenueCat through a native bridge, and your Base44 app URL can still be used. In other words, keep the app you built, but run it inside a native runtime that has the RevenueCat SDK compiled in and exposed to your web code.

The other suggestion in the thread was to rebuild the app in a different no-code builder that RevenueCat supports out of the box. That works too, but it means starting over. You throw away the Base44 project and rebuild the whole thing somewhere else just to get a paywall. If you like what you built in Base44, that is a heavy price for one feature.

Despia is the first option. Your Base44 app stays the source of truth, and the native billing layer comes from the runtime.

## How Despia closes the gap

Despia takes the web app you already have, the Base44 URL included, and ships it as a real native binary for iOS and Android. The web code runs in the platform WebView, but the binary also contains the native RevenueCat SDK, and Despia exposes it to your web layer through a single JavaScript function. You do not write Swift, you do not manage an Xcode project, and you do not maintain a second app. One codebase, still Base44, now with native StoreKit and Google Play billing underneath it.

Concretely, once RevenueCat is enabled on your Despia build, these calls work from your existing Base44 JavaScript:

```javascript
import despia from 'despia-native'

// Only call native schemes when running inside the Despia runtime.
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

function openPaywall(userId) {
  if (isDespia) {
    despia(`revenuecat://launchPaywall?external_id=${userId}&offering=default`)
  } else {
    // Web visitors get a RevenueCat Web Purchase Link instead.
    window.location.href = `https://pay.rev.cat/<your_token>/${encodeURIComponent(userId)}`
  }
}
```

After configuring the correct user, check customer state in the client module that imports Despia. Register the callback once before making a request.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Replace `premium` with the entitlement identifier. Refresh after purchases and account changes. Customer information can be cached. Verify protected access on the server. See the [current API](https://setup.despia.com/payments/revenuecat/reference).

## What the setup actually looks like

The RevenueCat side is the standard setup, nothing Base44-specific. The Despia side is two fields and a rebuild.

1.  Create your app in RevenueCat, add the iOS and Android apps, and upload the App Store Connect and Google Play credentials so RevenueCat can validate receipts.
    
2.  Create your entitlements (for example `premium`), import your products, and group them into offerings that drive the paywall.
    
3.  Copy the iOS and Android Public SDK Keys from RevenueCat.
    
4.  In the Despia Editor, open App > Settings > Integrations > RevenueCat and paste both keys.
    
5.  Rebuild the app.
    

The [full RevenueCat setup for Despia is in the docs](https://setup.despia.com/payments/revenuecat/introduction), including entitlement checks, the Customer Center, webhooks, and the web fallback.

## The one step that silently breaks

The RevenueCat SDK is compiled into the binary, so saving the keys is not enough on its own. If you paste the keys and skip the rebuild, the app still runs the old binary with no RevenueCat inside it. Purchases fail quietly and entitlement checks come back empty, which looks exactly like a broken integration. It is not. Trigger a fresh build after adding the keys and the schemes start working in production. This is the single most common reason a correctly configured Despia paywall appears dead.

## Get your Base44 app on the stores with working payments

Keep the Base44 app you already built. Despia ships it to the App Store and Google Play as a native binary, gives it the native RevenueCat SDK and 50+ other device features through one JavaScript call, and updates the web layer over the air without a resubmission.

[Read the RevenueCat setup in the docs](https://setup.despia.com/payments/revenuecat/introduction) or [start building at despia.com](https://despia.com/).
