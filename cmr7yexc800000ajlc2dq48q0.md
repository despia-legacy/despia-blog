---
title: "Set Up Native OneSignal Push in a WebView Mobile App"
seoTitle: "Set Up Native OneSignal Push in a WebView Mobile App"
seoDescription: "Set up native OneSignal push notifications in a WebView app with Despia. Test phone delivery, permission requests and verified account targeting."
datePublished: 2026-07-05T15:36:39.779Z
cuid: cmr7yexc800000ajlc2dq48q0
slug: web-app-push-notifications-with-onesignal-native
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/77a5b327-2255-4500-a43e-4deda47d3416.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/77a5b327-2255-4500-a43e-4deda47d3416.png
tags: website, webview, webapp, push-notifications, onesignal

---

If your website already sends web push, you may wonder whether those subscriptions carry into an installed WebView app. Set up the native delivery channel separately.

After configuring OneSignal, [install and publish the WebView app with Despia on both platforms](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one).

## Connect the right apps

Create or select your OneSignal app. Configure Apple Push Notification service credentials for the iOS bundle and Firebase Cloud Messaging for the Android project. Check the production app identifiers before connecting OneSignal in Despia. Generate and install the mobile build with those settings.

## Where do the keys go?

1. In OneSignal, configure the native iOS and Android platforms for your app. Web Push alone won’t configure delivery to the native builds.
2. On Apple Developer, enable Push Notifications for the app’s identifier. Set up the OneSignal notification service extension identifier using the app’s bundle ID followed by `.OneSignalNotificationServiceExtension`. Check the [extension and App Group steps](https://setup.despia.com/native-features/onesignal/introduction) for rich media and delivery metrics.
3. Supply the APNs key, Key ID, Team ID and matching bundle information in the iOS platform settings in OneSignal. Keep the private key out of the web app.
4. For Android, check the Firebase project and package name against the installed app. Complete OneSignal’s current Firebase Cloud Messaging configuration using the credentials requested by its Android setup screen.
5. In OneSignal, open **Settings → Keys & IDs**. In Despia, go to **App → Settings → Integrations → OneSignal**, enable it and enter the OneSignal App ID. Keep the REST API key on your backend.
6. Build and install the updated app. Changing the OneSignal configuration in the editor can’t add the missing native SDK to a copy already on your phone.

## Split the first test by platform

If an Android test works but the iPhone receives nothing, check the Apple configuration before changing the app’s shared user mapping. If the reverse happens, verify the Android project and delivery credentials. When both devices receive a direct test, move to account targeting.

## Test delivery before targeting an account

First send a test message to one opted-in device from OneSignal. If the phone receives it but an account-targeted message fails, the likely problem is identity mapping. If the phone receives nothing, check system permissions, the subscription record and the platform credentials before changing your login code.

## What happens after sign-in?

Use an external ID belonging to the signed-in customer. With identity verification, your backend issues the short-lived token. Register `window.oneSignalEvent` before login. A submitted request can still need a token refresh. Test account switching as well as the first login.

## Request permission from the phone

Run this after explaining what users can expect to receive. Leave the app usable if they decline.

Install `despia-native` with NPM (`npm install despia-native`). Import once in the client file that owns the custom opt-in action. Keep the default registration path separate.

```javascript
import despia from 'despia-native'
```

Check the dashboard before adding a permission button. Despia registers automatically at launch by default. Use this button handler only if you disabled [automatic registration](https://setup.despia.com/native-features/onesignal/reference) in Despia.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('registerpush://')
```

Permission and account identity are separate. For targeted delivery, follow the [verified OneSignal login and logout flow](https://setup.despia.com/native-features/onesignal/reference). Never put a signing key or a send credential in browser JavaScript.

Test on the installed build using a harmless message. Check [how your app routes incoming links](https://setup.despia.com/native-features/deeplinking).

## Connect an opted-in device to an account

First identify the correct OneSignal app for the installed build. The public app ID used for configuration is different from the private credential your server uses to send notifications. Keep development and production audiences separate.

On builds supporting OneSignal identity verification, have an authenticated backend endpoint return `externalId` and a short-lived `jwt` for the current account. Register the native callback before signing in. This diagnostic records only the event and its status.

```javascript
window.oneSignalEvent = event => {
  console.log(event.type, event.status)
}
```

In your existing signed-in path, use the two values supplied by your server and the SDK import above. Run this after restoring the session on a reload too.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const params = new URLSearchParams({ user_id: externalId, jwt })
if (isDespia) despia('onesignal://login?' + params)
```

A `submitted` response means the request reached the OneSignal SDK. For `jwtInvalidated`, request a fresh token for that session. Inside that event’s branch, use the refreshed `jwt` and the original event’s session ID.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const params = new URLSearchParams({ jwt, session_id: event.session_id })
if (isDespia) despia('onesignal://updatejwt?' + params)
```

During sign-out, disconnect the account from notifications. Wait for the logout callback before navigating away.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('onesignal://logout')
```

Test a second account on the same phone before enabling enforcement for every user. Older builds using unsigned identity need a migration path. Keep the [OneSignal reference](https://setup.despia.com/native-features/onesignal/reference) open for the supported callback states.

## When the phone receives the message but opens the wrong page

Send one notification with a simple internal path you already support. Test it from a cold start and again while the app is open. If the destination is correct only in the second case, inspect when your router finishes loading and when the account becomes available. See the [Vue routing example](https://blog.despia.com/vue-js-push-notifications-with-onesignal-native) or the [React account lifecycle](https://blog.despia.com/react-push-notifications-with-onesignal-native).

Start with [OneSignal setup in Despia](https://setup.despia.com/native-features/onesignal/introduction). You can [build and test the mobile app with Despia](https://despia.com/) using your published project.
