---
title: "Build an iOS App With Apple Login, Purchases and Push"
seoTitle: "Build an iOS App With Apple Login, Purchases and Push"
seoDescription: "Follow an iOS app build with Despia covering Apple sign-in, in-app purchases and push notifications. Check the current setup links before you start."
datePublished: 2025-09-10T20:03:38.008Z
cuid: cmfeeqefr000202jjbnruaycl
slug: building-a-complete-ios-app-with-apple-sign-in-in-app-purchases-and-push-notifications-in-under-2-hours
cover: https://cdn.hashnode.com/res/hashnode/image/stock/unsplash/G3q7mxXkP-M/upload/cb2752dc78dd4e138dbca9ddc39940a4.jpeg
tags: native, lovable, despia

---

If you’re building an iPhone app with Lovable, Supabase and [Despia](https://despia.com/), the moment of truth comes after a customer buys a plan and opens the app again. Does Apple login bring them back to the correct account? Is their paid access still there? Will a notification open the right screen?

Here’s how to connect those three parts of the app. The original workshop is below. Use the current setup links in each section for today’s configuration.

%[https://www.youtube.com/watch?v=lvtdUK7ucFo&t=4210s] 

## Start with one customer and one test record

Publish the Lovable site and enter its HTTPS address in Despia under **Dynamic App Store Source**. Create a test customer and save a record with an unmistakable name. Use a second test account with no records. Keep private keys, service-role credentials and push API secrets in the backend.

Make a short identity map before integrating the stores.

| System | Value to verify |
| --- | --- |
| Supabase | The authenticated user ID that owns the record |
| RevenueCat | The app user ID associated with that customer |
| OneSignal | The external ID signed by your backend for the same account |

These identifiers can use the same stable application ID where appropriate. The device subscription ID is a separate value. Neither an email address nor a device identifier is sufficient proof that the current person owns the account.

## 1. Sign in with Apple

For a project where you administer Supabase, keep your existing web Services ID, configure the iOS bundle ID for native credentials and keep nonce verification enabled. Enable the Apple capability on the matching identifier and include it in the signed iOS build.

If you’re using Lovable Cloud, check [which Apple login configuration your project supports](https://setup.despia.com/native-features/oauth/apple) first. The [Lovable sign-in walkthrough](https://blog.despia.com/lovable-apple-login-native-sign-in) includes a complete button handler.

Sign out after saving your record. Return with Apple, including a test with Hide My Email. Confirm the same record appears. Resolve any duplicate user before connecting a purchase to that identity.

## 2. Add the native subscription

Create the subscription in App Store Connect. In RevenueCat, associate that product with an entitlement, add its package to an offering and configure the paywall. [Connect RevenueCat to Despia](https://setup.despia.com/payments/revenuecat/introduction) and install the updated build.

Run `npm install despia-native` in your web project. For a small account panel, mount these controls in the signed-in client view.

```html
<button id="plans" type="button" hidden>See plans</button>
<button id="check" type="button" hidden>Refresh membership</button>
<output id="membership" aria-live="polite"></output>
```

Run this module after the controls mount and the billing customer is identified. If the app already owns the customer callback, update that listener instead of replacing it.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const plans = document.querySelector('#plans')
const check = document.querySelector('#check')
const membership = document.querySelector('#membership')

if (isDespia) {
  check.hidden = false
  window.onRevenueCatCustomer = customer => {
    const ids = customer?.entitlements?.active
    if (!customer?.ok || !Array.isArray(ids)) {
      membership.textContent = 'Plan unavailable. Refresh to retry.'
      plans.hidden = true
      return
    }
    const paid = ids.includes('premium')
    plans.hidden = paid
    membership.textContent = paid ? 'Premium active' : 'Free plan'
  }
  plans.onclick = () => { if (isDespia) despia('revenuecat://launchPaywall') }
  check.onclick = () => { if (isDespia) despia('revenuecat://customer') }
  despia('revenuecat://customer')
}
```

Here is a partial response for a test subscriber.

```json
{"ok":true,"entitlements":{"active":["premium"]}}
```

The panel hides **See plans** because `customer.entitlements.active` includes your example entitlement. Use the ID configured in your project. Check it again after a purchase or restore. The manual refresh helps you test the screen while you connect the [purchase callbacks](https://setup.despia.com/payments/revenuecat/reference). Verify each premium server action independently on your backend.

## 3. Deliver a notification to the right account

Configure the iOS push credentials and matching OneSignal app through [the Despia push setup](https://setup.despia.com/native-features/onesignal/introduction). Install the build with the required capabilities. Grant permission on the test phone and send a harmless message to its test subscription.

For account targeting, use [OneSignal’s signed identity flow in Despia](https://setup.despia.com/native-features/onesignal/reference). The backend should derive the external ID from the signed-in session and issue the token. Bind it after sign-in and clear the binding on logout. A submitted login event alone doesn’t establish successful delivery.

Send a second message to the customer identity. Open it after signing out. A protected route should ask for the right session before displaying private records. Keep payment confirmation independent of notification delivery.

## Release test

1. Install through [TestFlight](https://setup.despia.com/deployment/apple-ios/automatic) and purchase using the appropriate test environment.
2. Close the app and sign back in. Check the saved record and plan together.
3. Use the second account. Confirm it sees neither the original record nor premium access. Verify a notification meant for the previous user doesn’t reach this installation.
4. Restore with the original customer and confirm the result against your backend. Give App Review a route to the plan screen and restore control.
