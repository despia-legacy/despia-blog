---
title: "Build a Lovable Mobile App From Your Published URL"
seoTitle: "Build a Lovable Mobile App From Your Published URL"
seoDescription: "Build a Lovable mobile app with Despia using the published URL. Check sign-in, test an SDK call from the existing interface and prepare store listings."
datePublished: 2026-07-05T09:58:20.109Z
cuid: cmr7mbu0x00010akg8mmyg93r
slug: convert-lovable-to-a-mobile-app-for-ios-and-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/727b4996-3d8e-49e1-bd85-c26ca3772a60.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/727b4996-3d8e-49e1-bd85-c26ca3772a60.png
tags: webview, capacitor, web-to-app, wrapper, lovable, vibe-coding, website-to-app, pwa-builder, webnative, webview-wrapper

---

Which Lovable URL goes into your mobile app? Use the address you want customers to open every time they tap the icon. [Despia](https://despia.com/) uses that URL for both the iOS and Android builds.

## Pick the page that should open first

Publish in Lovable and copy the published URL. [Start a Despia project](https://v3.despia.com/) and put it into **Dynamic App Store Source**. Here’s how to decide between three links you might have for one appointment app.

| Address | What happens on launch |
| --- | --- |
| `https://example.com` | Opens the homepage, which may be a marketing site |
| `https://example.com/book` | Starts a booking for the current customer |
| `https://example.com/book/confirmation/123` | Tries to open a specific booking that another customer shouldn’t see |

For this example choose the second URL. Try it in a fresh browser. If it requires a login, make sure you return to the booking page after signing in. [See the Lovable integration](https://setup.despia.com/platform-support/lovable).

## Install and publish the booking app

Choose the icon, name, iOS bundle ID and Android package. Configure any optional native features you plan to include before the last test.

1. [Create the iOS identifiers and App Store Connect record](https://setup.despia.com/deployment/apple-ios/automatic). Open **Publish → iOS → Build Settings → Add Development Team**, [connect your App Manager key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) and publish the iOS build. Assign it to an internal TestFlight group and invite an eligible tester once it’s processed.
2. Register the Android package in Play Console using **Project → Android → Bundle ID**. Create your listing. In **Publish App → Google Android** choose APK to install directly or [choose AAB for Play](https://setup.despia.com/deployment/google-android/automatic). Upload the signed AAB to Internal testing, complete signing, roll out to the test group and install through Play.
3. Reserve a test appointment on iPhone and open the same account on Android. Verify you can find the reservation and cancel it. Provide a sample appointment for reviewers. Include screenshots and privacy answers.
4. In App Store Connect attach the tested build, choose **Add for Review** and [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). In Play Console complete App access, Data safety and [required testing](https://support.google.com/googleplay/android-developer/answer/14151465). Use the tested bundle in a [production release](https://support.google.com/googleplay/android-developer/answer/9859348) and submit the pending changes.

## Optional — confirm the reservation with a tap

> Read <https://setup.despia.com/native-features/haptic-feedback>. Install despia-native from NPM and find the existing booking confirmation handler. In the installed Despia app, give a success haptic only when the booking API confirms the reservation. Preserve the confirmation text in all browsers.

In the client component, import the SDK.

```javascript
import despia from 'despia-native'
```

In the success branch, after the server accepts the reservation, add these lines.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('successhaptic://')
```

Try booking a slot that’s already taken. You should see the error without a success tap.

For a booking confirmation that customers can reopen later, [add a Lovable deep link](https://blog.despia.com/lovable-deep-links) to the reservation and [send an order update with OneSignal](https://blog.despia.com/lovable-push-notifications-with-onesignal-native). Test the link after signing out.
