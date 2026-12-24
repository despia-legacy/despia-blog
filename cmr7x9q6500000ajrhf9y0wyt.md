---
title: "Base44 Push Notifications Not Working? Check Your Mobile Build"
seoTitle: "Base44 Push Notifications Not Working? Check Your Mobile Build"
seoDescription: "Diagnose missing Base44 push notifications on iOS and Android. Check the installed build, device permissions and OneSignal subscription in Despia."
datePublished: 2026-07-05T15:04:37.593Z
cuid: cmr7x9q6500000ajrhf9y0wyt
slug: base44-push-notifications-the-native-fix
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/5b2a59f5-a2a3-43d7-bb17-7b5c18b5160a.png
tags: firebase, ios, android, webview, push-notifications, pwa, onesignal, appstore, googleplay, base44

---

Can Base44 send native push notifications? Yes. To diagnose a missing notification, start by checking whether the phone is running a browser installation, a Base44 store build or a Despia build with OneSignal.

## Where to look for the subscription

For a [Base44 store build](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores), confirm that push was enabled when generating files. Check the APNs key on iOS or the Firebase project on Android. Install the updated build before retesting.

For web push, verify browser support and site permission. On iPhone, test from the installed Home Screen web app. Permission granted there doesn’t register a separate store app.

For Despia, check the app ID and subscription in OneSignal. Send to one test device directly. If that works but sending by account fails, check how you link the subscription to the user.

## The Capacitor route, and its real cost

The "wrap it in Capacitor" advice is legitimate. Capacitor gives you a full native iOS and Android project, and you can install a native push plugin and wire it in. That is why the commenter added that it can be done, but requires professional help. The help is not optional flavor. You are taking on a second native project alongside your Base44 app, installing and linking a native push SDK, and debugging the class of failures that come with it: plugin linking errors, native build config, and white screens that only show up in the native build. For someone who built on Base44 specifically to avoid that, it is a long way around.

## The Despia difference: native push is already in the runtime

The Despia build includes native OneSignal integration. You still need to configure APNs and Firebase credentials in OneSignal and connect the correct OneSignal app to your build.

Because the SDK is already in the binary, the device registers with OneSignal automatically at launch. You link the signed-in user to their device with one call, on every authenticated load:

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

// Link the signed-in user to this device on every authenticated load.
function linkPushUser(userId) {
  if (isDespia) {
    despia(`setonesignalplayerid://?user_id=${userId}`)
  }
}
```

Check whether push is actually enabled, and send the user to settings if it is not:

```javascript
async function ensurePushEnabled() {
  if (!isDespia) return

  const res = await despia('checkNativePushPermissions://', ['nativePushEnabled'])
  if (!res.nativePushEnabled) {
    despia('settingsapp://')
  }
}
```

Then send from your backend, targeting the same user ID you linked:

```javascript
// Backend: target the user by the external ID you linked on the client.
await fetch('https://onesignal.com/api/v1/notifications', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Basic YOUR_REST_API_KEY',
  },
  body: JSON.stringify({
    app_id: 'YOUR_ONESIGNAL_APP_ID',
    include_external_user_ids: [userId],
    headings: { en: 'Title' },
    contents: { en: 'Message body' },
  }),
})
```

This is APNs on iOS and FCM on Android under the hood, the native path, reached from your existing Base44 JavaScript.

## Setup, start to finish

1.  Create a OneSignal app and choose Native iOS and Native Android as the platforms.
    
2.  Upload your Apple `.p8` Auth Key for iOS, and your Firebase credentials for Android.
    
3.  Copy your OneSignal App ID.
    
4.  In Despia, open App > Settings > Integrations > OneSignal, paste the App ID, then build.
    

The [full OneSignal setup is in the docs](https://setup.despia.com/native-features/onesignal/introduction), including the permission check, deep linking from a notification, and segmentation.

## The one thing people get wrong

The mistake is not a missing register step. Registration is automatic, so anything telling you to hand-roll a `registerpush://` call is wrong and does nothing. The real requirement is calling `setonesignalplayerid://` on every authenticated load. Link the user once at signup and never again, and a reinstall or a new device leaves OneSignal with no external ID to target, so your backend sends land nowhere. Treat it like an identify call: run it whenever you know who the user is.

## The three paths, side by side

|  | Base44 web / Firebase push | Base44 + Capacitor wrap | Base44 + Despia |
| --- | --- | --- | --- |
| Works on Android | Yes | Yes | Yes |
| Works on iOS App Store app | No, needs a Safari home-screen PWA | Yes, once wired | Yes, native |
| Projects to maintain | Web app only | Web app plus a native project | Web app only |
| Native push SDK | None available in the WebView | You install and link it | Built into the runtime |
| Setup | Browser permission and service worker | Native plugin and platform setup | OneSignal project and configured build |

## When each path is right

Use Base44’s built-in notifications when they cover your needs. Choose Despia when you want a OneSignal audience you can manage across your mobile builds. [See the credential setup](https://blog.despia.com/base44-push-notifications-done-natively).

## Get push working on the app you already built

Keep the Base44 app. Despia ships it to the App Store and Google Play as a native binary, gives it native OneSignal push and 50+ other device features through one JavaScript call, and updates the web layer over the air without a resubmission.

[Read the OneSignal setup in the docs](https://setup.despia.com/native-features/onesignal/introduction) or [start building at despia.com](https://despia.com).