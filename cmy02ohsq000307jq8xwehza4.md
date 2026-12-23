---
title: "How to Make Lovable Deep Links Open the Right Screen"
seoTitle: "Lovable Deep Links for iOS and Android With Despia"
seoDescription: "Set up Lovable deep links with Despia. Verify your iOS and Android domains, preserve the destination through login and test what happens on a cold launch."
datePublished: 2026-12-23T11:51:51.560Z
cuid: cmy02ohsq000307jq8xwehza4
slug: lovable-deep-links
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6c73fce6-6009-45ff-b720-8620e22880c4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6c73fce6-6009-45ff-b720-8620e22880c4.png
tags: ios, android, ios-app-development, lovable

---

**To open a Lovable link inside a Despia app, associate the HTTPS domain with the signed app, then route the incoming path to the correct web screen.** The same order URL can serve browser users and people who installed the app. Your team can keep using the order screen it already built in Lovable.

Imagine a customer taps a link in an order email. If Safari opens, start with domain verification and device preferences. If the app opens on the dashboard, inspect how your router handles startup and sign-in.

Use a test order and one address throughout, for example `https://app.example.com/orders/42`. Replace the host with the one your installed app actually uses.

## Why does the link open in a browser?

iOS Universal Links and Android App Links associate a website with an installed app. In the Despia Editor, check **Add-ons → Hardcoded → Web App Synchronization** for each target platform. Confirm the installed build includes the intended native configuration.

The verification files belong on the exact HTTPS hostname. If you share links on `app.example.com`, a file served only from `www.example.com` won’t verify that host.

| Platform | Path under your domain | Identity to check |
| --- | --- | --- |
| iOS | `/.well-known/apple-app-site-association` | Signed app’s App ID prefix and bundle ID, plus matching paths |
| Android | `/.well-known/assetlinks.json` | Package name and SHA-256 signing certificate fingerprint |

On iOS, match the signed app’s `application-identifier`. The [App ID prefix](https://developer.apple.com/forums/thread/792606) usually equals the Team ID, but older apps can differ. On Android, use the certificate that signed the installed app. For Google Play builds with [Play App Signing](https://developer.android.com/training/app-links/configure-assetlinks), use the app signing certificate fingerprint from Play Console. A local upload certificate may differ.

Use the [Despia deep linking guide](https://setup.despia.com/native-features/deeplinking) for the file formats. The Apple filename has no extension. Both paths should return JSON directly with the content type `application/json`. A redirect to another domain or a successful response containing your website’s HTML can both break verification.

If the files look correct, check the device’s link-opening preferences and the signed app’s domain configuration.

A common trap in a single-page app is a catch-all route. Ask Lovable to check that the host serves those two files before it falls back to the app shell.

## Why does the app open on the dashboard?

If the app launches, inspect what happens to the path during startup. A default redirect to the dashboard can replace a valid destination while the app restores the session.

For custom routing, Despia exposes `window.onUniversalLink` for both platforms. Install a fresh Despia V3 build for each platform first. A web deployment alone cannot add this callback to an older binary. Keep the default native routing for a remote page. Register the handler early in the main page’s startup. The original `href` lets you retain details such as `?tab=receipt`. With Local Server, assigning a custom handler hands navigation to your code. Leaving it unset allows automatic navigation on a compatible build.

## How do you preserve a link through sign-in?

Give Lovable a concrete acceptance test.

> Open a shared order link on the production host. Keep only a validated internal order path while login completes. After sign-in, load the order using the current account’s access rules. If the account can’t view it, show an unavailable state. Don’t redirect to the dashboard before resolving the link.

Test with a different account as well as the owner. A shared URL identifies a record. Your backend still decides whether this person may read it.

## How do I open an order from a OneSignal push notification?

A notification can carry an internal path directly. This gives you a separate test from tapping an HTTPS link in email. You can get one route working while the other still fails.

1. Set up Native iOS and Native Android in OneSignal. Configure APNs for Apple and follow [OneSignal’s current Firebase instructions](https://documentation.onesignal.com/docs/en/android-firebase-credentials) for Android. Upload the Firebase service account credential to OneSignal. Keep private credentials out of Lovable client code.
2. Complete [Despia’s OneSignal integration](https://setup.despia.com/native-features/onesignal/introduction), including the iOS notification extension configuration. Add the OneSignal App ID in Despia and rebuild. Install the new app on each platform.
3. Check permission separately from identity. Despia normally registers on launch. Only call `despia('registerpush://')` if you disabled auto-registration and want a user action to trigger it. Use `await despia('checkNativePushPermissions://', ['nativePushEnabled'])` to read the permission state.
4. For personalized notifications, implement a signed-in backend endpoint at `/api/push-identity`. Derive the external ID from the authenticated session and return `{ externalId, jwt }` with a short-lived [OneSignal identity token](https://documentation.onesignal.com/docs/en/identity-verification). Keep signing keys server-side. Disable caching of that response.

Run `npm install despia-native@1.0.28`. Call this function once after you restore the signed-in session on each page load. Pass the current user ID as a string. The example assumes a cookie-authenticated endpoint on the same origin. It covers login and token renewal for one active session. Implement logout handling and cancel pending requests before enabling account switching.

```javascript
import despia from 'despia-native'

export async function connectOrderPush(userId) {
  if (despia.oneSignalIdentityAvailable !== true) return false
  async function credentials() {
    const res = await fetch('/api/push-identity', { cache: 'no-store' })
    if (!res.ok) throw new Error('Push identity unavailable')
    const data = await res.json()
    if (data.externalId !== userId || !data.jwt) throw new Error('Check session')
    return data.jwt
  }
  window.oneSignalEvent = async event => {
    if (event.status === 'failed') console.warn('Push login issue', event.code)
    if (event.type !== 'jwtInvalidated' || !event.session_id) return
    try {
      const jwt = await credentials()
      const params = new URLSearchParams({ jwt, session_id: event.session_id })
      despia('onesignal://updatejwt?' + params)
    } catch {
      console.warn('Refresh push identity after sign-in')
    }
  }
  const params = new URLSearchParams({ user_id: userId, jwt: await credentials() })
  despia('onesignal://login?' + params)
  return true
}
```

Catch initial endpoint failures in the caller and leave the order screen usable. A return value of `true` means the code sent the command. Even the [Despia callback](https://setup.despia.com/native-features/onesignal/reference) status `submitted` only acknowledges handoff. For a permission denial, keep the order screen accessible without push. Confirm the external ID and subscribed device in OneSignal. Check older builds before enforcing token verification. On sign-out, stop outstanding identity requests, call `despia('onesignal://logout')` and handle the logout event before leaving or switching accounts.

Send one test notification to your own subscribed test device. Include this field in the notification request body.

```json
{ "data": { "path": "/orders/42?tab=receipt" } }
```

Tap it with the app closed and again with the app in the background. Despia applies the path through browser history. If the router already responds, a second navigation can add a duplicate history entry. For routers that ignore the event, register `window.onNotificationEvent` early and validate the path before routing. Sign in as another test user and confirm that the server refuses access to order 42.

## Test the same link four ways

Send the URL in a message and tap it with the app closed, then with the app already open on another screen. Repeat while signed out. Finally, switch to a second test account that has no access to order 42. The first three cases should reach the authorized order after any required login. The fourth must keep the order private.

## Connect your first route

Start with the [Lovable deep linking task](https://setup.despia.com/lovable/native-features/deeplinking). Once the order route passes, apply the same checks to invitations and [push notifications](https://blog.despia.com/lovable-push-notifications-done-natively).

[Build your mobile app with Despia](https://despia.com/) and test one authenticated route before connecting the rest of your notifications.

*Technical references checked on December 22, 2026. The JavaScript examples were checked with simulated responses. Test the native behavior in your own configured build before release.*