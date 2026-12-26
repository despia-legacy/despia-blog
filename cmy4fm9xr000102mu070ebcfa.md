---
title: "How to Add In-App Purchases to a v0 Mobile App"
seoTitle: "How to Add In-App Purchases to a v0 Mobile App"
seoDescription: "Set up in-app purchases for a v0 mobile app with Despia and RevenueCat. Connect store products, open a native paywall and check existing subscriber access."
datePublished: 2026-12-26T13:05:07.776Z
cuid: cmy4fm9xr000102mu070ebcfa
slug: v0-mobile-app-in-app-purchases-revenuecat
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ee932969-2525-45da-966f-e2e36c4e3c4b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ee932969-2525-45da-966f-e2e36c4e3c4b.png
tags: nextjs, subscriptions, v0, revenuecat

---

If your v0 app already has paying customers on the web, what happens when one of them installs your iOS app and taps Upgrade?

Check their existing access before opening a paywall. A customer who already has the same benefits should be able to sign in and use them. For someone who wants to subscribe in the mobile app, [Despia](https://despia.com/) can present a native RevenueCat paywall from the pricing screen you built in v0.

## Connect the products to the right account

Create your subscription products in App Store Connect and Google Play Console. In RevenueCat, configure the App Store and Play Store apps with their matching identifiers and credentials. Import the products.

For this example, create an entitlement called `premium` and attach both stores’ corresponding products. Add the products to packages in an offering with the identifier `default`. Configure and publish a paywall for that offering.

The offering determines what the customer sees. The entitlement tells you what access a purchase provides. If your existing web billing system is separate, your backend needs to consider that subscription too.

Follow [Despia’s RevenueCat setup](https://setup.despia.com/payments/revenuecat/introduction). Enable **App > Settings > Integrations > RevenueCat** and enter the iOS and Android public SDK keys in their respective fields. Install fresh native builds. Keep private store credentials out of your v0 project.

## Open the paywall from your Next.js pricing page

Run `npm install despia-native` with NPM. In the Client Component that owns your Upgrade button, import the SDK.

```javascript
import despia from 'despia-native'
```

Use your signed-in customer’s stable, opaque account ID as `userId`. In the existing click handler, after checking access, call the paywall directly.

```text
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia && userId) {
  despia('revenuecat://launchPaywall?external_id=' +
    encodeURIComponent(userId) + '&offering=default')
}
```

Replace `default` if you chose another offering identifier. Keep your browser checkout separate. On older native builds, confirm [command support](https://setup.despia.com/payments/revenuecat/reference) before exposing this action.

## What should happen after purchase?

Closing the paywall doesn’t prove a purchase. Refresh access through your backend using the authenticated account and [verify the entitlement on the server](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check). A client-supplied ID alone cannot authorize a protected Next.js route.

Test these accounts in the stores’ test environments before release.

| Customer | Expected result |
| --- | --- |
| Existing web subscriber | Signs in and sees the benefits already paid for |
| New customer who cancels | Returns to the free experience |
| New subscriber | Keeps premium access after a fresh sign-in |
| Returning store customer | Can reach Restore Purchases from settings |

For the last case, configure RevenueCat Customer Center and [add a restore action](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). Then switch accounts on the same phone. Check that the previous customer’s protected data disappears.
