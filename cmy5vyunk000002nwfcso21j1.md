---
title: "Show Local Subscription Prices in a Muse Code App"
seoTitle: "Show Local Subscription Prices in a Muse Code App"
seoDescription: "Display real App Store and Google Play subscription prices in a Muse Code app. Load the RevenueCat catalog with Despia and handle missing offerings."
datePublished: 2026-12-27T13:30:34.517Z
cuid: cmy5vyunk000002nwfcso21j1
slug: muse-code-revenuecat-localized-prices
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9eb1759c-40a7-4248-af25-42a310077636.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9eb1759c-40a7-4248-af25-42a310077636.png
tags: javascript, mobile-development, meta

---

If Muse Code generated a pricing page with “$9.99” in the button, what happens when you open it in a different storefront? The website copy won’t change just because a store offers a local price.

Use the localized price returned for the store product. Keep the website’s billing display separate where its catalog differs.

## Connect your store products first

Set up the products in the relevant store, add them to an offering in RevenueCat and [connect RevenueCat to Despia](https://setup.despia.com/payments/revenuecat/introduction). Install a build with the integration. In the web package run `npm install despia-native`.

Use this diagnostic in a browser module that runs when the plan screen is ready.

```javascript
import despia from 'despia-native'
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

window.onRevenueCatProducts = catalog => {
  if (!catalog.ok || !Array.isArray(catalog.products)) {
    console.warn('Catalog unavailable')
    return
  }
  console.log(catalog.current)
  for (const product of catalog.products) {
    console.log(product.id, product.priceString, product.currency)
  }
}
if (isDespia) despia('revenuecat://products')
```

## Which number goes on the button?

[The response](https://setup.despia.com/payments/revenuecat/reference) includes a flat list deduplicated across offerings. Its first item isn’t necessarily your monthly plan. Ask [Muse Code](https://dev.meta.ai/docs/muse-code) to trace each button to the package in the intended offering and match its actual product. Render that product’s `priceString`. Verify the billing period separately and distinguish introductory terms from renewal terms.

If the catalog is empty, hide unavailable purchase buttons and display a retry option. Falling back to a made-up price can leave your screen disagreeing with the purchase sheet.

Compare the [installed app](https://despia.com/) against the store confirmation sheet for two test storefronts. Verify the displayed product, currency and period before authorizing any test purchase.