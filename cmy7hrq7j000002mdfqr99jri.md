---
title: "Restore RevenueCat Purchases in a Codex Mobile App"
seoTitle: "Restore RevenueCat Purchases in a Codex Mobile App"
seoDescription: "Add Restore Purchases to a Codex mobile app with Despia and RevenueCat. Open Customer Center and check paid access after a reinstall on iOS and Android."
datePublished: 2026-12-28T16:28:39.887Z
cuid: cmy7hrq7j000002mdfqr99jri
slug: codex-revenuecat-restore-purchases-customer-center
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/419d43bd-9444-4452-821b-4be225b074b1.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/419d43bd-9444-4452-821b-4be225b074b1.png
tags: javascript, mobile-development, codex

---

Someone reinstalls the mobile app you built with Codex. They paid last month, but the account screen is showing Upgrade again. How do you let them recover the purchase without sending them through checkout a second time?

With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=codex-revenuecat-restore-purchases-customer-center&utm_content=home_1) you can put a **Manage or restore purchases** button beside the current plan. It opens RevenueCat Customer Center. When the customer returns, your app can check what the store account actually has access to.

We’ll keep two pieces of information visible. One tells the customer what happened during the restore. The other shows whether Premium is active.

## What needs to be in the installed app?

If your project only runs on the web, [take the Codex project through Despia setup, TestFlight and Google Play testing](https://blog.despia.com/codex-web-app-ios-android). Before building, check three things.

- **Store products.** In RevenueCat, connect the correct App Store and Google Play apps, import your products and attach the relevant ones to the entitlement that unlocks your paid features. The example uses `premium`.
- **Customer Center.** Configure the available restore and subscription-management options in RevenueCat. Check the [Despia Customer Center events](https://setup.despia.com/payments/revenuecat/reference) against the actions you plan to offer.
- **Native build.** Enable RevenueCat under **App → Settings → Integrations → RevenueCat** in Despia. Enter the matching public SDK keys and [create fresh builds](https://setup.despia.com/payments/revenuecat/introduction) for your test accounts.

After sign-in, [resolve the RevenueCat customer](https://setup.despia.com/best-practices/backend/revenuecat/user-session) before rendering this screen. Check your RevenueCat restore behavior and account transfer policy before testing across accounts. Use a single test customer throughout the first run.

## Give Codex a test it can actually run

> Read https://setup.despia.com/payments/revenuecat/reference. Find the account settings view and the existing customer state listener. Add Customer Center beside the plan label. Write tests for restoreCompleted followed by an empty active list, restoreFailed, manageSubscriptionsOpened and dismissed. No test may invoke a real store transaction. Opening management must never change access by itself.

If you use [Despia Docs MCP](https://setup.despia.com/mcp-server), Codex can also look up the event table while working.

## Put the recovery button on the account screen

Run `npm install despia-native` in your web app. Place this markup outside the locked portion of the product. A returning customer should be able to reach it even when the plan currently reads Free.

```html
<section id="purchases" hidden>
  <h2>Subscription</h2>
  <p id="access" role="status">Checking your plan…</p>
  <button type="button" id="manage">Manage or restore purchases</button>
  <button type="button" id="check-plan">Check plan again</button>
  <p id="activity" role="status"></p>
</section>
```

In a client module loaded once after the section, register both callbacks before the first read. If your paywall already listens for customer updates, put the label update in that listener so you don’t replace it.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const section = document.querySelector('#purchases')
if (isDespia && section) {
  section.hidden = false
  const access = section.querySelector('#access')
  const activity = section.querySelector('#activity')

  window.onRevenueCatCustomer = customer => {
    const ids = customer?.entitlements?.active
    if (!customer?.ok || !Array.isArray(ids)) {
      access.textContent = 'Could not confirm your plan. Try again.'
      return
    }
    access.textContent = ids.includes('premium')
      ? 'Premium active'
      : 'No active Premium entitlement found'
  }

  window.onRevenueCatCenter = result => {
    if (result.event === 'restoreStarted') {
      activity.textContent = 'Restoring purchases…'
    }
    if (result.event === 'restoreFailed') {
      activity.textContent = 'Restore failed. Check your store account and retry.'
    }
    if (result.event === 'manageSubscriptionsOpened') {
      activity.textContent = 'Check your plan again when you return.'
    }
    if (result.event === 'restoreCompleted') {
      activity.textContent = 'Restore finished.'
    }
    if (result.event === 'restoreCompleted' || result.event === 'dismissed') {
      access.textContent = 'Checking your plan…'
      despia('revenuecat://customer')
    }
  }

  section.querySelector('#manage').onclick = () => {
    activity.textContent = ''
    despia('revenuecat://center')
  }
  section.querySelector('#check-plan').onclick = () => {
    access.textContent = 'Checking your plan…'
    despia('revenuecat://customer')
  }
  despia('revenuecat://customer')
}
```

## Can restore succeed with no active subscription?

Yes. These two abbreviated example objects arrive through different callbacks. The first describes a completed operation. The second describes the customer.

```json
{
  "centerEvent": {"event":"restoreCompleted","activeEntitlements":[]},
  "customerRead": {"ok":true,"entitlements":{"active":[]}}
}
```

The outer names are labels for your Codex test fixture. Pass `fixture.centerEvent` to `window.onRevenueCatCenter` and `fixture.customerRead` to `window.onRevenueCatCustomer`. The page should display **Restore finished** and **No active Premium entitlement found** together.

Now set the second object’s active array to `["premium"]`. The label should change to **Premium active**. A missing field or failed response should offer a retry. Neither proves that a subscription expired.

## Reproduce the customer’s reinstall

1. Use a store test account with an active sandbox subscription. Record the app account and entitlement you expect. Confirm access before reinstalling.
2. Install again on the same platform. Sign in to the same app account and check which store account is active. If access already appears, leave it intact.
3. Open Customer Center and choose restore. Check both labels. Then reopen Customer Center and dismiss it without changing anything.
4. Ask Codex to verify that the recovery button never calls a purchase command. Opening the store management screen doesn’t prove that anyone canceled.

The native customer read can use cached information. For paid server operations and changes while the app is closed, use [backend entitlement updates](https://setup.despia.com/best-practices/backend/revenuecat/webhooks). If the expected plan is still missing, compare the customer ID and product mapping before suggesting another purchase.
