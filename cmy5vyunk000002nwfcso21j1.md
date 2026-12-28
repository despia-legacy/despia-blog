---
title: "Show Local Subscription Prices in a Muse Code App"
seoTitle: "Show Local Subscription Prices in a Muse Code App"
seoDescription: "Build a Muse Code subscription selector with Despia and RevenueCat. Render monthly and yearly prices from sample JSON, then load local store prices."
datePublished: 2026-12-27T13:30:34.517Z
cuid: cmy5vyunk000002nwfcso21j1
slug: muse-code-revenuecat-localized-prices
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9eb1759c-40a7-4248-af25-42a310077636.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9eb1759c-40a7-4248-af25-42a310077636.png
tags: javascript, mobile-development, meta

---

If you’ve built a subscription page in Meta Muse Code, you may have a monthly button that says “$9.99” and a yearly button that says “$79.99”. How do you show the price a customer will actually see in the App Store or Google Play when they open your mobile app in another country?

With [Despia](https://despia.com/) and RevenueCat, you can load the store catalog into your existing web interface. Use `product.priceString` for the localized amount. Use `product.period` to tell the reader how often the store bills them. Don’t convert currencies yourself or assume the first product in the response is your monthly plan.

We’ll build a plan list with two radio buttons, a selected-plan summary and a retry button. You can preview it in a browser with sample JSON, then connect the same interface to the store on a phone. This example stops at plan selection. It never charges a customer.

Use the [Muse Code guide to App Store and Google Play builds](https://blog.despia.com/meta-muse-code-web-app-to-ios-android) to check the price on each store’s test installation.

## 1. Match each plan to a store product

Create your subscriptions in App Store Connect and Google Play Console. For Google Play, check that the subscription has the intended base plan. In RevenueCat, connect the appropriate store apps, import the products and attach the products that unlock the same paid access to your entitlement.

Create an offering called `mobile_pro` and add monthly and annual packages. For each platform, check which product belongs to each package. The example uses these names. Your identifiers can differ.

| What you’re configuring | Example | Where you’ll use it |
| --- | --- | --- |
| Offering | `mobile_pro` | Which set of plans to load |
| Package | `$rc_monthly` | Which row represents the monthly choice |
| Store product | `premium_monthly` | Which item the store sells |
| Entitlement | `pro` | Which access a purchase can unlock |

Follow [Despia’s RevenueCat setup](https://setup.despia.com/payments/revenuecat/introduction) and install a build with the integration configured for the store you’re testing. Installing the JavaScript package alone won’t add native billing to an existing binary.

In your web project, install the SDK with NPM.

```bash
npm install despia-native
```

## 2. Read the JSON before building the UI

When you call `revenuecat://products`, Despia delivers a JavaScript object to `window.onRevenueCatProducts`. The following is **illustrative JSON** with just the fields this screen needs. The prices are fictional. The annual product comes first on purpose.

```json
{
  "ok": true,
  "current": "mobile_pro",
  "products": [
    {
      "id": "premium_annual",
      "offering": "mobile_pro",
      "package": "$rc_annual",
      "price": 79.99,
      "priceString": "$79.99",
      "currency": "USD",
      "period": "P1Y",
      "intro": null
    },
    {
      "id": "premium_monthly",
      "offering": "mobile_pro",
      "package": "$rc_monthly",
      "price": 9.99,
      "priceString": "$9.99",
      "currency": "USD",
      "period": "P1M",
      "intro": null
    }
  ]
}
```

Use dot notation for a known field such as `catalog.current`. Use `catalog.products.find(p => p.package === '$rc_monthly')` to find a package without relying on its position. Once you have that product, `product.priceString` gives you the formatted amount. The numeric `price` is useful for calculations but loses the store’s formatting.

The full response also contains `offerings`. Its flat `products` list deduplicates products across offerings. We’ll request a single named offering and use a different product for each package. If you reuse a product across packages, use the relevant offering’s package mapping instead of trying to reconstruct every package from a flat list.

## 3. Add an accessible plan selector

Put this markup on your pricing page. The radio buttons share a name so only one can be selected. The status line announces loading errors and the selected price.

```html
<section aria-labelledby="plans-title">
  <h2 id="plans-title">Choose your Pro plan</h2>
  <fieldset id="plans" hidden>
    <legend>Billing frequency</legend>
    <div id="plan-list"></div>
  </fieldset>
  <p id="plan-status" role="status">Loading plans…</p>
  <button id="retry-plans" type="button" hidden>Retry prices</button>
</section>
```

```css
#plans { border: 0; padding: 0; margin: 0; }
#plan-list { display: grid; gap: 12px; }
#plan-list label {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  border: 1px solid #9ca3af;
  border-radius: 14px;
  cursor: pointer;
}
#plan-list label:has(:checked) { outline: 2px solid #7851da; }
#plan-list input { accent-color: #7851da; }
```

## 4. Turn the response into rows

Save the sample JSON as `plans.json` in your local preview. In a browser module loaded after the markup, add the following code. The renderer deliberately supports only two billing periods. A weekly product should never appear under a monthly label.

```javascript
const plans = document.querySelector('#plans')
const list = document.querySelector('#plan-list')
const statusLine = document.querySelector('#plan-status')
const retry = document.querySelector('#retry-plans')
const offering = 'mobile_pro'
const rows = [
  { key: '$rc_monthly', period: 'P1M', label: 'Monthly', unit: 'month' },
  { key: '$rc_annual', period: 'P1Y', label: 'Yearly', unit: 'year' }
]
let selectedProduct = null

function renderPlans(catalog) {
  selectedProduct = null
  list.replaceChildren()
  const products = catalog?.ok && Array.isArray(catalog.products)
    ? catalog.products : []

  for (const row of rows) {
    const product = products.find(p =>
      p.offering === offering && p.package === row.key &&
      p.period === row.period && p.id && p.priceString
    )
    if (!product) continue

    const label = document.createElement('label')
    const radio = document.createElement('input')
    radio.type = 'radio'
    radio.name = 'pro-plan'
    radio.value = product.id
    const amount = product.priceString + ' per ' + row.unit
    radio.onchange = () => {
      selectedProduct = product
      statusLine.textContent = 'Selected ' + row.label + ' · ' + amount
    }
    label.append(radio, row.label + ' · ' + amount)
    list.append(label)
  }

  plans.hidden = list.childElementCount === 0
  retry.hidden = !plans.hidden
  statusLine.textContent = plans.hidden
    ? 'No plans available. Check your connection and retry.'
    : 'Choose a billing frequency.'
}
```

To preview the list, serve `plans.json` beside the page using your local web server. Add this temporary block at the bottom of the same module.

```javascript
retry.onclick = async () => {
  try {
    const response = await fetch('./plans.json', { cache: 'no-store' })
    if (!response.ok) throw new Error('Missing fixture')
    renderPlans(await response.json())
  } catch {
    renderPlans(null)
  }
}
retry.click()
```

You should see **Monthly · $9.99 per month** above **Yearly · $79.99 per year**. Tap Yearly. The summary should read “Selected Yearly · $79.99 per year”. The selected product in JavaScript is now `selectedProduct.id === 'premium_annual'`. No product is selected until the customer makes a choice.

## 5. Replace the sample data with the Despia SDK

Remove the temporary fetch block and keep the renderer. Add the import at the top of the bundled client module and the remaining lines after the renderer. Use this on the installed app’s pricing screen. Keep your normal web checkout separate. Don’t ship the fixture as a fallback.

```javascript
import despia from 'despia-native'

const inApp = navigator.userAgent.toLowerCase().includes('despia')
if (inApp) {
  window.onRevenueCatProducts = renderPlans
  retry.onclick = () => {
    retry.hidden = true
    statusLine.textContent = 'Loading store prices…'
    despia('revenuecat://products?offering=' + encodeURIComponent(offering))
  }
  retry.click()
} else {
  statusLine.textContent = 'Open the mobile app to see store prices.'
}
```

The callback must exist before the first request. If another screen already owns it, send its catalog to `renderPlans` from that handler. In a React project, ask Muse Code to keep the catalog in component state and map over the same two rows in JSX. Register the handler on mount and remove it on unmount only if it’s still yours.

## 6. Test the cases that produce wrong prices

- **Wrong plan order.** Reverse the sample array. The monthly row should stay first because the display order comes from `rows`.
- **Missing plan.** Remove the annual product. The annual option should disappear. A previous selection should be cleared.
- **Bad offering ID.** A named catalog request for an unknown ID returns `offeringNotFoundError` with empty lists. Verify the exact RevenueCat offering identifier. Switching to a different plan silently could show the wrong price.
- **Different storefront.** Compare the installed app’s amount and period with the store confirmation sheet on two test storefronts. The SDK supplies the price string. Translate your surrounding labels, including “per year”, separately.
- **Introductory offer.** This example displays regular recurring prices. If you advertise a trial, show the renewal terms and verify eligibility. A configured `intro` value on iOS alone doesn’t establish that the current customer qualifies.

Before connecting a purchase button, check that the selected package, product and billing period match your intended checkout. A selected row is a preference. Grant paid access only after your purchase flow has verified the customer’s entitlement.

Use the [Despia RevenueCat reference](https://setup.despia.com/payments/revenuecat/reference) for the full catalog and purchase events. If your plans don’t load, [check the store product configuration](https://blog.despia.com/fix-revenuecat-products-could-not-be-fetched). To test your Muse Code interface on a phone, [create a Despia build](https://despia.com/).