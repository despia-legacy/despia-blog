---
title: "Vue In-App Purchases With Despia and RevenueCat"
seoTitle: "Vue In-App Purchases With Despia and RevenueCat"
seoDescription: "Fix stale subscription access after a Vue paywall closes. Use Despia and RevenueCat to refresh customer information across cached mobile views."
datePublished: 2026-07-29T12:48:09.123Z
cuid: cms62ynwt00000age8iiv0avr
slug: how-to-get-vue-in-app-purchases-approved
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1d0e8d54-5222-452a-8045-69ed27ee82fd.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1d0e8d54-5222-452a-8045-69ed27ee82fd.png
tags: vuejs, revenuecat, storekit

---

If your Vue paywall closes and the page still shows the upgrade button, check which component owns the customer information. A cached view can keep showing an old value.

In a [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=how-to-get-vue-in-app-purchases-approved&utm_content=home_1) build, compare the plan shown in two places immediately after dismissing the RevenueCat paywall. If Settings shows Premium while the cached Vue screen still offers an upgrade, start with the state shared by those views.

For a store-connected test of the Vue paywall, [build your Vue app for TestFlight and Google Play](https://blog.despia.com/turn-a-vue-web-app-into-a-mobile-app) with Despia.

## Check the Vue route before changing billing

Purchase a test product, leave the subscription screen and open it again. Compare the account screen and the original view. When only one view shows access, inspect which one reads the latest entitlement.

Vue’s [KeepAlive lifecycle](https://vuejs.org/guide/built-ins/keep-alive.html) can preserve an inactive component. Keep account state in a shared parent or store. Register native result handling once and refresh customer information when the account changes. When a cached view becomes active, render from that shared state.

## What should the reviewer see?

Log out and sign in as a second test customer. Until you know their entitlement, show a loading state. A flash of the previous customer’s premium screen indicates stale state even if the backend eventually denies the request.

## Connect the Vue project

Create the platform products and connect both apps to the same RevenueCat project. In Despia, enable **App → Settings → Integrations → RevenueCat**, add each platform’s public SDK key and install a new build. If you use Vue Router, choose a persistent owner for the billing callback before mounting the route with the upgrade button.

## Open the native paywall

Use your Vue button’s click action. A watcher that runs when the component reactivates can reopen checkout without a tap.

Install `despia-native` with NPM (`npm install despia-native`). Import once in the Vue component that owns the upgrade button. Keep the result listener available if the route changes.

```javascript
import despia from 'despia-native'
```

In the existing upgrade button handler, call the paywall you configured in RevenueCat.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://launchPaywall')
```

## Confirm the account after a restore

Use the [RevenueCat customer command](https://setup.despia.com/payments/revenuecat/reference) after a restore and update the shared Vue state from the response. When the entitlement changes, both views should agree without a manual reload. Keep server-side access checks independent of the client value.

Check [the offering and store setup](https://blog.despia.com/how-to-get-web-app-in-app-purchases-approved) if no products appear. [Test your Vue app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=how-to-get-vue-in-app-purchases-approved&utm_content=home_2) on both platforms.
