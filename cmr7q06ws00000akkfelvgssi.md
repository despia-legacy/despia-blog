---
title: "Vue.js In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Vue.js In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Use RevenueCat with Despia in a Vue.js mobile app. Learn how to retain customer state across Vue routes without relying on a webhook for each request."
datePublished: 2026-07-05T11:41:15.397Z
cuid: cmr7q06ws00000akkfelvgssi
slug: vue-js-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/24c83bf5-ca70-4c6f-b7e7-275b6007555f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/24c83bf5-ca70-4c6f-b7e7-275b6007555f.png
tags: vuejs, webview, vue, revenuecat

---

If your Vue mobile app shows a paywall again after a route change, check where you keep your subscription state. Despia can request the RevenueCat customer from the installed app so Vue can refresh the account view on demand.

To check paid access after reopening the app, [install the Vue project on iPhone and Android through Despia](https://blog.despia.com/turn-a-vue-web-app-into-a-mobile-app).

## Does Vue keep an old subscriber in memory?

Test a cached view by signing out, switching accounts and reopening the same route. If the previous customer’s badge appears before the new lookup finishes, reset the reactive account state as soon as the session changes.

Connect the offering and keys using the [Despia billing setup](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check). Import the NPM SDK in the Vue client before running the lookup.

## Keep Vue purchase state current across routes

Register the callback in client code that survives route changes. Write the result to your existing reactive account state instead of logging it. Clear the displayed grant when the account changes. Test by leaving the payment route while the request is pending.

## Give the plan label a home outside the cached route

Run `npm install despia-native`. Put the following in a client-only module called `plan.js`. Import it once the RevenueCat identity for the current account is established. Both views can read the same ref.

```javascript
import { ref } from 'vue'
import despia from 'despia-native'

export const planLabel = ref('Check your plan')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  window.onRevenueCatCustomer = customer => {
    const ids = customer?.entitlements?.active
    if (!customer?.ok || !Array.isArray(ids)) {
      planLabel.value = 'Plan unavailable. Try again.'
      return
    }
    planLabel.value = ids.includes('premium') ? 'Premium' : 'Free'
  }
  despia('revenuecat://customer')
}
```

Import `{ planLabel }` from `./plan.js` in the account component’s `<script setup>`. Place `<p role="status">{{ planLabel }}</p>` in its mobile template. In JavaScript you write to `planLabel.value`. The template unwraps the ref.

Here’s a partial example for a customer whose plan is no longer active.

```json
{"ok":true,"entitlements":{"active":[],"all":["premium"]}}
```

The label should read **Free** even though `premium` still appears under `all`. Replace that example ID with your own. A module import runs once, so request the customer again after purchase or restore. On logout, clear the label and finish outstanding requests before binding the next account. The sample assumes one signed-in account at a time.

Switch accounts with a cached Vue route open. Ensure the prior customer’s plan disappears from that route. Keep [customer information](https://setup.despia.com/payments/revenuecat/reference) separate from route state. Let users retry a failed check without triggering [a restore](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). The SDK may return cached data.

## Verify paid access on the server

On your Vue app’s backend, authenticate each protected request and map that account to the RevenueCat customer. Hiding a component with `v-if` only changes what the page renders. Check the response from the protected endpoint after signing out.

In a Vue project using KeepAlive, switch from a paid account to a free one while the billing view is inactive. Return to the cached page and watch the first frame. It should show pending access until the new account is known. Compare this with a hard refresh to distinguish cached state from a backend grant.

## What happens while the app is closed?

Test a renewal while the Vue view is inactive. Decide when to refresh the store and which background tasks need a separate event feed.

Check the route again after disabling the network in your [Despia test app](https://despia.com/). A timeout should give the new user a retry option.
