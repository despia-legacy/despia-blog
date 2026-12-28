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

If you built your web app in Lovable, you can put it on the App Store and Google Play with [Despia](https://despia.com/) and keep editing the same website in Lovable. Your customers can use their existing accounts. You can try the first build before adding any JavaScript.

## Connect the app you published in Lovable

Publish the web project in Lovable. Copy the HTTPS address your customers use. [Create a project in Despia Studio](https://v3.despia.com/) and paste it into **Dynamic App Store Source**. If the homepage sells the product and `/dashboard` opens it, use the dashboard URL. Open it in a private tab and make sure signing in brings you back there.

Follow [Despia’s Lovable setup](https://setup.despia.com/platform-support/lovable). Add your name and icon, then choose the iOS bundle ID and Android package name. If your launch includes a subscription, configure the store products and RevenueCat below before the final build.

## How do I get my Lovable app on Google Play?

1. Copy the package name from **Project → Android → Bundle ID** in Despia. Register it in Play Console and create your app using that identity.
2. Open **Publish App → Google Android**. An APK lets you try the dashboard directly on your phone. For Play, [build and download a signed AAB](https://setup.despia.com/deployment/google-android/automatic).
3. Create an internal testing release in Play Console. Upload the bundle, complete signing, add testers and roll out the test. Send the opt-in link. Sign in from the Play installation with an account you already use on the website.
4. Complete the listing, app access and Data safety forms. Meet any [closed testing requirement](https://support.google.com/googleplay/android-developer/answer/14151465). When production is available, [select the tested bundle for production](https://support.google.com/googleplay/android-developer/answer/9859348), choose distribution countries and send the changes for review.

## How do I submit the same Lovable project to Apple?

[Register the Apple identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and create an App Store Connect record using the main bundle ID. Under **Publish → iOS → Build Settings → Add Development Team**, connect the [App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) using its .p8 file, Key ID and Issuer ID. Never paste the key into Lovable chat.

Choose **Publish App** for iOS. After processing, assign the build to an internal TestFlight group. Invite an eligible tester to install it and open the same account. Check that a paying customer sees the correct plan after signing in.

Add screenshots, privacy details, reviewer access and the tested build to your iOS listing. If your first subscription is part of this submission, include it with the app for review. Click **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

## Optional — sell a subscription inside the installed app

If you already have an Upgrade button in Lovable, here’s how to connect it to mobile purchases before submitting.

## Give Lovable the current documentation

Optionally open [Lovable Connectors](https://lovable.dev/dashboard?connectors), choose **Add custom → MCP server**, enter `https://setup.despia.com/mcp`, select **No authentication** and add the server. The [Despia documentation connection](https://setup.despia.com/lovable/connect-mcp) helps Lovable look up calls. You can also give it the links directly.

> Read https://setup.despia.com/payments/revenuecat/introduction and https://setup.despia.com/payments/revenuecat/reference. Find the existing upgrade page and identify the stable account ID used after sign-in. Install despia-native from NPM. Keep the web checkout on the website. On the installed build, show a native paywall for the current offering. Show a retry if customer information is unavailable. Do not grant premium access from a button tap.

## Connect the products before you test checkout

Create your subscriptions in the relevant store consoles. Connect the store apps in RevenueCat. Associate the products with your entitlement, add packages to an offering and configure its paywall. Make it the current offering if you plan to use the call below.

Follow [the Despia RevenueCat setup](https://setup.despia.com/payments/revenuecat/introduction) for the platform configuration and install a new native build with the integration. Verify the signed-in customer matches your billing identity before opening the paywall. Keep secret API keys on the server.

## Wire the existing upgrade button

If you work from the synced repository, run `npm install despia-native` in the web package. Add the import once at the top of the client module.

```javascript
import despia from 'despia-native'
```

In the current button’s click handler, use this branch. Keep the existing website checkout inside the else block. This prevents a tap from opening two payment screens.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) {
  despia('revenuecat://launchPaywall')
} else {
  // Keep your existing browser checkout here.
}
```

If Lovable generated a link with an `href`, use a button for the mobile action so browser navigation cannot also fire.

## Show the plan after checkout

For a React account page, import `useState` from React and declare `const [plan, setPlan] = useState('Checking…')` at the top of the component. Render `<p role="status">{plan}</p>` inside its mobile section. Register this listener once in your persistent account view after customer identification. Reuse your billing listener if one exists.

```javascript
window.onRevenueCatCustomer = customer => {
  const active = customer?.entitlements?.active
  if (!customer?.ok || !Array.isArray(active)) {
    setPlan('Plan unavailable. Try again.')
    return
  }
  setPlan(active.includes('premium') ? 'Premium' : 'Free')
}
if (navigator.userAgent.toLowerCase().includes('despia')) {
  despia('revenuecat://customer')
}
```

Repeat the customer read after purchase or restoration and when the user requests a retry. Replace `premium` with your entitlement ID. Here’s an illustrative subset of a successful response.

```json
{"ok":true,"entitlements":{"active":["premium"]}}
```

The label reads **Premium** because `customer.entitlements.active` contains the entitlement. A dismissed sheet alone proves nothing about payment. Check access separately on the backend before returning paid content. If you also sell physical goods, decide the checkout for each item under the applicable store rules. Don’t send the whole cart through the subscription button.

## How can customers get back to the right screen?

If a member receives a link to a paid lesson, [open that lesson in the Lovable mobile app](https://blog.despia.com/lovable-deep-links). Try it signed out. After login, verify the member’s access before showing the content.

For a new lesson alert, [connect OneSignal to Lovable](https://blog.despia.com/lovable-push-notifications-with-onesignal-native). If subscribers also need to study without a connection, [plan what the app saves offline](https://blog.despia.com/lovable-offline-mode-service-workers-and-local-data) and check what happens when someone changes accounts.

## Test both releases

1. On the website, verify the existing checkout still opens.
2. In TestFlight and your Google Play test track, open the native sheet. Check the localized price and billing period. Cancel before trying a sandbox purchase.
3. Complete a test purchase. Confirm the plan badge changes, reopen the app and test [restoration](https://blog.despia.com/lovable-restore-purchases-fix-guideline-3-1-1) with the same account.
4. Switch to a free test account. Confirm that the original account’s badge clears and the protected action is denied.

When both test builds work, follow the [iOS submission guide](https://setup.despia.com/deployment/apple-ios/automatic) and [Android release guide](https://setup.despia.com/deployment/google-android/automatic). Include the steps to find your paywall and restore option in the review information.
