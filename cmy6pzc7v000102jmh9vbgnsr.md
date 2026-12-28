---
title: "Run a RevenueCat Paywall Test in a Base44 Android App"
seoTitle: "Run a RevenueCat Paywall Test in a Base44 Android App"
seoDescription: "Test a RevenueCat paywall in a Base44 Android app using Despia. Check offering IDs, app identity and fallback behavior before charging customers."
datePublished: 2026-12-28T03:30:00.000Z
cuid: cmy6pzc7v000102jmh9vbgnsr
slug: base44-android-revenuecat-paywall-offering-test
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f8b29919-2dd8-4990-9782-131eef2f23d0.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f8b29919-2dd8-4990-9782-131eef2f23d0.png
tags: javascript, mobile-development, base44

---

How do you check which Google Play subscription a customer will see in your Base44 mobile app? If you’re selling a digital subscription, you can keep the Base44 interface and install a [Despia Android build](https://despia.com/) with RevenueCat.

This walkthrough tests a particularly confusing failure. The paywall opens, but the subscription on it is the wrong one.

## Make the test offering unmistakable

Connect the correct Play application and products to RevenueCat. Create a test offering with the identifier `android_test`. Add the intended package and publish a native paywall with a distinctive heading. Follow [Despia’s RevenueCat setup](https://setup.despia.com/payments/revenuecat/introduction) and install a purchasing-enabled build through your test track.

Use a Google Play license tester and check that the purchase sheet shows a test payment method before confirming anything. Confirm the RevenueCat App User ID belongs to the intended test customer.

## Request the exact offering before opening the paywall

For this test, configure one monthly product in `android_test`. Keep a note of the actual ID returned for your Google Play product. Don’t assume the offering ID, package ID and product ID are interchangeable. The offering groups the options, the package connects an option to a product and an entitlement describes access.

Here is an abbreviated example of the catalog callback for a single-product test. The identifiers and prices are examples. Use the actual returned IDs in your checks.

```json
{
  "ok": true,
  "bridge": 2,
  "products": [
    {
      "id": "premium:monthly",
      "offering": "android_test",
      "priceString": "$9.99",
      "period": "P1M",
      "currency": "USD"
    }
  ]
}
```

`catalog.products[0].priceString` gives the localized display value for the first row. A real catalog can contain several products. For this test, deliberately fail if you get a second product so an unexpected annual plan can’t slip past your check. `P1M` is one month. Always compare the final terms and any introductory offer on the actual purchase sheet.

## Build a test-only screen in Base44

Install `despia-native` with NPM in your web project. Put the following markup on a test page. For a React page, use `className` for any classes you add, and put the browser logic in a module that runs after these elements exist. Register only one owner of `window.onRevenueCatProducts`. Don’t run a second catalog request concurrently from your normal paywall.

```html
<h1>Android paywall check</h1>
<button id="load" type="button">Check test offering</button>
<p role="status" id="result"></p>
<ul id="plans"></ul>
<button id="open" type="button" disabled>Open test paywall</button>
```

The browser module below assumes an installed Despia Android app and an already verified RevenueCat test account. Replace `premium:monthly` with your exact expected identifier. If your supported version requires `external_id`, keep its existing integration. This example deliberately stops for older bridges.

```javascript
import despia from 'despia-native'

const offering = 'android_test'
const expected = 'premium:monthly'
const ua = navigator.userAgent.toLowerCase()
const native = ua.includes('despia') && ua.includes('android')
const load = document.querySelector('#load')
const open = document.querySelector('#open')
const result = document.querySelector('#result')
const plans = document.querySelector('#plans')
let waiting = false
load.disabled = !native
if (!native) result.textContent = 'Open in the Android test build.'

window.onRevenueCatProducts = catalog => {
  if (!waiting) return
  waiting = false
  load.disabled = false
  open.disabled = true
  const products = catalog?.products
  if (!catalog?.ok || !Array.isArray(products) || !products.length) {
    result.textContent = 'No plans. Check the offering ID and store configuration.'
    return
  }
  for (const item of products) {
    const row = document.createElement('li')
    row.textContent = [item.id, item.offering, item.priceString, item.period].join(' · ')
    plans.append(row)
  }
  if (!(catalog.bridge >= 2)) {
    result.textContent = 'Current-user paywall support not confirmed.'
    return
  }
  const matches = products.length === 1 && products[0].id === expected &&
    products[0].offering === offering && products[0].period === 'P1M' &&
    Boolean(products[0].priceString)
  open.disabled = !matches
  result.textContent = matches ? 'Expected monthly plan found.' : 'Plan mismatch.'
}
load.onclick = () => {
  if (!native || waiting) return
  waiting = true
  load.disabled = open.disabled = true
  plans.replaceChildren()
  result.textContent = 'Loading…'
  despia('revenuecat://products?offering=' + encodeURIComponent(offering))
}
open.onclick = () => {
  if (!native || open.disabled) return
  open.disabled = true
  despia('revenuecat://launchPaywall?offering=' + encodeURIComponent(offering))
}
```

Press **Check test offering**. You should see the product ID, offering, localized price and period on one row. If it stays on Loading, check the installed integration and whether another page replaced the callback. Reload the test page after correcting the issue.

Change `expected` temporarily to a different ID. The row should still appear, with **Plan mismatch** and a disabled button. Restore the ID and try an offering name that doesn’t exist. This time expect an empty list.

[Despia documents an optional fallback](https://setup.despia.com/payments/revenuecat/reference) to the current offering for an unknown name. If the normal paywall appears, check the identifier and fallback configuration before editing the design. Compare the offering with the catalog. A `products` request for an unknown offering returns `offeringNotFoundError` and empty lists, even when the native paywall can fall back.

## Verify the outcome

Compare the heading, localized price and period with the configured test plan. Dismiss the sheet. Premium content should stay locked on an unpaid account. Complete a sandbox purchase and refresh the customer’s active entitlements. Verify the same account on a second install. Paywall visibility alone proves neither a successful charge nor a right to access content.