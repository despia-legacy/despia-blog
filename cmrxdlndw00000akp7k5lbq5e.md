---
title: "Turn a Vue Web App Into an iOS and Android App"
seoTitle: "Turn a Vue Web App Into an iOS and Android App"
seoDescription: "Turn a Vue web app into an iOS and Android app with Despia. Check nested routes, install the NPM package and call a native feature from a Vue button."
datePublished: 2026-07-23T10:36:02.099Z
cuid: cmrxdlndw00000akp7k5lbq5e
slug: turn-a-vue-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2ffd6b94-4c0d-4954-b22e-6cddc0fae5c7.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2ffd6b94-4c0d-4954-b22e-6cddc0fae5c7.png
tags: vuejs, webview, vue, webapp, pwa, vue3

---

Your Vue app can use the same components and Vue Router routes on the web, iPhone and Android. With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-vue-web-app-into-a-mobile-app&utm_content=home_1), you publish the Vue project to your host and build the two store apps from its URL.

## Which Vue route should open when someone taps the icon?

[Open Studio](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-vue-web-app-into-a-mobile-app&utm_content=studio_1), create your project and paste the published HTTPS address into **Dynamic App Store Source**. For a team inbox you might use `https://example.com/inbox`. Start with the shared inbox route so each person sees their own messages after signing in.

Using [Vue Router history mode](https://router.vuejs.org/guide/essentials/history-mode.html)? Open the inbox directly in a new browser tab. If it works only after clicking a link from the homepage, fix the server fallback for client routes. If you use hash history, keep the hash in the URL. A Nuxt server should continue handling its own routes.

Set the name, icon and identifiers for iOS and Android. There’s no Vue plugin required to reach the first installation.

## Install the Vue app on your test phones

**iPhone**. Use [Apple setup in Despia](https://setup.despia.com/deployment/apple-ios/automatic) to register the bundle identifiers and make an App Store Connect record. Open **Publish → iOS → Build Settings → Add Development Team**. Upload your [App Manager key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) with its Key ID and Issuer ID. Publish the iOS build, assign it to an internal group after processing and invite an eligible team member to install via TestFlight.

**Android**. Copy the package from **Project → Android → Bundle ID** into Play Console for registration. Create the listing. In **Publish App → Google Android**, an APK lets you install directly. For the Play Store [generate a signed AAB](https://setup.despia.com/deployment/google-android/automatic). Upload that file to an internal testing release, complete Play signing, roll it out and share the opt-in link with your testers.

## Check navigation and submit

Open a conversation and return to the list. Sign out and sign in as a second user. If Vue caches the inbox view with KeepAlive, verify the previous account’s messages disappear. A reviewer needs a test mailbox with something to open.

1. Add screenshots of the inbox and conversation, reviewer credentials and privacy disclosures to both listings.
2. In App Store Connect select the tested build, choose **Add for Review** and [send it to Apple](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/) with **Submit for Review**.
3. Finish Data safety and App access in Play Console. Complete any [required closed test](https://support.google.com/googleplay/android-developer/answer/14151465). When eligible, use the tested bundle for a [production release](https://support.google.com/googleplay/android-developer/answer/9859348) and send pending changes for review.

## Optional — add touch feedback to your Vue button

If this is part of your launch, try it in the installed builds before submission.

## Where does the SDK go?

Run `npm install despia-native` in the Vue frontend package. Import the SDK in the component script that owns the button.

```javascript
import despia from 'despia-native'
```

When a button opens a menu, test cancellation as well as selection. The [Vue action sheet example](https://blog.despia.com/vue-mobile-app-native-action-sheet) shows how to change the visible label without changing the value that your component receives.

## Test the native connection

Use the existing `@click` action. Keep browser-only setup in the mounted lifecycle if the app also renders on a server.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('lighthaptic://')
```

If your page uses [KeepAlive](https://vuejs.org/guide/built-ins/keep-alive.html), navigate away and return before testing again. Check that one tap still produces one request. For actions that return a result, the [Vue NFC example](https://blog.despia.com/vue-js-nfc-mobile-app) shows how to decide which view should receive the callback.

Reopen the Vue route after a selection. If feedback repeats when the cached component becomes active, trace the event that sent the command. Check the [haptic patterns](https://setup.despia.com/native-features/haptic-feedback) and [test your Vue project in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-vue-web-app-into-a-mobile-app&utm_content=home_2).

## Take a Vue account screen from sign-in to upgrade

Let customers [sign in with Apple](https://blog.despia.com/vue-js-apple-login-native-sign-in) or [use their Google account](https://blog.despia.com/vue-js-google-login-native-sign-in). Check that the same person reaches the right account after switching between routes. If you sell a digital plan, [connect Vue to RevenueCat](https://blog.despia.com/how-to-get-vue-in-app-purchases-approved) and verify the purchase on that account.

For account alerts, [set up OneSignal in Vue](https://blog.despia.com/vue-js-push-notifications-with-onesignal-native). Sign out and switch users on the same phone before trying a second notification.
