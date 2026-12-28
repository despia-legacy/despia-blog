---
title: "Base44 Google Login (Native Sign-In)"
seoTitle: "Base44 Google Login (Native Sign-In)"
seoDescription: "Base44 Google login done natively: Base44 auth cannot mint the token, so run your own JWT auth, open the Despia OAuth bridge, and sign in on mobile."
datePublished: 2026-07-11T13:18:49.353Z
cuid: cmrge4ru500000akv8pw3h78x
slug: base44-google-login-native-sign-in
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/72788f56-15f3-4346-8c36-0eb00acb35cd.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/72788f56-15f3-4346-8c36-0eb00acb35cd.png
tags: webview, google-login, base44

---

If your Google button works on the Base44 website but stalls in the installed app, follow what happens after the tap. [Despia](https://despia.com/) can open the provider’s sign-in flow in a system authentication browser and hand control back to your app. You still need the account system that owns your Base44 records to establish a session.

This guide covers an existing custom OAuth integration. If you use Base44’s managed user accounts, check the [Base44 authentication interface](https://docs.base44.com/developers/references/sdk/docs/interfaces/auth) and the return flows it supports. Don’t create a second account table just to display a different button.

When you [create the Base44 builds for iOS and Android](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide), keep the identifiers handy for your Google login configuration.

## Where does Google login finish?

Use a test customer. Sign in on the published site, save one recognizable record, then sign out. Trace the provider callback, the app’s landing route and the first authenticated request that returns the record. Those three steps tell you what needs to work after the browser closes.

> Read https://setup.despia.com/native-features/oauth/google and https://setup.despia.com/native-features/oauth/introduction. Locate the Google button, the endpoint that starts login, the registered HTTPS callback and the code that restores the Base44 session. Tell me whether the project uses managed authentication or a custom backend. Do not print tokens, log callback URLs or change the account model.

## Prepare the installed build

Publish the [Base44 web project](https://setup.despia.com/platform-support/base44) and use the stable HTTPS URL under **Dynamic App Store Source** in Despia. Set a [URL scheme](https://setup.despia.com/native-features/url-scheme) that belongs to your app. For example, the setting `fieldnotes` gives you a return prefix of `fieldnotes://oauth/`. A change to that scheme needs a new native build.

Keep the HTTPS provider callback registered with your identity service. The callback that Google accepts and the final hop back to the installed app do different jobs. Use [Google’s OAuth configuration guide](https://developers.google.com/identity/protocols/oauth2/web-server) and [Despia’s Google flow](https://setup.despia.com/native-features/oauth/google) to confirm the path your backend implements.

## Connect the existing Google button

Install `despia-native` from NPM in your web project. This example assumes you have a server endpoint that starts the login attempt and returns a Google authorization URL. The endpoint is illustrative. Replace it with your own integration. Do not ship a route that accepts an arbitrary redirect target.

```html
<button type="button" id="googleMobile" hidden>Continue with Google</button>
<p id="loginMessage" role="status"></p>
```

Put this in a client module after those elements mount. Keep the working browser login for regular website visitors.

```javascript
import despia from 'despia-native'

const button = document.querySelector('#googleMobile')
const message = document.querySelector('#loginMessage')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
button.hidden = !isDespia

button.onclick = async () => {
  if (!isDespia) return
  button.disabled = true
  try {
    const response = await fetch('/api/login/google/start', { method: 'POST' })
    if (!response.ok) throw new Error('Login unavailable')
    const data = await response.json()
    const url = new URL(data.url)
    if (url.origin !== 'https://accounts.google.com') {
      throw new Error('Unexpected provider')
    }
    despia('oauth://?url=' + encodeURIComponent(url.href))
    message.textContent = 'Finish signing in with Google.'
  } catch {
    message.textContent = 'Unable to start sign-in. Try again.'
  } finally {
    button.disabled = false
  }
}
```

This particular endpoint returns a direct Google URL in `data.url`. If you use an identity broker, configure its actual trusted origin deliberately. Never disable destination validation to make an unexpected URL work. The button’s pending state only covers starting the browser. Your authentication integration should track the outstanding attempt through completion or cancellation.

## How does the customer get back to their records?

The server must bind the request to the login attempt, check state, use the supported authorization flow and verify the identity. Keep provider secrets and token exchange on the backend. Use a short-lived, single-use handoff bound to that session for the return to the app. Don’t trust a user ID supplied in the link.

The [Despia OAuth reference](https://setup.despia.com/native-features/oauth/introduction) describes how the registered prefix returns to a web route. Your callback page still needs to complete the session through your backend. Use the authenticated account request as the signal that the app can navigate.

| What happened | Where to check |
| --- | --- |
| Browser never opens | The installed build, the start endpoint and the approved host |
| Google returns a redirect error | The exact HTTPS callback registered for that client |
| Browser succeeds but the app stays signed out | The scheme in the installed binary and the final session exchange |
| Account opens with no saved record | Provider identity mapping and the workspace that owns the record |

## Verify both platforms

Install your [iOS test build](https://setup.despia.com/deployment/apple-ios/automatic) and [Android test build](https://setup.despia.com/deployment/google-android/automatic). Cancel once and retry. Confirm the original record appears on both devices. Sign out and verify that another customer cannot open it.

If Google authenticates the primary account on iOS, check [Apple’s Guideline 4.8](https://developer.apple.com/app-store/review/guidelines/#login-services). See the [companion guide for Apple sign-in](https://blog.despia.com/base44-apple-login-native-sign-in) for the native credential path and account-linking test.
