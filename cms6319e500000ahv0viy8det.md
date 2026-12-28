---
title: "How to Prepare Web App In-App Purchases for Review"
seoTitle: "How to Prepare Web App In-App Purchases for Review"
seoDescription: "Prepare native in-app purchases for a web app with Despia and RevenueCat. Check store products, customer access and restoration before app review."
datePublished: 2026-07-29T12:50:10.278Z
cuid: cms6319e500000ahv0viy8det
slug: how-to-get-web-app-in-app-purchases-approved
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c5a9e49b-6f2e-4ca7-9269-2895de312795.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c5a9e49b-6f2e-4ca7-9269-2895de312795.png
tags: webview, revenuecat, storekit

---

If you’re turning a web app into a paid mobile app, start by identifying what people buy and where they use it. That determines which checkout you should build.

If you choose a [Despia mobile build](https://despia.com/), trace a single purchase from the product identifier to the account that receives access. A product, a RevenueCat package and an entitlement can have three different names. Write down each one before testing the upgrade button.

Start with the app identifiers in the [Despia publishing guide for iOS and Android](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) so each store product belongs to the intended app.

## Does my existing checkout work?

Digital features and subscriptions used inside the app generally require the store’s billing system unless an exception or applicable program allows another route. Physical goods and real-world services follow different rules. Check [Apple’s purchasing rules](https://developer.apple.com/app-store/review/guidelines/) and [Google Play’s payments policy](https://support.google.com/googleplay/android-developer/answer/9858738) for the storefront and product involved.

## Connect the stores to RevenueCat

1. Set up the iOS and Android products in the respective store consoles. Record the identifiers exactly.
2. In RevenueCat, connect the correct apps and store credentials. Import the products, attach them to an entitlement and place them in packages in the offering your paywall uses.
3. Configure the native [Despia RevenueCat integration](https://setup.despia.com/payments/revenuecat/introduction) for each platform. Install a new build when you change native configuration. A JavaScript deployment alone cannot supply missing native settings.
4. Confirm the tester can see the localized price and terms before paying. For subscriptions, explain the billing period, renewal and how to manage the purchase.

## Which keys go into Despia?

In RevenueCat, use **Project settings → Apps → + New** for each store. For Apple, check the bundle ID and supply the App Store Connect API key and in-app purchase key required by the integration. For Google Play, check the package name. Use a service account dedicated to purchase verification. Keep your publishing credentials separate.

From **Project settings → API keys**, copy the public SDK key for each platform. In Despia, open **App → Settings → Integrations → RevenueCat**. Enable RevenueCat, put each platform’s key in its corresponding field and rebuild. Never put private store keys in your web bundle.

If the store returns a product in testing but your offering is empty, check the project selected by the public SDK key. Matching product names can disguise a mix-up between a staging project and a production one.

## Check what the customer owns

Install `npm install despia-native` and import the SDK once. Register this client callback before requesting customer information. Replace `premium` with the entitlement identifier in your project.

```javascript
import despia from 'despia-native'
```

```javascript
window.onRevenueCatCustomer = customer => {
  if (customer.ok) console.log(customer.entitlements.active.includes('premium'))
}
```

In the existing account refresh action, after the intended customer is identified, request the current status.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://customer')
```

This diagnostic prints a boolean. The SDK can return cached customer information. Verify protected backend actions independently. After checkout or [restoration](https://setup.despia.com/native-features/restore-purchase), refresh the customer and confirm that the entitlement belongs to the same signed-in account.

## Show an offering and inspect the result

Make sure the offering contains the correct packages for each store. Compare the product identifiers in the store, in RevenueCat and inside the offering. A correctly configured iOS product doesn’t establish that the Android base plan is available to your test account.

Before opening the paywall, register the documented result callback alongside the customer callback above. This small diagnostic avoids logging purchase details.

```javascript
window.onRevenueCatResult = outcome => {
  if (outcome.cancelled) return
  console.log(outcome.ok)
}
```

In the upgrade button, use the existing SDK import to request the configured paywall.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://launchPaywall')
```

Wait for the result before sending another billing command. When a purchase or restore completes, ask for customer information again. An active entitlement can outlast a page reload. A successful command by itself tells you nothing about which features this customer owns.

## Where should an existing subscriber go?

Make the recovery path visible before asking someone to pay again. If you’ve configured RevenueCat Customer Center for your project, open it from the account screen with this action.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://center')
```

Check the restore behavior in your actual configuration. After recovery, verify access both in the interface and at the protected endpoint. An account that can open the premium screen but receives a denial from the backend still has an unresolved identity problem.

## Which integration needs attention?

| Observed result | Inspect first |
| --- | --- |
| No product on either platform | Offering, current project and selected keys |
| Product appears only on one phone | Platform product mapping, availability and test account |
| Purchase succeeds but access does not change | Customer identity, entitlement ID and refresh timing |
| Access appears on another account | Logout sequence and backend authorization |

The [React](https://blog.despia.com/how-to-get-react-in-app-purchases-approved), [Vue](https://blog.despia.com/how-to-get-vue-in-app-purchases-approved), [Lovable](https://blog.despia.com/how-to-get-lovable-in-app-purchases-approved) and [Base44](https://blog.despia.com/how-to-get-base44-in-app-purchases-approved) guides cover where that state belongs in each project.

## Give the reviewer a working path

Start signed out, use the supplied review account, locate the paywall, cancel once and reopen it. Check that a successful sandbox purchase unlocks the product, then verify recovery on another install. Give App Review the exact route and explain any account state needed to see it. No integration guarantees approval.

Follow the [Despia purchase reference](https://setup.despia.com/payments/revenuecat/reference) and [build your mobile app with Despia](https://despia.com/).
