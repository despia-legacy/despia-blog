---
title: "Base44 Push Notifications with OneSignal (Native)"
seoTitle: "Base44 Push Notifications with OneSignal (Native)"
seoDescription: "Base44 push notifications, done natively: full OneSignal, Apple, and Firebase setup with Despia, then link users and send from your backend."
datePublished: 2026-07-05T15:21:41.647Z
cuid: cmr7xvoc700000ako0ha18s7d
slug: base44-push-notifications-with-onesignal-native
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bd4ac334-5d8d-46f9-852e-60e48b7c1e02.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bd4ac334-5d8d-46f9-852e-60e48b7c1e02.png
tags: webview, push-notifications, onesignal, base44

---

If your Base44 backend needs to send a notification through OneSignal, first check which build your customers installed. Base44 has its own [push service](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores). This guide uses the OneSignal SDK in a Despia build so your backend can address signed-in users through OneSignal.

When you [build the Base44 project with Despia](https://despia.com/), test an account change on one device. Sign out of account A and sign in as B. Send a harmless test to A using your backend. If it appears on B’s phone, stop sending private alerts and check the identity transition.

For a first notification on a real installation, [build the Base44 app for both stores](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) with Despia.

## Choose the right subscription

A browser subscription belongs to the browser installation. For this native flow, open your Despia app on the test phone, allow notifications and look for its mobile subscription in OneSignal before sending from your server.

## The full setup: OneSignal, Apple, Firebase, Despia

Most of this is one-time credential wiring. Do it in order, each step feeds the next.

### Create the OneSignal app

1.  Sign up at onesignal.com and create an app. It is free up to 10,000 subscribers, so it does not gate early work.
    
2.  When it asks for platforms, pick Native iOS and Native Android. Do not choose Web Push, even though your Base44 code is web. Despia ships a native binary, so it needs the native platforms.
    

### iOS: Apple Push Key and bundle IDs

3.  In Apple Developer, go to Certificates, Identifiers and Profiles, then Keys, and create a key with Apple Push Notifications service (APNs) enabled. Download the `.p8` (you get one download), and note its Key ID plus your Team ID from the top right of the account.
    
4.  Under Identifiers, open your core bundle id (for example `com.despia.myapp`) and enable the Push Notifications capability. Apple rejects registration without it, even with a valid key.
    
5.  Create a second bundle id for OneSignal's notification service extension: your core id with `.OneSignalNotificationServiceExtension` appended, so `com.despia.myapp.OneSignalNotificationServiceExtension`. Enable Associated Domains and Push Notifications on it. The name must be exact, Despia provisions this target at build time.
    
6.  Optional, for delivery metrics or rich push with images and buttons: create an App Group `group.com.despia.myapp.onesignal` and add it to both bundle ids. Basic push works without it.
    
7.  Back in OneSignal, open Settings, Push and In-App, Apple iOS. Upload the `.p8`, paste the Key ID, Team ID, and iOS bundle id, and save. OneSignal validates with Apple immediately.
    

### Android: Firebase

8. Register the same Android package name in Firebase. Check that the Firebase Cloud Messaging API is enabled. Create the service account JSON using [OneSignal’s instructions](https://documentation.onesignal.com/docs/en/android-firebase-credentials).
    
9. Upload that private JSON in the Android settings of your OneSignal project. Never put the service account key in client code. Confirm that the Firebase project matches the installed app.
    

### Keys and Despia

10.  In OneSignal, open Settings, Keys and IDs. Copy the OneSignal App ID for the client, and the REST API Key for your backend. The REST API Key stays on your server, never in client code.
     
11.  In the Despia Editor, open App, Settings, Integrations, OneSignal, add your OneSignal App ID in the iOS and Android fields (the same value in most setups), and save. Then trigger a fresh build. The OneSignal SDK and the notification service extension compile into the binary and are signed against the bundle ids you registered, so this cannot ship over the air.
     

Install the rebuilt app and verify its subscription in OneSignal. A backend request alone cannot establish that the installed build contains the integration.

## Link the device to your user

Despia registers the device with OneSignal at launch. Your job is to tell OneSignal which user this device belongs to, on every authenticated load, so you can target that user later by your own id.

For new Base44 builds, [verify identity with `onesignal://login`](https://setup.despia.com/native-features/onesignal/reference#jwt-verified-identity) using a backend-issued JWT. Check that the signed external ID matches the account you target from your Base44 function. The next snippet illustrates legacy unsigned login only.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

// link this device to your user on every authenticated load
function linkPush(userId) {
  if (!isDespia) return
  // Legacy unsigned login only
  despia(`setonesignalplayerid://?user_id=${encodeURIComponent(userId)}`)
}
```

The `user_id` you pass here becomes the user's `external_id` in OneSignal, and it is the exact value you target with `include_external_user_ids` when you send. Keep it stable, and keep it identical on both ends, or the send reaches no one.

## Ask for permission without nagging

Check whether push is actually enabled and, if not, send the user to their settings instead of blocking them.

```javascript
async function promptIfPushOff() {
  if (!isDespia) return
  const { nativePushEnabled } = await despia('checkNativePushPermissions://', ['nativePushEnabled'])
  if (!nativePushEnabled) despia('settingsapp://')  // opens this app's system settings
}
```

A quiet banner on load when push is off converts better than a hard gate.

## Send from a Base44 function

Sends run server-side so the REST API key stays private, and Base44 can run backend functions, which is where this belongs. Target the same id you linked.

```javascript
// server-side in a Base44 function, REST API key never ships to the client
async function sendPush(userId, title, message) {
  await fetch('https://onesignal.com/api/v1/notifications', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Basic ${ONESIGNAL_REST_API_KEY}`,
    },
    body: JSON.stringify({
      app_id: ONESIGNAL_APP_ID,
      include_external_user_ids: [userId],
      headings: { en: title },
      contents: { en: message },
    }),
  })
}
```

## Open the right screen when they tap

A notification is only useful if the tap lands the user somewhere specific. OneSignal carries a `data` object with each notification, and Despia reads three fields from it on tap. `path` updates the URL through the History API and fires a `popstate`, with no reload, which is what you want almost always. `metadata` is any JSON you attach to restore state. `url` is the legacy option that forces a full WebView reload, for when a reload is genuinely needed.

Send the deep link as part of the same backend call:

```javascript
// server-side in a Base44 function, send with a deep link
async function sendPush(userId, title, message, path, metadata) {
  await fetch('https://onesignal.com/api/v1/notifications', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Basic ${ONESIGNAL_REST_API_KEY}`,
    },
    body: JSON.stringify({
      app_id: ONESIGNAL_APP_ID,
      include_external_user_ids: [userId],
      headings: { en: title },
      contents: { en: message },
      data: { path, metadata },
    }),
  })
}

// deep link a user to their shipped order
sendPush(userId, 'Your order shipped', 'Tap to track it', '/orders/4567?tab=tracking', { orderId: 4567 })
```

That is all `path` needs. Despia updates the URL and fires `popstate`, and your router navigates on its own, so there is no client code for the common case. Add `window.onNotificationEvent` only when you send `metadata` and want to restore state, assigned outside the `isDespia` gate:

```javascript
window.onNotificationEvent = (payload) => {
  if (!payload.metadata) return
  // object from the REST API, string from the OneSignal dashboard
  const meta = typeof payload.metadata === 'string' ? JSON.parse(payload.metadata) : payload.metadata
  restoreState(meta)
}
```

The one exception is a router that ignores the synthetic `popstate`. If that is yours, navigate from `payload.path` in the same handler instead, but do not also lean on the automatic change, or you navigate twice.

The tap resolves from any app state: foreground changes the path immediately, background applies it once the WebView is shown, and a cold start buffers the payload until the page loads. It fires once per tap.

## Get it on the stores

Take your Base44 app to iOS and Android with native push already wired in. Code signing and submission run from the browser, no Mac and no CLI.

[See the setup docs at setup.despia.com](https://setup.despia.com/native-features/onesignal/introduction)

If your first notification never arrives, [check the installed Base44 build](https://blog.despia.com/base44-push-notifications-the-native-fix) before editing the message or its deep link.