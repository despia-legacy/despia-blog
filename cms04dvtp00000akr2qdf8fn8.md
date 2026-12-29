---
title: "Lovable Push Notifications, Done Natively"
seoTitle: "Lovable Push Notifications, Done Natively"
seoDescription: "Connect a Lovable and Supabase app to native OneSignal push in Despia. Configure APNs and FCM, verify user identity and test a notification tap."
datePublished: 2026-07-25T08:41:21.777Z
cuid: cms04dvtp00000akr2qdf8fn8
slug: lovable-push-notifications-done-natively
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/135bf69b-1a9d-40c9-ba58-a49010e9187a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/135bf69b-1a9d-40c9-ba58-a49010e9187a.png
tags: android-app-development, webapp, pwa, ios-app-development, onesignal, lovable

---

If your Lovable web app uses Supabase, how do you send an order update to the right customer’s phone? Start by separating two jobs. The installed app needs a push subscription. Your backend needs a reliable way to associate that subscription with the signed-in customer.

To try a notification on each phone, [prepare your Lovable app for TestFlight and Google Play](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) with Despia.

## Where does Despia fit?

[Lovable’s OneSignal connector](https://docs.lovable.dev/integrations/onesignal) supports sending messages. [Lovable also offers native App Store publishing](https://docs.lovable.dev/features/mobile-apps-app-store), including build signing without a Mac. You can choose Despia when you want to keep your hosted web project and use its native OneSignal integration for iOS and Android.

This guide uses a Despia build, a Supabase session and your OneSignal project. Test with a dedicated account and a non-sensitive notification before sending customer data.

## What native push needs

Match your iOS bundle ID and Android package to the corresponding provider configuration. Then check device permission and subscription status. A successful send request alone cannot tell you whether the customer saw the message.

## The setup, in order

This is mostly one-time credential wiring across OneSignal, Apple, Firebase, and Despia. Take it in order.

### 1\. Create the OneSignal app

Create or select your OneSignal app. Configure the mobile platforms you plan to ship. Keep test and production identifiers separate.

### 2\. iOS: the APNs key and bundle id capabilities

1.  In Apple Developer, under Certificates, Identifiers and Profiles, Keys, create a key with the Apple Push Notifications service (APNs) enabled. Download the `.p8` once, since Apple only allows one download, and note its Key ID and your Team ID.
    
2.  Under Identifiers, open your core bundle id (for example `com.acme.myapp`, the value in your Despia project settings) and enable the Push Notifications capability. Apple rejects registration without it.
    
3.  Register a second bundle id for the notification service extension: your core id plus `.OneSignalNotificationServiceExtension`, so `com.acme.myapp.OneSignalNotificationServiceExtension`. Enable Associated Domains and Push Notifications on it. Despia provisions this target at build time, so the name has to match exactly.
    
4.  Optional, for rich push with images and buttons or delivery metrics: create an App Group `group.com.acme.myapp.onesignal` and add it to both bundle ids.
    
5.  In OneSignal, under Settings, Push and In-App, Apple iOS, upload the `.p8`, enter the Key ID, Team ID, and your iOS bundle id, and save.

### 3. Check the Firebase project behind your Lovable app

Use the Firebase project for the Android package in your Despia build. Configure the corresponding FCM service account in OneSignal. Keep the credential out of your Lovable client repository. Follow [Despia’s platform setup](https://setup.despia.com/native-features/onesignal/introduction) for the registration steps.

If Android fails but iOS works, send a test to the specific Android subscription from OneSignal. If that reaches the phone, check how your Supabase session is mapped to an External ID before changing Firebase credentials.

### 4\. Wire OneSignal into Despia and rebuild

Under OneSignal Settings, Keys and IDs, copy the OneSignal App ID for the client and the REST API Key for the backend. The REST API Key is server-side only and belongs in your Supabase secrets, never in page code.

In the Despia Editor, under App, Settings, Integrations, OneSignal, toggle the integration on and paste the OneSignal App ID. If you created the App Group, paste `group.com.acme.myapp.onesignal` as well. Save, then trigger a fresh build.

Install the new build before testing. On a build that supports verified identity, check that `despia.oneSignalIdentityAvailable === true`. If it is missing, check the integration settings and installed build version before troubleshooting your backend.

## Link the device to your Supabase user

After the Supabase session is restored, have your backend verify the session and issue a OneSignal identity token for that user. Use [Despia’s verified login instructions](https://setup.despia.com/native-features/onesignal/reference#jwt-verified-identity) for signing, refresh and logout. The signing key stays on the backend.

In your authenticated client flow, register `window.oneSignalEvent` first as shown in the reference. With the NPM package installed, use the `externalId` and `jwt` returned by your endpoint for the current session.

```javascript
import despia from 'despia-native'

if (despia.oneSignalIdentityAvailable === true) {
  const params = new URLSearchParams({ user_id: externalId, jwt })
  despia(`onesignal://login?${params}`)
}
```

A submitted event means Despia handed the request to OneSignal. Confirm the external ID on the test subscription. Handle token invalidation with a fresh token and the session ID from the event. On sign-out, send `despia('onesignal://logout')` and wait for the logout callback.

## Send from a Supabase Edge Function

For an order update, authorize the triggering event on the server, look up the order owner and use the same external ID you verified above. Keep the OneSignal API key in backend secrets. A client-supplied recipient ID is insufficient authorization.

Use the [OneSignal push API](https://documentation.onesignal.com/reference/push-notification) with a test recipient. For example, include this data object in the notification body alongside the required targeting and message fields.

```json
{
  "data": { "path": "/orders/123" }
}
```

Sign out and switch accounts on the same device. Check that the second account cannot open the first account’s order. The destination screen must enforce access even when a notification contains a valid path.

## Open the right screen when they tap

Despia handles `data.path` by updating browser history and firing `popstate`. Test your router with the app already open and again after a cold start.

For in-app navigation use the nested path shown above. If you land on the home screen instead, inspect the notification data and check whether authentication redirects run before the router restores the requested path.

For routers that ignore a synthetic `popstate`, or to restore state from a `metadata` object, define `window.onNotificationEvent`, a global callback assigned outside the `isDespia` gate.

```javascript
// Optional: only if your router ignores popstate, or you send metadata
window.onNotificationEvent = (payload) => {
  if (payload.path) navigate(payload.path)  // your React Router navigate
}
```

## Let Lovable's AI write the calls

Give Lovable the [Despia OneSignal reference](https://setup.despia.com/native-features/onesignal/reference). If your workspace supports MCP, use this documentation endpoint.

```text
https://setup.despia.com/mcp
```

Ask Lovable to trace the Supabase sign-in and sign-out paths and identify where the app sets and clears the OneSignal identity. Verify the result with two test users.

## What ships, and what you resubmit

Enabling OneSignal in Despia requires a fresh native build. You can deploy a change to a hosted order page separately. Retest the installed build whenever the route or authentication flow changes.

## Add this to your app

[Build your Lovable app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=lovable-push-notifications-done-natively&utm_content=home_1) and check the test subscription before enabling production sends.

[Read the full reference at setup.despia.com](https://setup.despia.com/native-features/onesignal/introduction)

For an implementation focused on the provider, [follow the Lovable OneSignal setup](https://blog.despia.com/onesignal-push-on-a-lovable-app-the-simpler-path) and send one test notification to the installed app.