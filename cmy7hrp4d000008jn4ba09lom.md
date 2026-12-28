---
title: "Show RevenueCat Subscription Prices in a Cursor App"
seoTitle: "Show RevenueCat Subscription Prices in a Cursor App"
seoDescription: "Build monthly and yearly subscription cards in Cursor with Despia. Show localized RevenueCat prices and open the right purchase on iOS and Android."
datePublished: 2026-12-28T16:28:38.496Z
cuid: cmy7hrp4d000008jn4ba09lom
slug: cursor-revenuecat-subscription-prices-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b0d0c58f-9fd4-40dc-bb26-9b8e9debe459.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b0d0c58f-9fd4-40dc-bb26-9b8e9debe459.png
tags: javascript, mobile-development, cursor

---

If you’ve asked Cursor to add subscriptions to your app, where should the price on the Upgrade button come from? A monthly price typed into your React component can look perfect in the preview and disagree with the purchase sheet on a customer’s iPhone.

With [Despia](https://despia.com/) you can load the store’s localized prices through RevenueCat and use the same product for the button and the purchase. Here’s how to build a monthly and yearly plan selector without assuming the first product is monthly.

## Set up the two plans

[Build your Cursor web app for the App Store and Google Play](https://blog.despia.com/cursor-web-app-first-ios-android-build) using your hosted project. Before generating the billing builds, create the subscriptions in the stores and [connect both apps to RevenueCat](https://setup.despia.com/payments/revenuecat/introduction).

In RevenueCat attach both products to your paid entitlement. In the current offering, use the standard monthly and annual packages. Assign each package its corresponding store product for each platform. For this first test use plans without introductory offers.

In **App → Settings → Integrations → RevenueCat** in Despia, enter the iOS and Android public SDK keys in their matching fields. Enable the integration and install fresh builds. The code below uses bridge 2 with the current RevenueCat customer. If your app has accounts, [configure customer identity](https://setup.despia.com/best-practices/backend/revenuecat/user-session) before loading the plans.

## Have Cursor trace the product behind each button

> Read https://setup.despia.com/payments/revenuecat/reference. Find the installed app’s plan selector and any existing RevenueCat callbacks. Match each button by package ID inside the current offering. Preserve the full Android product ID. Test with annual first, monthly missing and an empty offering. Keep the website checkout separate.

## Read one store response

Here’s an illustrative subset of the catalog with the annual plan deliberately first.

```json
{
  "ok": true,
  "bridge": 2,
  "current": "main",
  "offerings": [{
    "id": "main",
    "packages": [
      {"id":"$rc_annual","product":{"id":"pro:year","period":"P1Y","priceString":"€59.99"}},
      {"id":"$rc_monthly","product":{"id":"pro:month","period":"P1M","priceString":"€6.99"}}
    ]
  }]
}
```

`catalog.current` names the offering. Find it in `catalog.offerings`. Inside that offering, `pkg.id` identifies the package while `pkg.product.id` is the value you send to the store. The top-level products list is deduplicated across offerings. Its order doesn’t describe your layout.

## Render the plans and open the native purchase sheet

Run `npm install despia-native` in the frontend package. Add this section to the installed app’s plan page. The web version keeps its existing controls.

```html
<section id="plans" hidden>
  <h2>Choose Premium</h2>
  <p id="plan-status" role="status"></p>
  <div id="choices"></div>
  <button type="button" id="reload">Reload plans</button>
</section>
```

Load this client module once after the markup exists. It owns the three callbacks on this isolated test page. If you have a shared billing module, integrate the event handling there. In a React screen, render the same rows through component state rather than changing nodes that React manages.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const panel = document.querySelector('#plans')
if (isDespia && panel) {
  panel.hidden = false
  const list = panel.querySelector('#choices')
  const status = panel.querySelector('#plan-status')
  const reload = panel.querySelector('#reload')
  const rows = [
    ['$rc_monthly', 'P1M', 'month'],
    ['$rc_annual', 'P1Y', 'year']
  ]

  window.onRevenueCatProducts = catalog => {
    list.replaceChildren()
    const offerings = Array.isArray(catalog?.offerings) ? catalog.offerings : []
    const current = offerings.find(item => item.id === catalog?.current)
    if (!catalog?.ok || !(catalog.bridge >= 2) || !Array.isArray(current?.packages)) {
      status.textContent = 'Plans unavailable. Check the build and retry.'
      return
    }
    for (const [key, period, label] of rows) {
      const pkg = current.packages.find(item => item.id === key)
      const product = pkg?.product
      if (!product?.id || !product.priceString || product.period !== period) continue
      const button = document.createElement('button')
      button.type = 'button'
      button.textContent = product.priceString + ' per ' + label
      button.onclick = () => {
        list.replaceChildren()
        reload.disabled = true
        status.textContent = 'Waiting for the store…'
        despia('revenuecat://purchase?product=' + encodeURIComponent(product.id))
      }
      list.append(button)
    }
    status.textContent = list.childElementCount ? 'Choose a plan.' : 'No plans available.'
  }

  window.onRevenueCatCustomer = customer => {
    const active = customer?.entitlements?.active
    if (!customer?.ok || !Array.isArray(active)) {
      status.textContent = 'Could not verify access. Check your account.'
      return
    }
    status.textContent = active.includes('premium')
      ? 'Premium active.'
      : 'Premium not active yet. Check your account before retrying.'
  }

  window.onRevenueCatResult = outcome => {
    reload.disabled = false
    if (outcome.cancelled) {
      status.textContent = 'Canceled. Reload plans to choose again.'
    } else if (!outcome.ok) {
      status.textContent = 'Purchase not confirmed. Check your account.'
    } else {
      status.textContent = 'Purchase received. Checking access…'
      despia('revenuecat://customer')
    }
  }
  reload.onclick = () => {
    list.replaceChildren()
    status.textContent = 'Loading prices…'
    despia('revenuecat://products')
  }
  reload.click()
}
```

## What should the customer see?

With the sample data, **€6.99 per month** appears above **€59.99 per year**. Keep the full annual amount visible. On Android the colon in `pro:year` separates the subscription from its base plan. Send the entire ID encoded once. On iOS use the returned identifier unchanged before encoding.

This is the selector part of your paywall. Replace `premium` with your entitlement ID. The card reads `customer.entitlements.active` for display. Protect paid operations on the server and suppress the plan selector for current subscribers in your account flow. Include restore, renewal details, terms and privacy information in your complete flow.

## Try the failure that catches a swapped plan

Give Cursor the JSON above as a fixture. Remove the monthly package and verify that only the annual button remains. Change the annual period to `P1M` and the mislabeled row should disappear. Restore both, tap yearly and compare the product, period and price with the actual test purchase sheet. Cancel and reload. Check each storefront independently before enabling purchases for customers.
