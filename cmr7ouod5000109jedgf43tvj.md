---
title: "Lovable In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Lovable In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Use RevenueCat with Despia in a Lovable mobile app. Learn how to verify access in a Supabase Edge Function without relying on a webhook for each request."
datePublished: 2026-07-05T11:08:58.461Z
cuid: cmr7ouod5000109jedgf43tvj
slug: lovable-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/0b250ba3-b3e0-44b5-b6a1-d801f955ec9f.png
tags: mobile-app, revenuecat, lovable

---

If you built your app with Lovable, a premium badge and a protected Supabase function have different jobs. Despia can read RevenueCat customer state for the badge. Your Edge Function still needs to verify the user before spending credits.

## Why the webhook handler is optional

Ask Lovable when the check runs. A check tied to opening the app cannot send a cancellation email while the customer stays away. Use a server event for that task.

## Set up the paywall in RevenueCat and enable it in Despia

The products and the paywall are configured once in RevenueCat, and Despia activates the integration on a build. None of it needs the RevenueCat file Lovable may have scaffolded for Capacitor.

Inside RevenueCat at app.revenuecat.com:

1.  Start a project. The free tier runs up to a monthly revenue threshold, so setup never gates your first release.
    
2.  Register an App Store app in Project settings, Apps, with your iOS bundle id, an App Store Connect API key that has App Manager rights, and an in-app purchase key, so RevenueCat can validate receipts.
    
3.  Register a Play Store app alongside it, using your package name (identical to the bundle id) and your Google Play service account JSON.
    
4.  Define entitlements such as `premium` under Entitlements, import your App Store and Play products, and attach each to the entitlement it grants.
    
5.  Bundle those products into an offering, for instance a `default` offering with monthly and annual packages, and build the paywall on top of it in RevenueCat's paywall editor.
    
6.  Grab the iOS and Android public SDK keys from Project settings, API keys.
    

Back in the Despia Editor, go to App, Settings, Integrations, RevenueCat, and paste both keys. Run a new build after saving. Because the SDK is compiled in, an over-the-air update will not activate it, and saved keys without a rebuild leave purchases failing silently and entitlement lookups empty.

After the build, add the SDK with `npm install despia-native` and open the paywall from your React code:

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  despia(`revenuecat://launchPaywall?external_id=${encodeURIComponent(userId)}&offering=default`)
}
```

Stick with RevenueCat's native paywall instead of building one in Lovable. The native paywalls handle localized pricing and currency automatically, come as templates built to convert, and update from the RevenueCat dashboard without a rebuild. For other setups, see the [reference](https://setup.despia.com/payments/revenuecat/reference).

## Connect Lovable’s paywall to the signed-in account

Check the generated client code for multiple assignments to the customer callback. Use the same account identity for the paywall and the subsequent read. Test with two accounts on one phone, clearing the old UI state as soon as the first account signs out.

In Lovable, compare `premium` with the actual entitlement ID configured in RevenueCat. Add the check where the generated client already imports Despia.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Ask Lovable to trace which client value selects the plan screen and which backend check allows access. Ask the builder to distinguish a failed [customer request](https://setup.despia.com/payments/revenuecat/reference) from an inactive plan. A retry should never launch [Restore Purchases](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). The SDK may return cached data.

## Verify paid access on the server

If Lovable uses a Supabase Edge Function, validate the caller there. Map the verified user to the RevenueCat identity and check the required entitlement before spending credits. Store provider secrets only on the server.

## What you give up

Without a webhook you lose the real-time push: a cancellation will not proactively end a live session or fire a lapse email on the same second. You catch it on the next check, which is normally the user's next request. Add a webhook later if a feature truly needs instant reaction. It belongs on top of this setup, not before it.

## Ship your Lovable app natively

Despia runs your Lovable app as a real iOS and Android binary, with native purchases and restores through one JavaScript call, and no second native project to maintain.

[Read the full RevenueCat setup guide at setup.despia.com](https://setup.despia.com/payments/revenuecat/introduction)