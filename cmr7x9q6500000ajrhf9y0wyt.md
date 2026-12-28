---
title: "Base44 Push Notifications Not Working? Check the Build"
seoTitle: "Base44 Push Notifications Not Working? Check the Build"
seoDescription: "Diagnose missing Base44 push notifications on iOS and Android. Check the installed build, device permissions and OneSignal subscription in Despia."
datePublished: 2026-07-05T15:04:37.593Z
cuid: cmr7x9q6500000ajrhf9y0wyt
slug: base44-push-notifications-the-native-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4e11c88d-65d6-4138-9fe9-10b2d915ee93.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4e11c88d-65d6-4138-9fe9-10b2d915ee93.png
tags: firebase, ios, android, webview, push-notifications, pwa, onesignal, appstore, googleplay, base44

---

Can Base44 send native push notifications? Yes. To diagnose a missing notification, start by checking whether the phone is running a browser installation, a Base44 store build or a Despia build with OneSignal.

Use the [installed Despia build](https://despia.com/) for this check. If a test from the OneSignal dashboard reaches the subscription but your Base44 action fails, record the backend response without including the API key. A successful request and a delivered notification are separate events.

If you still need an installed build, [connect Base44 to Despia and prepare the App Store and Google Play releases](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## Where to look for the subscription

For a [Base44 store build](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores), confirm that push was enabled when generating files. Check the APNs key on iOS or the Firebase project on Android. Install the updated build before retesting.

For web push, verify browser support and site permission. On iPhone, test from the installed Home Screen web app. Permission granted there doesn’t register a separate store app.

For Despia, check the app ID and subscription in OneSignal. Send to one test device directly. If that works but sending by account fails, check how you link the subscription to the user.

## The Capacitor route, and its real cost

The "wrap it in Capacitor" advice is legitimate. Capacitor gives you a full native iOS and Android project, and you can install a native push plugin and wire it in. That is why the commenter added that it can be done, but requires professional help. The help is not optional flavor. You are taking on a second native project alongside your Base44 app, installing and linking a native push SDK, and debugging the class of failures that come with it: plugin linking errors, native build config, and white screens that only show up in the native build. For someone who built on Base44 specifically to avoid that, it is a long way around.

## The Despia difference: native push is already in the runtime

The Despia build includes native OneSignal integration. You still need to configure APNs and Firebase credentials in OneSignal and connect the correct OneSignal app to your build.

Because the SDK is already in the binary, the device registers with OneSignal automatically at launch. You link the signed-in user to their device with one call, on every authenticated load:

On a current build, verify the device subscription first, then use [signed `onesignal://login`](https://setup.despia.com/native-features/onesignal/reference#jwt-verified-identity) for customer targeting. Keep the token signing key on your server. The helper below covers an older build with legacy login only.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')

// Link the signed-in user to this device on every authenticated load.
function linkPushUser(userId) {
  if (isDespia) {
    // Legacy unsigned login only
    despia(`setonesignalplayerid://?user_id=${encodeURIComponent(userId)}`)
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

Automatic device registration and customer identity are separate. If you disabled automatic registration, follow the [permission setup](https://setup.despia.com/native-features/onesignal/reference) for your custom prompt. Restore the signed-in identity when a new session starts.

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

[Read the OneSignal setup in the docs](https://setup.despia.com/native-features/onesignal/introduction) or [start building at despia.com](https://despia.com/).
