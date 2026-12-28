---
title: "RevenueCat Purchase Not Confirming? Check the Entitlement"
seoTitle: "RevenueCat Purchase Not Confirming? Check the Entitlement"
seoDescription: "Diagnose a stalled RevenueCat paywall in a Despia mobile app. Check purchase results, customer identity and active entitlements before you try again."
datePublished: 2026-07-09T07:28:12.316Z
cuid: cmrd6q67y00000ajfghpw3bf6
slug: revenuecat-purchase-not-confirming-cause-and-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/525ce168-92e1-434e-acbf-dd0976ba3bdc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/525ce168-92e1-434e-acbf-dd0976ba3bdc.png
tags: android-app-development, ios, android, ios-app-development, revenuecat, in-app-purchase

---

Does your RevenueCat paywall keep spinning after a sandbox purchase? Check what the app is waiting for before starting a second transaction. A successful store test and a delayed backend update can happen together.

In a [Despia build](https://despia.com/), separate the store confirmation from the application’s access check. If the customer has already paid, avoid starting another checkout. Compare the product ID in the purchase result with the entitlement attached to it in RevenueCat.

For a store test installation, [use the iPhone and Android build steps in the web app guide](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## Is the paywall waiting for a backend update?

Here is the pattern that breaks, and it is the pattern an AI coding tool writes by default. After the purchase, the app calls a backend function to confirm the subscription, polls it a few times, and only closes the paywall once that backend says `subscribed: true`.

```javascript
import despia from 'despia-native'
```

```javascript
// the pattern that spins forever in sandbox
const purchase = await startPurchase(plan)
if (purchase.status === 'completed') {
  for (let i = 0; i < 30; i++) {
    const { data } = await supabase.functions.invoke('check-subscription')
    if (data?.subscribed) { closePaywall(); break }   // rarely reached in sandbox
    await sleep(1500)
  }
  // 30 tries later: still not subscribed, paywall stays open
}
```

That backend function reads subscription state from somewhere you control, usually a row in your own database. The problem is that nothing put the purchase there. It happened on the device, client-side, and the server was never in the loop. Why the record is missing depends on the setup, and it is worth understanding the options rather than guessing at one:

*   No webhook is configured, so RevenueCat never told your backend a purchase happened. That database copy only exists if something writes it, and with no event handler nothing does.
    
*   The function queries a source a native store purchase never touches. If the table it reads is populated by a web checkout flow, or the check points at a different billing system entirely, a StoreKit or Play Billing purchase will not show up there no matter how long you poll.
    
*   Sandbox behaviour. Sandbox and TestFlight purchases do not always propagate to a backend the way production ones do, so even a correct webhook can read empty in test mode.
    
*   Timing. The client confirms the purchase the instant it clears, but the server write lands later, so a poll that starts immediately can race ahead of the record it is waiting for.
    

Any one of these leaves the loop running its full length and giving up, seconds after a payment that actually succeeded. The common thread is the same in every case: the paywall is waiting on a copy of the truth instead of the truth.

## Diagnose a delayed purchase result

Check the purchase outcome, customer identity and entitlement mapping independently. A waiting screen doesn’t prove that checkout succeeded. Inspect the result before retrying a purchase.

Install `despia-native` with NPM. Use `import despia from 'despia-native'` in the configured client and check that `premium` exactly matches the entitlement attached to the product you purchased.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Compare the account ID in the purchase flow with the account used for the lookup. A failed [customer lookup](https://setup.despia.com/payments/revenuecat/reference) is inconclusive. Offer a retry before suggesting [Restore Purchases](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). The SDK may return cached data.

## Verify paid access on the server

If the transaction appears in RevenueCat but your API denies access, compare the authenticated account mapping with the identity used at checkout. Treat an unavailable provider as an unresolved request.

## While you are here, check the detection code

There is a second tell that this code was generated without reading the docs. The environment check often looks for globals like this:

```javascript
// wrong: these are not Despia
const inApp = !!(window.ReactNativeWebView || window.webkit?.messageHandlers)
```

Those are React Native and Capacitor globals. A Despia runtime does not use them. It usually still works by accident, because the real gate falls through to the user agent, but it is a sign the whole integration was guessed at rather than read. The only supported detection is the user agent, and you want the full suite, not just the top-level check, because iOS and Android are not interchangeable here:

```javascript
const ua = navigator.userAgent.toLowerCase()
const isDespia        = ua.includes('despia')
const isDespiaIOS     = isDespia && (ua.includes('iphone') || ua.includes('ipad'))
const isDespiaAndroid = isDespia && ua.includes('android')
```

In a server-rendered framework like Next.js or Remix, `navigator` is undefined during the render pass, so guard the check with `typeof navigator !== 'undefined'` or run it in an effect, or the app throws on boot.

You need the platform split because the two stores do not share products. The same subscription is registered separately in App Store Connect and Google Play, with a different product id on each side, so a direct purchase has to pick the id per platform:

```javascript
const productId = isDespiaIOS ? 'pro_monthly_ios' : 'pro_monthly_android'
if (isDespia) {
  despia(`revenuecat://purchase?external_id=${userId}&product=${productId}`)
}
```

Map both store products to the intended entitlement in RevenueCat. Product IDs and entitlement IDs serve different purposes.

Gate every native call on `isDespia`. If the purchase code was written against globals that do not exist, the confirmation logic was probably written the same way, which is how you ended up with a paywall that waits on a server that never answers.

## Add this to your app

Native in-app purchases, restores, and a server-side entitlement check are one JavaScript call and one API request away, inside the web codebase you already ship. No webhook pipeline, no second native project, no Xcode.

[Read the full RevenueCat reference at setup.despia.com](https://setup.despia.com/payments/revenuecat/reference)
