---
title: "Base44 Push Notifications, Done Natively"
seoTitle: "Base44 Push Notifications, Done Natively"
seoDescription: "Set up OneSignal for a Base44 mobile app with Despia. Connect Apple and Firebase credentials, associate subscribers with accounts and check delivery."
datePublished: 2026-07-24T11:23:40.420Z
cuid: cmryuqrjh00000ajjgu4q4xo5
slug: base44-push-notifications-done-natively
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4b3dcb49-faa2-46ac-95bc-16e2933580b4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4b3dcb49-faa2-46ac-95bc-16e2933580b4.png
tags: push-notifications, onesignal, base44

---

Base44 supports native push. If you want to send notifications from your own OneSignal account, this guide covers the Apple and Firebase credentials and how to associate an installation with a signed-in Base44 user.

With OneSignal configured, [build your Base44 app for the App Store and Google Play](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) and check the notification on each installation.

## Which service sends your notifications?

With [Base44’s built-in flow](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores), enable push when generating store files and configure the credentials for each platform. If you already use that flow, check the installed build before troubleshooting OneSignal.

For this guide, publish your web app in a Despia build with OneSignal enabled. Your OneSignal dashboard should show that installation after setup.

## Which parts belong in Base44, OneSignal and Despia?

| Location | What to configure |
| --- | --- |
| OneSignal | Create the mobile app, configure the Apple push credentials for the iOS bundle ID and Firebase Cloud Messaging credentials for Android. |
| Despia | Enable OneSignal, enter the matching OneSignal App ID and create a new native build for each platform. |
| Base44 frontend | Request notification permission at the appropriate point and link the installation after the account is known. |
| Base44 backend | Verify the signed-in user, issue the identity token and authorize sends. Keep private keys on the server. |

Follow [Despia’s OneSignal setup](https://setup.despia.com/native-features/onesignal/introduction) for the platform setup. Before writing targeting logic, confirm that the installation appears in the intended OneSignal project and can receive a test message.

## How do I connect the signed-in Base44 account?

Use a build that supports verified OneSignal identity. Your backend function should derive `externalId` from the authenticated Base44 account and return a signed OneSignal identity JWT for that same ID. Keep this value stable across sessions.

Install `despia-native` through NPM and import it once in the client.

```javascript
import despia from 'despia-native'
```

Register `window.oneSignalEvent` before login using the [Despia identity callback reference](https://setup.despia.com/native-features/onesignal/reference). With `externalId` and `jwt` from your backend, run this in the authenticated client flow, including after session restoration.

```javascript
if (despia.oneSignalIdentityAvailable === true) {
  const params = new URLSearchParams({ user_id: externalId, jwt })
  despia('onesignal://login?' + params.toString())
}
```

A `submitted` result means the request reached OneSignal for processing. Confirm the actual External ID in the dashboard. If the capability flag is missing, check the installed build before sending verified login commands. For `jwtInvalidated`, get a fresh token for the signed-in account and follow the reference’s `onesignal://updatejwt` flow with the matching `session_id`.

## What happens when someone signs out?

On a supported build, clear the device’s OneSignal identity during sign-out.

```javascript
if (despia.oneSignalIdentityAvailable === true) {
  despia('onesignal://logout')
}
```

Keep permission and account identity separate. If you turned off Automatic Prompt and installed a build with that setting, use `despia('registerpush://')` from a deliberate opt-in action. Signing in as a second person doesn’t reset the phone’s permission decision.

## Send one test message from the backend

Use [OneSignal’s create notification API](https://documentation.onesignal.com/reference/push-notification) from a server function with the app’s API key. Replace the sample values with your OneSignal App ID and your own test account’s External ID. This is the JSON body.

```json
{
  "app_id": "YOUR_ONESIGNAL_APP_ID",
  "include_aliases": { "external_id": ["BASE44_TEST_ACCOUNT_ID"] },
  "target_channel": "push",
  "contents": { "en": "Open your account" },
  "data": { "path": "/account" }
}
```

Use a route that exists on the deployed Base44 site. For a production event, derive the recipient from the authorized backend record. Opening a notification should never grant access to a private record. Test the [notification destination](https://blog.despia.com/push-notification-deep-linking-in-a-webview-app) independently of delivery.

## Prove that a shared phone changed accounts

Sign in as test user A, confirm the linked ID and send a message. Sign out, then sign in as B. After verifying the updated subscription, send a fresh message to A and another to B. This installation should receive only the new B message. If it gets both, inspect the identity transition before enabling sends to customers.

[Build your Base44 mobile app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-push-notifications-done-natively&utm_content=home_1) using the published site and repeat the test on iOS and Android.

If your review feedback mentions minimum functionality, [see how push fits into a Base44 Guideline 4.2 response](https://blog.despia.com/base44-push-notifications-and-apple-guideline-4-2). Show what the user can actually do after opening the notification.