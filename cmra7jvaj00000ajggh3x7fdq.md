---
title: "Push Notification Deep Linking in a WebView App"
seoTitle: "Push Notification Deep Linking in a WebView App"
seoDescription: "Set up push notification deep linking in a Despia WebView app with OneSignal. Test data.path, trace a cold start and fix taps that open the home screen."
datePublished: 2026-07-07T05:27:59.304Z
cuid: cmra7jvaj00000ajggh3x7fdq
slug: push-notification-deep-linking-in-a-webview-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fe73808e-0454-478f-b90e-6c1abadbd9dc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fe73808e-0454-478f-b90e-6c1abadbd9dc.png
tags: android-app-development, ios, android, push-notifications, ios-app-development, onesignal, deeplinking

---

If your push notification opens the app but leaves you on the home screen, check the destination in two places. First open the route directly in a browser. Then tap a test notification on your phone and check whether the address changes inside the app.

Those two checks tell you whether to look at the deployed page, the OneSignal message or the router in your WebView.

Use the [WebView app publishing steps](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) to get a Despia build onto both phones before testing a notification tap.

## How do I open a specific screen from a OneSignal push?

For a Despia app with OneSignal configured, put the relative route in `data.path`. Despia updates the address with `pushState` and fires `popstate`. A router that responds to that event can display the destination without reloading the whole page.

Here’s a request body for the [OneSignal push API](https://documentation.onesignal.com/reference/push-notification). Replace the app ID, the external ID of a linked test user and the route. Use a test account with a single subscribed device. Send from your backend and keep the REST API key there.

```json
{
  "app_id": "YOUR_ONESIGNAL_APP_ID",
  "include_aliases": { "external_id": ["YOUR_TEST_USER_ID"] },
  "target_channel": "push",
  "headings": { "en": "Camera guide" },
  "contents": { "en": "Open the setup instructions" },
  "data": { "path": "/guides/camera/" }
}
```

Use the endpoint `POST https://api.onesignal.com/notifications?c=push` with `Content-Type: application/json` and `Authorization: Key YOUR_APP_API_KEY`. Use your own app’s API key on the server. The example only shows the request body.

If you use the OneSignal dashboard, add the key `path` with the value `/guides/camera/` in Additional Data. Leave the Launch URL empty for this test so you can isolate the path behavior.

## What if the app opens on the wrong screen?

| What happens | What to check |
| --- | --- |
| The device receives nothing | Verify subscription, permission and the test user’s external ID. Start with [OneSignal setup](https://blog.despia.com/web-app-push-notifications-with-onesignal-native). |
| A fresh browser tab returns 404 | Check the deployment. We reproduced a [missing route in a Next.js static export](https://blog.despia.com/nextjs-mobile-app-static-export-404). |
| The URL changes but the screen stays put | Check whether your router responds to the history event. |
| The right screen appears and then disappears | Check if session restoration sends the user back to the homepage. Test with an already signed-in account. |
| Back visits the same screen twice | Check whether your router and a second callback both added a history entry. |

## How can I check what Despia received?

In a test build, register this on your main page before tapping the test notification. If you already handle `window.onNotificationEvent`, put the log inside your existing handler so you keep its behavior.

```javascript
window.onNotificationEvent = (payload) => {
  console.log('Camera path received', payload.path === '/guides/camera/')
}
```

A true result confirms the expected path reached your handler. It doesn’t tell you whether the screen rendered. If the router already moves to the correct page, don’t add a second navigation in the callback.

Despia also supports `data.url` for a full navigation and `data.metadata` for additional context. Use one routing field at a time. Keep private data out of the notification and verify account access before displaying a protected record.

## Does the link work when the app is closed?

Test the same destination with the app open, in the background and after a cold start. Send a fresh test message each time. Despia buffers a cold-start tap until the page loads. Your account check may finish later, so verify the final screen after sign-in as well.

Read the [Despia routing and timing reference](https://setup.despia.com/native-features/onesignal/reference) and [test the flow in your iOS and Android app](https://despia.com/).