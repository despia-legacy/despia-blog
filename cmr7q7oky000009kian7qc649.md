---
title: "RevenueCat Without Webhooks for Mobile App Access Checks"
seoTitle: "RevenueCat Without Webhooks for Mobile App Access Checks"
seoDescription: "Use RevenueCat without webhooks for on-demand access checks in a Despia app. Learn when to refresh customer state and when to process events."
datePublished: 2026-07-05T11:47:04.901Z
cuid: cmr7q7oky000009kian7qc649
slug: revenuecat-without-webhooks-restore-and-a-server-check
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/52aa8780-23da-44c2-88e2-ed02a0a7bf09.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/52aa8780-23da-44c2-88e2-ed02a0a7bf09.png
tags: webview, revenuecat, hybridapp, webnative

---

Can you use RevenueCat in a Despia mobile app without webhooks? Yes, if access is checked on demand. Refresh the interface from customer state and check protected operations on the server. A user-initiated purchase restore is a separate action.

For test purchases on both devices, [build your web app for TestFlight and Google Play](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) with Despia.

## Which subscription tasks need a webhook?

| Decision | Where to check |
| --- | --- |
| Show a paid feature on the next screen | Request the current RevenueCat customer and handle loading and errors. |
| Spend a credit or return protected data | Authenticate the caller and verify the grant on the server. |
| Start work when a plan expires even if the app stays closed | Use events or a backend reconciliation process. |
| Restore a purchase after reinstalling | Offer a user-initiated restore and refresh the customer. |

A customer who turns off renewal can still have access until the end of the paid term. Check the active entitlement before removing access. Read [RevenueCat’s event definitions](https://www.revenuecat.com/docs/integrations/webhooks/event-types-and-fields) for cancellation, refund and expiration cases.

## How to connect the native paywall

In RevenueCat, connect each store, import your products and attach them to the entitlement that unlocks the feature. Create an offering with the relevant packages and configure a paywall. In Despia, enable RevenueCat, add the platform-specific public SDK keys and install a new build. Follow the [RevenueCat setup guide](https://setup.despia.com/payments/revenuecat/introduction) for each platform.

Install `despia-native` with NPM. Import it once in your client module.

```javascript
import despia from 'despia-native'
```

For a signed-in app, use the stable `userId` that maps to the customer in your backend. Replace `default` with your offering ID. Call the following from the existing Upgrade click handler.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  despia(`revenuecat://launchPaywall?external_id=${encodeURIComponent(userId)}&offering=default`)
}
```

## Read the customer after the app knows who is signed in

Establish the correct RevenueCat identity before the first read, including after switching accounts. Register the callback before the lookup. The example logs whether `premium` is active. In a production interface, show a retry on lookup failure and keep that state separate from a confirmed free account.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Test a renewal while the client is away, then check what the server sees before the next app launch. A cached [customer response](https://setup.despia.com/payments/revenuecat/reference) is useful for the interface. Keep a separate [restore option](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) and allow a retry if access is unknown.

## Verify paid access on the server

On your server, resolve the RevenueCat customer from the authenticated account. Check active grants before serving each paid operation. A provider outage needs a retry path. For background account updates, follow [Despia’s webhook guide](https://setup.despia.com/best-practices/backend/revenuecat/webhooks).

## What should I test in my framework?

Test a [WebView document reload](https://blog.despia.com/webview-in-app-purchases-without-webhooks-revenuecat), a [React component remount](https://blog.despia.com/react-in-app-purchases-without-webhooks-revenuecat) or a [cached Vue screen](https://blog.despia.com/vue-js-in-app-purchases-without-webhooks-revenuecat). [Build your mobile app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=revenuecat-without-webhooks-restore-and-a-server-check&utm_content=home_1) and check the same paid account after a restart.

If the payment succeeds but the paid screen remains locked, [compare the RevenueCat entitlement with the access check](https://blog.despia.com/revenuecat-purchase-not-confirming-cause-and-fix) before asking anyone to pay again.