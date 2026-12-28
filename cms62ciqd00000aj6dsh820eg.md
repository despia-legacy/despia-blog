---
title: "Add In-App Purchases to a Lovable Web App"
seoTitle: "Add In-App Purchases to a Lovable Web App"
seoDescription: "Connect a Lovable web app to native in-app purchases with Despia. Keep customer accounts consistent across web subscriptions and mobile billing."
datePublished: 2026-07-29T12:30:55.985Z
cuid: cms62ciqd00000aj6dsh820eg
slug: how-to-get-lovable-in-app-purchases-approved
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6a9dbe0b-9c4d-4c14-84e6-ec897af9f907.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6a9dbe0b-9c4d-4c14-84e6-ec897af9f907.png
tags: revenuecat, lovable, storekit

---

If Lovable already sells subscriptions on your website, your mobile customers need a way to use the same account after buying through the App Store or Google Play.

With [Despia](https://despia.com/), keep your existing Lovable site and connect its signed-in customers to RevenueCat in the mobile build. Start by choosing one test customer. A purchase should unlock the same account after sign-out and sign-in, even if the upgrade buttons differ between web and mobile.

The [Lovable guide to building and publishing both mobile apps](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) covers the store setup you need before trying checkout.

## Keep one account across the website and phone

Decide which backend user owns the subscription. Map that account to the RevenueCat customer before the purchase. A person who already has valid access on the website should see it when they sign in on the phone. Check the source of access before offering a second subscription.

## Which screen will App Review see?

Publish the Lovable changes to the URL your installed app uses. Start with a fresh review account and open the upgrade screen from each location below. A preview link can show a newer paywall than the one in the submitted build.

| Entry point | What to verify in the installed app |
| --- | --- |
| First-run upgrade | The reviewer can see the store offer, price, billing period and working terms and privacy links before buying. |
| Locked feature | Cancel the paywall. The feature stays locked and the user can get back to the previous screen. |
| Account settings | Sign in as an existing web subscriber. Access should agree with the website before you offer another plan. |
| Reinstall after a store purchase | Use [Restore Purchases](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) and check the entitlement before unlocking the feature. |

In review notes, give the exact tap sequence from sign-in to the paywall. If a subscriber account hides it, provide a working account without a subscription so the reviewer can reach it.

## What should I tell Lovable?

> Read https://setup.despia.com/payments/revenuecat/reference first. Compare the customer ID used for opening the paywall with the one used to refresh access. Keep my existing browser checkout for eligible web visitors. In the installed Despia app, route the mobile upgrade action to RevenueCat. Use the signed-in account to load access. Check every upgrade link, including the empty state and Settings. Keep a restore option visible.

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
