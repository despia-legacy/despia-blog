---
title: "React Web App In-App Purchases Without React Native"
seoTitle: "React Web App In-App Purchases Without React Native"
seoDescription: "Use Despia to present a RevenueCat paywall from React DOM. Check that checkout opens once, cancellation works and paid access survives a refresh."
datePublished: 2026-07-29T12:46:01.182Z
cuid: cms62vx6i00000bi711zmf7mg
slug: how-to-get-react-in-app-purchases-approved
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c03ab70e-7585-461e-91bf-4cb4a74d8aeb.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c03ab70e-7585-461e-91bf-4cb4a74d8aeb.png
tags: reactjs, revenuecat, storekit

---

If you’ve built your app with React DOM, you can keep that interface and use Despia to present a RevenueCat paywall in the installed iOS and Android apps.

Use the [React publishing guide](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app) to set up the iPhone and Android builds you’ll use for purchase testing.

## Why does the purchase screen open twice?

Check whether the request runs inside an effect that observes a selected plan. [React Strict Mode](https://react.dev/reference/react/StrictMode) repeats effect setup in development to expose lifecycle problems. A real route remount can also rerun setup. Keep interactive checkout inside the event that selected the plan.

## Separate the checkout and access checks

Have one stable parent listen for the result. Keep the current customer and entitlement together. If the signed-in account changes while a request is pending, don’t apply the old customer’s result to the new account.

Test three paths in order. Close the paywall without paying, complete a sandbox purchase, then refresh the page. Access should survive the refresh when the account still owns it, and cancellation should leave the free path open.

## Prepare a test build before touching React state

Map the store products to an entitlement and attach the packages to your RevenueCat offering. Enable RevenueCat under **App → Settings → Integrations** in Despia, enter the iOS and Android public SDK keys and generate a new build. Test with one store account before comparing the React state across devices.

## Open the native paywall

Use your existing React DOM button. If the button sits inside a form, give it `type="button"` so a form submission doesn’t interrupt the native interaction.

Install `despia-native` with NPM (`npm install despia-native`). Import once in the React component with the click handler. Keep the checkout call out of render.

```javascript
import despia from 'despia-native'
```

In the existing upgrade button handler, call the paywall you configured in RevenueCat.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('revenuecat://launchPaywall')
```

## What if checkout succeeds and React still shows the free plan?

Register `window.onRevenueCatResult` before the tap. A cancelled purchase should leave the free path usable. After a completed purchase, reload customer information and compare the active entitlement to the one your product grants. Update the account state once. Never authorize protected server data from a React flag.

The [customer and restore examples](https://blog.despia.com/how-to-get-web-app-in-app-purchases-approved) use the [Despia billing SDK](https://setup.despia.com/payments/revenuecat/reference). [Connect your React app](https://despia.com/) to test with a store sandbox account.
