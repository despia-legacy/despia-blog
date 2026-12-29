---
title: "OneSignal Push Notifications by User in a Cursor App"
seoTitle: "OneSignal Push Notifications by User in a Cursor App"
seoDescription: "Connect OneSignal to signed-in users in a Cursor mobile app. Use Despia for verified login, refresh a token and test account switching on one phone."
datePublished: 2026-12-28T16:28:38.657Z
cuid: cmy7hrp8l000108jn7ep84ah7
slug: cursor-onesignal-push-notifications-user-login
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bcb69bd6-ec2b-4b4e-a4c6-0824d3a92359.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bcb69bd6-ec2b-4b4e-a4c6-0824d3a92359.png
tags: javascript, mobile-development, cursor

---

If you built a mobile app with Cursor, how do you send an order update to one customer instead of everyone who installed the app? And what happens when the next person signs in on the same phone?

[Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=cursor-onesignal-push-notifications-user-login&utm_content=home_1) can connect your signed-in account to OneSignal using an external ID and a token from your backend. Your server decides which account is signed in. The installed app passes that identity to OneSignal.

Here’s how to build a small test panel that lets you check login, token refresh and logout before connecting your real order notifications.

## Get one test subscription working

Use the [Cursor publishing guide](https://blog.despia.com/cursor-web-app-first-ios-android-build) for the iOS and Android build steps. In OneSignal configure Native iOS using your Apple push credentials and Native Android using Firebase Cloud Messaging. Follow the [Despia setup instructions](https://setup.despia.com/native-features/onesignal/introduction) for the Apple identifiers and notification service extension.

In **App → Settings → Integrations → OneSignal**, enable the integration and enter the OneSignal App ID. Rebuild and install the app. Allow notifications on your test phone and verify that a message targeted just to its test subscription arrives.

Permission answers whether the phone allows notifications. It doesn’t tell you which customer should receive them.

## Ask Cursor to find the right account ID

> Read https://setup.despia.com/native-features/onesignal/reference and https://documentation.onesignal.com/docs/en/identity-verification. Find the server-side session check, the authenticated app entry point and the logout redirect. Show how to derive a stable external ID from that session without trusting a user ID from the browser. Keep signing keys out of client code. Add tests for stale token responses during logout.

In your backend create a session-protected endpoint such as `POST /api/push/identity`. Apply your normal request protections. Require a signed-in session, derive its stable user ID on the server and issue a short-lived identity token following [OneSignal’s signing instructions](https://documentation.onesignal.com/docs/en/identity-verification). Return an uncached response. Reject signed-out requests.

The following response is illustrative. The placeholder won’t authenticate anyone.

```json
{"externalId":"customer_417","jwt":"EXAMPLE_ONLY"}
```

Use the same external ID for the token and your notification recipient. Keep the private signing key and the REST API key on the server. Don’t put tokens in screenshots or logs.

## Connect the installed account

Install the NPM package with `npm install despia-native`. Add this panel to a private test page that loads only after the current session is established.

```html
<section id="push-account" hidden>
  <h2>Push account test</h2>
  <p role="status" id="push-state">Connecting…</p>
  <button type="button" id="unlink">Disconnect push identity</button>
</section>
```

This browser module assumes the same authenticated origin serves the endpoint and that the page owns the OneSignal callback. The one helper is shared by initial login and token renewal. All native commands are called directly.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const panel = document.querySelector('#push-account')

async function credentials() {
  const response = await fetch('/api/push/identity', {
    method: 'POST', cache: 'no-store'
  })
  if (!response.ok) throw new Error('Session unavailable')
  const data = await response.json()
  if (typeof data.externalId !== 'string' || !data.externalId ||
      typeof data.jwt !== 'string' || !data.jwt) {
    throw new Error('Missing credentials')
  }
  return data
}

if (isDespia && panel && despia.oneSignalIdentityAvailable === true) {
  panel.hidden = false
  const state = panel.querySelector('#push-state')
  const unlink = panel.querySelector('#unlink')
  let leaving = false
  let account = null

  window.oneSignalEvent = async event => {
    if (event.type === 'logout') {
      state.textContent = event.status === 'submitted'
        ? 'Logout submitted.' : 'Logout failed. Retry disconnect.'
      unlink.disabled = event.status === 'submitted'
      return
    }
    if (leaving) return
    if (event.status === 'failed') {
      state.textContent = 'Push identity request failed.'
      return
    }
    if (event.type === 'login' && event.status === 'submitted') {
      state.textContent = 'Login submitted. Verify the recipient in OneSignal.'
    }
    if (event.type === 'jwtInvalidated' && event.session_id) {
      try {
        const data = await credentials()
        if (leaving || data.externalId !== account) return
        const params = new URLSearchParams({
          jwt: data.jwt, session_id: event.session_id
        })
        despia('onesignal://updatejwt?' + params.toString())
      } catch {
        if (!leaving) state.textContent = 'Could not refresh push identity.'
      }
    }
  }

  unlink.onclick = () => {
    leaving = true
    unlink.disabled = true
    state.textContent = 'Disconnecting…'
    despia('onesignal://logout')
  }

  credentials().then(data => {
    if (leaving) return
    account = data.externalId
    const params = new URLSearchParams({ user_id: account, jwt: data.jwt })
    despia('onesignal://login?' + params.toString())
  }).catch(() => {
    if (!leaving) state.textContent = 'Sign in again to connect notifications.'
  })
}
```

## What does submitted mean?

A sample callback might contain these fields.

```json
{"type":"login","status":"submitted","external_id":"customer_417"}
```

`event.status` tells you Despia submitted the request. OneSignal still checks the token. Confirm the actual association in OneSignal before relying on the recipient. When a new token is required, the code returns the callback’s `event.session_id` with it. If a refresh started under another account, the code discards the response.

The test button disconnects push identity only. In production, run login after session restoration on every load. On sign-out, start disconnecting before navigation and wait for the logout callback. Handle failures explicitly. Never leave an authenticated web session open indefinitely because push logout failed. Prevent a second account from inheriting the first account’s targeting while you resolve a failed disconnect.

## Test two accounts on one phone

Sign in as test customer A, verify the association and send a harmless message only to A. Disconnect, wait for the callback and finish signing out. Load the page as test customer B and verify its external ID. Send a new test message to A and then one to B. Only B’s new message should arrive on the shared phone. Check newly delivered messages separately from notifications already in the tray.

If the panel is missing, check the installed build’s identity capability first. Follow the [Despia identity migration notes](https://setup.despia.com/native-features/onesignal/reference) before enforcing Token Identity Verification across a shared OneSignal App ID. Older clients using unsigned login need a migration plan.
