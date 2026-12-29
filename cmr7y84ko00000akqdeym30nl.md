---
title: "React Web App Push Notifications With OneSignal"
seoTitle: "React Web App Push Notifications With OneSignal"
seoDescription: "Add native OneSignal notifications to React DOM with Despia. Separate permission requests from login and test delivery after switching accounts."
datePublished: 2026-07-05T15:31:22.608Z
cuid: cmr7y84ko00000akqdeym30nl
slug: react-push-notifications-with-onesignal-native
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d9633ab5-ab2a-4877-a641-25756fddb32e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d9633ab5-ab2a-4877-a641-25756fddb32e.png
tags: react, reactjs, webview, push-notifications, onesignal

---

If your React mobile app keeps asking for notifications during sign-in, separate the permission button from the work that identifies the customer.

In [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=react-push-notifications-with-onesignal-native&utm_content=home_1), decide whether the native build or your React screen will ask for permission. If you want a customer to choose reminders on the schedule screen, configure manual prompting before wiring the button below.

For an installed push test, [take your React app through TestFlight and Google Play](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app) with Despia.

## What belongs in the React component?

The settings screen explains why notifications are useful. In the manual registration flow, a tap requests permission. Account initialization connects OneSignal to the signed-in user. Keep those paths separate so a re-render can refresh account state without requesting permission again.

## What belongs outside the route?

A persistent owner should handle native account events. In development, [Strict Mode](https://react.dev/reference/react/StrictMode) can repeat effect setup. Confirm that mounting and unmounting the screen doesn’t duplicate a subscription handler.

Sign out on a test phone and wait for the native logout callback. Sign in as a different test user. Send a harmless message to the first account only. If it still appears on that phone, check the external ID mapping and whether the previous logout completed.

## Request permission from the phone

Attach this to the existing React settings button. Keep it out of the component render path.

Install `despia-native` with NPM (`npm install despia-native`). Import once in the React settings screen. Keep the permission request inside a deliberate tap.

```javascript
import despia from 'despia-native'
```

Avoid prompting from a React effect that might run a second time. With **Automatic Prompt** enabled, Despia can ask at launch when the device is eligible. To control the timing from React, turn that setting off in Studio and install a new native build. See the [manual registration steps](https://setup.despia.com/native-features/onesignal/reference).

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('registerpush://')
```

## How do I test the timing with Cursor or Codex?

Ask your coding assistant to list every call to `registerpush://` and identify which ones run during render, sign-in, route changes or a button tap. Review that list before changing the code.

On a test device where a permission request is still available, open Settings in your app, leave the screen and return. In manual mode the app should wait for your tap. If a notification arrives but opens the wrong page, [test the notification destination](https://blog.despia.com/push-notification-deep-linking-in-a-webview-app) separately. Requesting permission again won’t change the route.

## What can React safely remember?

Keep the permission status separate from your account ID. On a shared phone, the OS can still allow notifications after one customer logs out. Clear the old customer’s UI state and wait for the [OneSignal logout result](https://setup.despia.com/native-features/onesignal/reference) before linking the next one. Check the [platform credentials](https://blog.despia.com/web-app-push-notifications-with-onesignal-native) only if delivery fails for both customers.

[Connect your React project to Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=react-push-notifications-with-onesignal-native&utm_content=home_2) and verify the result with two separate test accounts.
