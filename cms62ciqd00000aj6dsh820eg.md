---
title: "Add In-App Purchases to a Lovable Web App"
seoTitle: "Add In-App Purchases to a Lovable Web App"
seoDescription: "Connect a Lovable web app to native in-app purchases with Despia. Keep customer accounts consistent across web subscriptions and mobile billing."
datePublished: 2026-07-29T12:30:55.985Z
cuid: cms62ciqd00000aj6dsh820eg
slug: how-to-get-lovable-in-app-purchases-approved
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/f8c061fb-9001-446e-b7e7-de1d967c1fd5.png
tags: revenuecat, lovable, storekit

---

If Lovable already sells subscriptions on your website, your mobile customers need a way to use the same account after buying through the App Store or Google Play.

## Keep one account across the website and phone

Decide which backend user owns the subscription. Map that account to the RevenueCat customer before the purchase. A person who already has valid access on the website should see it when they sign in on the phone. Check the source of access before offering a second subscription.

## What should I tell Lovable?

> Keep my existing browser checkout for eligible web visitors. In the installed Despia app, route the mobile upgrade action to RevenueCat. Use the signed-in account to load access. Check every upgrade link, including the empty state and Settings. Keep a restore option visible.

These steps target the published web interface in a [Despia build](https://setup.despia.com/platform-support/lovable). A separate Lovable Expo project has a different integration path. Check the store rules before exposing external checkout links for digital products.

## Can Lovable configure the native SDK from a prompt?

The prompt changes your frontend. Connect the iOS and Android products to a RevenueCat offering separately. In Despia, select **App → Settings → Integrations → RevenueCat**, enable it and enter the public SDK key for each platform. Generate a new build. Ask Lovable to use that project’s actual entitlement ID when displaying access.

## Open the native paywall

Connect the Lovable deployment to Despia, configure the store offering and install a build with RevenueCat enabled.

Install `despia-native` with NPM (`npm install despia-native`). Import once in the Lovable client that displays the plan selector. Check the generated diff for a second purchase path.

```javascript
import despia from 'despia-native'
```

In the existing upgrade button handler, call the paywall you configured in RevenueCat.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://launchPaywall')
```

## What if someone already pays on the website?

Check the authenticated customer’s current access before displaying the offer. Have Lovable distinguish an unknown status from a confirmed free account. A slow web subscription check should never flash a second checkout at an existing subscriber. Offer [restoration](https://setup.despia.com/native-features/restore-purchase) to customers who paid through the store.

Use the [RevenueCat configuration steps](https://setup.despia.com/payments/revenuecat/introduction) and the [review checklist](https://blog.despia.com/how-to-get-web-app-in-app-purchases-approved) before you [ship your Lovable app](https://despia.com/).
