---
title: "Can a Despia iOS App Link to External Checkout in the US?"
seoTitle: "Can a Despia iOS App Link to External Checkout in the US?"
seoDescription: "Check Apple’s US storefront rules for external checkout links in a Despia iOS app. Handle deep links, cancellations and server-side payment confirmation."
datePublished: 2025-05-02T13:49:46.771Z
cuid: cma6up11v000t08jlacr42pz3
slug: how-to-avoid-apples-30-fee-after-the-court-ruling-using-despia
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ea50bc02-9767-49fc-a14d-76a78ffbaf08.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ea50bc02-9767-49fc-a14d-76a78ffbaf08.png
tags: apple, app-store

---

Can you link from a Despia iPhone app to checkout on your website? For apps on the United States App Store storefront, Apple’s [Guideline 3.1.1(a)](https://developer.apple.com/app-store/review/guidelines/) allows links and calls to action to other purchase methods without the external purchase link entitlement. That permission alone doesn’t tell you what fees apply.

For the iOS build and reviewer access steps, see the [web app guide to submitting with Despia](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## Which checkout can you offer?

Identify what the user is buying first. A physical product delivered to the customer is different from a subscription that unlocks digital tools inside your app. For digital purchases, check the current rules for the App Store storefront where the app is offered. Don’t infer that storefront from the interface language.

For other storefronts, check the exceptions and entitlement terms in Apple’s guidelines. If you need to offer native in-app purchases, see [Despia’s RevenueCat integration](https://setup.despia.com/payments/revenuecat/reference). Review your applicable developer agreements before comparing fees.

## How to return from web checkout

Where an external purchase link is permitted, create the checkout session on your server for the signed-in account. Open the provider’s checkout using the configured browser behavior in your build. Set the return destination to a URL you control and follow [Despia’s deep link documentation](https://setup.despia.com/native-features/deeplinking) to route the user back to the right screen.

A return URL can be opened independently of payment. Check the payment provider’s verified transaction status on your backend before granting access. If confirmation hasn’t arrived, show a pending state and let the user check again.

## Test before submitting

Try a completed payment, a cancelled checkout and a return link opened without paying. Only the confirmed purchase should unlock access. Test the fallback when the app isn’t installed and verify which purchase options each storefront displays.

If you offer store billing alongside web checkout, [prepare your in-app purchases for review](https://blog.despia.com/how-to-get-web-app-in-app-purchases-approved) and test each purchase route with a separate account.

Describe your checkout route in App Review notes. [Build your iOS app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=how-to-avoid-apples-30-fee-after-the-court-ruling-using-despia&utm_content=home_1) and test the complete return path before submitting.

If your payment provider is PayPal, [walk through the WebView checkout flow on iOS and Android](https://blog.despia.com/paypal-in-a-webview-app-ios-and-android) before deciding where the payment button belongs.