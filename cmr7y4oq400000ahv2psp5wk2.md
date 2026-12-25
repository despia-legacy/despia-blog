---
title: "How to Add Native OneSignal Push to a Lovable Web App"
seoTitle: "How to Add Native OneSignal Push to a Lovable Web App"
seoDescription: "Connect a Lovable notification inbox to native OneSignal push with Despia. Test account targeting, a notification tap and the signed-out return path."
datePublished: 2026-07-05T15:28:42.050Z
cuid: cmr7y4oq400000ahv2psp5wk2
slug: lovable-push-notifications-with-onesignal-native
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/86a0ae85-85ff-41df-8af0-f097f84f5c10.png
tags: webview, push-notifications, onesignal, lovable

---

If Lovable has already built a notification inbox, you can keep it and add native push delivery to the iOS and Android versions with Despia.

## Give Lovable two separate jobs

> Keep each user’s inbox behind the existing access checks. Only add a manual permission button if automatic registration is disabled. Send a test notification from a backend action to the current account only. Never expose provider credentials to the page.

Use your published [Lovable web project](https://setup.despia.com/platform-support/lovable) in Despia. Configure OneSignal before generating the native builds. The editor preview can show the inbox while the installed app tests delivery.

## Check what happens on a tap

Choose a test message with a destination inside the app. If it opens the homepage, review the [Lovable deep link setup](https://blog.despia.com/lovable-deep-links). If a signed-out person follows the link, validate the intended route and check account access after login. Avoid putting sensitive message content on the lock screen.

## Request permission from the phone

Ask Lovable to keep a previously declined request from running automatically on the next visit.

Install the NPM package with `npm install despia-native`. Import it once in the client file that owns this action.

```javascript
import despia from 'despia-native'
```

Despia requests permission at launch by default. Skip this call unless you disabled automatic registration in the Despia dashboard. Only in that custom setup, put the following inside your opt-in button. See the [registration settings](https://setup.despia.com/native-features/onesignal/reference) before testing.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('registerpush://')
```

## Where should the send action run?

Ask Lovable to show you the server-side action that sends the notification. It should use the signed-in account to decide which recipients the caller may contact. Keep the OneSignal REST credential on the backend. For targeted delivery, [verify the customer identity](https://setup.despia.com/native-features/onesignal/reference) before testing private notifications.

Use [the native setup checklist](https://blog.despia.com/web-app-push-notifications-with-onesignal-native) to confirm delivery and [build your Lovable mobile app](https://despia.com/).
