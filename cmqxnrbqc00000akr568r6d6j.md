---
title: "Publish Base44 to AppStore: Despia vs Base44 Mobile Submit"
seoTitle: "Publish Base44 to AppStore: Despia vs Base44 Mobile Submit"
seoDescription: "Base44 Mobile Submit ships your app as a webview. Despia adds push, in-app purchases, offline, and 50+ native features from the same Base44 codebase."
datePublished: 2026-06-28T10:40:40.754Z
cuid: cmqxnrbqc00000akr568r6d6j
slug: publish-base44-to-appstore-despia-vs-base44-mobile-submit
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/c984c13c-3350-486d-9b24-068f3e47adfc.png
tags: webview, base, appstore

---

Base44 ships its own Mobile Submit flow now. You scan your app inside the editor, let the AI fix store issues, generate an IPA and AAB, and submit. So if it is built in and free to start, why reach for Despia at all? The answer is what happens after submission, when a user expects the app to push them a notification, take a subscription, or work on the subway.

## What Base44 Mobile Submit actually does

Mobile Submit is a convenience layer, and a good one for what it targets. It wraps your published Base44 app in a native shell that opens your app's URL, scans the result against the current Apple and Google guidelines, and uses the Base44 AI chat to walk you through fixes until your readiness score is high enough to submit. It generates the store bundles for you. Content and design changes you publish in Base44 show up in the app without a resubmission, because the shell is loading your live URL.

If your app is a content experience, a directory, a dashboard, or a form-driven tool, that is often enough to get on the stores. You never leave the editor, and you do not touch Xcode.

[Base44’s publishing instructions](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores) include iOS and Android push and Apple In-App Purchase on iOS. Google Play Billing and third-party purchase plugins are outside that build’s documented support.

If you need one subscription entitlement shared across Apple and Google, compare the RevenueCat path below.

## Where Despia changes the shape of the app

Despia also runs your published Base44 app in the platform WebView, WKWebView on iOS and the Chromium-based WebView on Android. The difference is that it exposes 50+ native capabilities to that web layer through a single JavaScript function, ships web updates over the air via remote hydration, and exports a full Xcode and Android Studio project at any time if you ever outgrow it.

Critically, it is still one codebase. Your Base44 app stays the source of truth. You are not maintaining a second native project, you are adding native calls to the web app you already published. Base44 is a directly supported builder, and there is an MCP server at `https://setup.despia.com/mcp` so the Base44 AI can write correct Despia code without you pasting docs into chat.

The native features Despia gates behind a one-line user agent check are exactly the ones Mobile Submit lists as unsupported. Push, for example:

For a new App Store build, budget for [verified OneSignal login](https://setup.despia.com/native-features/onesignal/reference#jwt-verified-identity) as well as app signing. Your backend issues the identity token and the installed client sends `onesignal://login`. This shorter example applies to legacy unsigned builds only.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

// link the device to your Base44 user on every authenticated load
if (isDespia) {
    // Legacy unsigned login only
    despia(`setonesignalplayerid://?user_id=${encodeURIComponent(userId)}`)
}
```

Once the device is subscribed and linked, your backend can target that user through OneSignal. For purchases across both stores, configure RevenueCat before launching the paywall.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
    // App Store / Play Billing via RevenueCat, store-compliant
    despia(`revenuecat://launchPaywall?external_id=${userId}&offering=default`)
} else {
    // web users fall back to a RevenueCat web purchase link
    window.location.href = `https://pay.rev.cat/<your_token>/${encodeURIComponent(userId)}`
}
```

For physical goods, Despia gives you the native Stripe PaymentSheet instead of a webview checkout that risks rejection. Add Face ID and Touch ID through the Identity Vault, background GPS, haptics, NFC, HealthKit, and offline support via the local server, all from the same Base44 codebase.

## Side by side

| Capability | Base44 Mobile Submit | Despia |
| --- | --- | --- |
| Runs your published Base44 app | Yes, in a webview | Yes, in a native runtime |
| One codebase, no second project | Yes | Yes |
| Push notifications | APNs and Firebase setup | OneSignal with external ID targeting |
| Digital purchases | Apple In-App Purchase on iOS. No built-in Google Play Billing | RevenueCat on iOS and Android |
| Physical goods payments | Web checkout such as Stripe | Native Stripe PaymentSheet option |
| Offline mode | Not supported | Local server, serves from localhost |
| Biometrics | Not available | Face ID, Touch ID, fingerprint |
| Other device features | Check supported capabilities for your build | Includes GPS, haptics and NFC |
| Over-the-air web updates | Yes | Yes, via remote hydration |
| Bundle ID control | Fixed, not changeable | Configurable |
| Native export escape hatch | No | Full Xcode and Android Studio projects |
| AI builder integration | Built in | Base44 supported, plus MCP server |

## The rejection most webview apps hit

Apple’s [minimum functionality guideline](https://developer.apple.com/app-store/review/guidelines/) asks what users can do beyond a repackaged site. Show the reviewer a complete workflow. Neither a specific provider nor the presence of push guarantees approval.

## When Base44 Mobile Submit is the right call

Start with Base44 if the included push and purchase options cover your target platforms. Generate a test build and check those workflows with your own store accounts.

Consider Despia when your launch requires additional native integrations, such as OneSignal or RevenueCat for both stores.

## Ship one app, not two

Before choosing the Base44 or Despia release path, confirm that your team controls the developer accounts and can update the listing. For a paid product, test a transaction in the relevant store sandbox before making a launch commitment.

[Learn more about Despia in the docs](https://setup.despia.com)