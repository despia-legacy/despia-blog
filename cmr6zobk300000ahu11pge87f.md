---
title: "PayPal in a WebView App: iOS and Android"
seoTitle: "PayPal in a WebView App: iOS and Android"
seoDescription: "Open PayPal checkout in the system browser from a Despia WebView app. Configure the exact hostname and verify payment status when the customer returns."
datePublished: 2026-07-04T23:24:11.544Z
cuid: cmr6zobk300000ahu11pge87f
slug: paypal-in-a-webview-app-ios-and-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/22e67dc3-cd2e-4f99-bc6b-9274b7c4c58a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/22e67dc3-cd2e-4f99-bc6b-9274b7c4c58a.png
tags: paypal, webview

---

If your website accepts PayPal but checkout fails in your iOS or Android WebView, check where the checkout page opens. In [Despia](https://despia.com/) you can route a specific checkout host to Safari or Chrome and keep the rest of the shopping experience in your app.

[PayPal’s browser support guide](https://developer.paypal.com/reference/guidelines/browser-support/) distinguishes a third-party browser inside another app from a merchant embedding its own site in a WebView. For the JavaScript SDK integration described there, PayPal doesn’t support the second setup.

Once you’ve chosen the checkout flow, [prepare your WebView app for both stores](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) and test the return to the app.

## Can this order use a browser checkout?

This example is for a physical order, such as a printed book shipped to a customer. For digital content and subscriptions used inside the app, first review [Apple’s payment rules](https://developer.apple.com/app-store/review/guidelines/#payments) and [Google Play’s payment policy](https://support.google.com/googleplay/android-developer/answer/9858738). Opening a browser doesn’t establish that a payment method is permitted.

## Put the checkout page on a dedicated host

For this example, the app opens `shop.example.com` and your checkout runs at `checkout.example.com`. Replace both with your own hosts. Keep the PayPal button on the checkout website so the payment experience begins in the browser.

1. Open the Despia project in Studio V3. Choose **Settings → Configuration → in-App Link Handling**.
2. Add `checkout.example.com` to **Open Always in Browser**. Enter just the hostname and keep it out of **Never Open in Browser**.
3. Save the configuration. Check [Despia’s external links reference](https://setup.despia.com/native-features/external-links) if you have multiple subdomains. The host that opens first matters, even if a later redirect takes the user elsewhere.

## Open the browser from an explicit tap

Imagine your backend already created a checkout session for the signed-in customer. It returns a short-lived checkout path, represented here by a placeholder. Never send a payment secret, session cookie or raw access token in the URL.

```html
<button id="checkout" type="button">Continue to checkout</button>
<button id="refreshOrder" type="button">Check payment</button>
<output id="paymentStatus" aria-live="polite"></output>
```

Place the following after the markup. Use the URL issued for the current order and replace the status endpoint with your own authenticated route. No Despia NPM import is needed for this link.

```javascript
const checkout = document.querySelector('#checkout')
const result = document.querySelector('#paymentStatus')
const link = new URL('https://checkout.example.com/start/example-order')
checkout.onclick = () => {
  if (link.origin !== 'https://checkout.example.com') return
  window.open(link.href, '_blank')
  result.textContent = 'Check payment when you return.'
}
document.querySelector('#refreshOrder').onclick = async () => {
  try {
    const response = await fetch('/api/orders/example-order/status', {
      cache: 'no-store'
    })
    if (!response.ok) throw new Error('Status unavailable')
    const order = await response.json()
    result.textContent = order.paid === true
      ? 'Payment confirmed'
      : 'Payment not confirmed yet'
  } catch {
    result.textContent = 'Unable to check payment. Retry.'
  }
}
```

The browser may have a separate cookie jar from the app. Test a signed-out browser before relying on an existing checkout session. Your server must enforce order ownership, confirm the amount and payment result with PayPal and prevent duplicate fulfillment.

## What does the customer see on return?

For this sample endpoint, a pending order returns `{"paid":false}`. After the backend confirms payment, it returns `{"paid":true}`. These are example application responses, not PayPal API fields. The app reads `order.paid`. A browser closing or a return URL opening is insufficient evidence of payment.

On the installed iOS and Android builds, test cancellation, delayed confirmation and reopening the app on a second device. If the order is still pending, offer another status check before inviting the customer to pay again.

For a US storefront, [review the external checkout question separately](https://blog.despia.com/how-to-avoid-apples-30-fee-after-the-court-ruling-using-despia) and check the current Apple rules for your product before releasing.