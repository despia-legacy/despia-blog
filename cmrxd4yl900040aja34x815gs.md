---
title: "Turn a Lovable Web App into a Mobile App"
seoTitle: "Turn a Lovable Web App into a Mobile App"
seoDescription: "Use your hosted Lovable web app in a Despia iOS or Android build. Test the native bridge, configure a RevenueCat paywall and choose the right checkout."
datePublished: 2026-07-23T10:23:03.455Z
cuid: cmrxd4yl900040aja34x815gs
slug: turn-a-lovable-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/0ecfd534-e720-4837-86c0-6ce888be6ee4.png
tags: webview, webapp, pwa, lovable

---

If you have a working Lovable web app, you can connect its published URL to Despia and use JavaScript to call native features in an iOS or Android build. Start by checking which framework your project uses and whether it renders on the server.

## Add the package

In a Lovable project with NPM dependencies, you can ask the editor to install the package.

```plaintext
Install the NPM package despia-native and import the default export where I call native features.
```

If you have connected the GitHub repo, you can also add it the normal way from your own machine:

```bash
npm install despia-native
```

Either path lands the same dependency. Import the default export where you need it:

```javascript
import despia from 'despia-native'
```

Installing `despia-native` adds the JavaScript bridge. Features that need native SDKs, such as OneSignal, RevenueCat, or Stripe, still need the matching Despia integration enabled and a fresh native build.

## Detect the Despia runtime

A browser preview can run JavaScript without a native receiver. Check the runtime from client code before sending a Despia command.

For Despia apps, use the user agent check:

```javascript
const ua = typeof navigator !== 'undefined' ? navigator.userAgent.toLowerCase() : ''
const isDespia = ua.includes('despia')
const isDespiaIOS = isDespia && (ua.includes('iphone') || ua.includes('ipad'))
const isDespiaAndroid = isDespia && ua.includes('android')
```

If your project uses server rendering, keep browser access inside a client event or effect. In a Vite project, the same runtime check lets you keep a browser fallback.

## Call your first native feature

Start with a button that already gives visible feedback. In the client-side click handler, use the runtime flag from the previous section.

```javascript
if (isDespia) despia('successhaptic://')
```

Try the action in the Lovable preview and then on a supported phone with haptics enabled. The visible action should work in both places. The native feedback depends on the installed build and device settings.

## How do login and billing work?

[Lovable has its own mobile publishing workflow](https://docs.lovable.dev/features/mobile-apps-app-store). Capacitor is another option you can select independently. With Despia loading a hosted site, check the production origin, authorized redirect URLs and return path for your sign-in provider. Test cancellation and a successful sign-in from the installed app.

For a digital subscription, first configure your store product, offering and paywall using the [Despia RevenueCat guide](https://setup.despia.com/payments/revenuecat/introduction). This example assumes an offering named `default` and a signed-in user. Use a stable user ID and verify entitlement before granting access.

```javascript
if (isDespia) {
    despia(`revenuecat://launchPaywall?external_id=${encodeURIComponent(userId)}&offering=default`)
}
```

For a physical product shipped to the customer, use an appropriate payment provider. Stripe is one option. Check [Apple’s payment rules](https://developer.apple.com/app-store/review/guidelines/) and [Google Play’s payments policy](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en) for your product. The example below assumes your backend creates the PaymentIntent and calculates the amount.

```javascript
async function checkoutCart() {
    const res = await fetch('/api/create-payment-intent', { method: 'POST' })
    const { publishable_key, client_secret } = await res.json()
    if (isDespia) {
        despia(`stripe://payment?publishable_key=${publishable_key}&payment_intent_client_secret=${client_secret}`)
    }
}
```

For push notifications, enable the integration in your build and follow [verified OneSignal login with Supabase](https://blog.despia.com/lovable-push-notifications-done-natively). Test notification targeting again after switching accounts.

## Let Lovable write correct Despia code

If your Lovable workspace supports MCP, connect the Despia documentation endpoint at `https://setup.despia.com/mcp`. Ask the editor to identify the existing client-side action before inserting the SDK call.

If MCP is not an option, the second-best path is to paste the relevant feature pages from `setup.despia.com` into the chat before you prompt. Same source, more manual.

## Ship one app, not two

[Create a Despia build](https://despia.com/) from the published URL. Test sign-in, the purchase screen and a return to the app before submitting it to either store.

[Learn more about Despia in the docs](https://setup.despia.com)