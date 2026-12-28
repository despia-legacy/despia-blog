---
title: "Base44 Apple Login (Native Sign-In)"
seoTitle: "Base44 Apple Login (Native Sign-In)"
seoDescription: "Add native Apple sign-in to a Base44 mobile app with Despia and a custom backend. Verify the token, preserve existing accounts and test private email."
datePublished: 2026-07-21T04:45:54.919Z
cuid: cmru67osy00010ahs6qsw8sny
slug: base44-apple-login-native-sign-in
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/20e7e7f8-02eb-421f-b8dc-a73407fab8af.png
tags: oauth, webview, webapp, base44

---

If you’ve built your login in Base44, can you open the native Apple sign-in sheet without rebuilding the account system? With [Despia](https://despia.com/) you can request an Apple credential on iPhone. The part that determines whether a customer gets back to their existing data is what your backend does with that credential.

This guide is for a Base44 project that already owns its account records and issues its own sessions. If you use Base44’s managed authentication, check the [Base44 auth API](https://docs.base44.com/developers/references/sdk/docs/interfaces/auth) first. A successful Apple sheet cannot, by itself, sign someone into a managed Base44 account.

## Decide what happens to an existing customer

Imagine a customer who originally used Google and has three saved projects. When they choose Hide My Email, Apple can supply a relay address that doesn’t match the address on those projects. Creating another account immediately can leave the customer looking at an empty dashboard.

Use the identity verified by your backend to look up the linked account. If the Apple identity is new, let the customer authenticate to their existing account and explicitly link it. Never merge accounts just because two email addresses appear to match.

## Configure the iOS app

1. Publish your [Base44 project](https://setup.despia.com/platform-support/base44) and configure its HTTPS address in Despia under **Dynamic App Store Source**. Use the top-level login page for the button.
2. Enable Sign in with Apple on the matching Apple App ID. Check that the provisioning profile includes it. [Build and install a signed version](https://setup.despia.com/deployment/apple-ios/automatic) with the capability.
3. Configure your identity backend to accept the intended native bundle ID for the native flow. Keep the web Services ID for browser sign-in. Read the [Despia Apple authentication reference](https://setup.despia.com/native-features/oauth/apple) before changing your existing provider settings.

## Ask Base44 to locate the session boundary

> Read https://setup.despia.com/native-features/oauth/apple and https://setup.despia.com/platform-support/base44. Find the backend function that verifies external identities and establishes a session in this project. Tell me whether login is managed by Base44 or implemented by our own backend. Show how an existing user links another provider. If we lack a verified credential exchange, stop before adding the native button. Do not log credentials or auto-link by email.

## Call the native sheet from the account page

The example assumes a current Despia iOS build with the Apple handler and an existing custom backend. The endpoint **/api/session/apple** below is an example contract you implement on your own server. It isn’t a built-in Base44 endpoint. It must establish a secure session and return success only after verification. Adapt the path to your actual deployment.

Keep the existing web sign-in available when the native handler is absent. Here is the minimal markup for testing. Use [Apple’s button design guidance](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple) in the final interface.

```html
<button type="button" hidden id="appleLogin">Continue with Apple</button>
<output id="appleResult" aria-live="polite"></output>
```

Load this after the elements mount. This direct iOS handler does not need the Apple JS library or an additional NPM package.

```javascript
const handler = window.webkit?.messageHandlers?.despiaAppleAuth
const login = document.querySelector('#appleLogin')
const result = document.querySelector('#appleResult')
login.hidden = typeof handler?.postMessage !== 'function'

login.onclick = async () => {
  login.disabled = true
  result.textContent = 'Waiting for Apple…'
  try {
    const reply = await handler.postMessage({ scope: 'name email' })
    const { id_token, nonce } = reply?.authorization ?? {}
    if (!id_token || !nonce) {
      result.textContent = 'Incomplete response. Try again.'
      return
    }
    const response = await fetch('/api/session/apple', {
      method: 'POST',
      credentials: 'same-origin',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ id_token, nonce })
    })
    if (!response.ok) {
      result.textContent = 'Could not sign in. Try your existing login.'
      return
    }
    const account = await response.json()
    result.textContent = account.signedIn === true
      ? 'Signed in'
      : 'Sign in to your existing account to link Apple.'
  } catch (error) {
    result.textContent = error?.message === 'popup_closed_by_user'
      ? 'Cancelled'
      : 'No session confirmed. Please retry.'
  } finally {
    login.disabled = false
  }
}
```

A sample success response from your own endpoint could be as small as this.

```json
{"signedIn":true}
```

Use your existing authenticated account query to load the projects. Changing the text on this screen can never authorize a database operation.

## What must the backend verify?

Use a maintained Apple identity verification library or provider. Validate the signature, issuer, intended audience, expiration and nonce using the expected Apple flow. Bind the login to the intended session, protect the endpoint against cross-site requests and reject replayed credentials. Use the verified Apple subject when resolving the account. See [Apple’s verification documentation](https://developer.apple.com/documentation/signinwithapple/verifying-a-user) and [Base44 backend functions](https://docs.base44.com/developers/backend/resources/backend-functions/overview).

Keep the session service separate from the public client. Don’t log the credential, put it in a shareable URL or trust an account ID supplied by the page.

## What about an Android customer?

The iOS handler won’t be there. Configure the [Despia OAuth browser flow](https://setup.despia.com/native-features/oauth/introduction) for Android, including the provider’s return address and the registered app scheme. Use the web credential configuration for the browser flow and test account continuity separately.

## Verify the result before submission

Use synthetic records. Sign in through the original provider, save an item, link Apple, then sign out. Return with Apple and confirm the same saved item appears. Test a cancelled sheet, a second test customer, a refused credential and an expired session. If any case opens the wrong account, keep the existing login until the mapping is fixed.

For an app using social login as the primary account method, check [Apple’s Guideline 4.8](https://developer.apple.com/app-store/review/guidelines/#login-services) and its exceptions. Give App Review a reproducible way to reach your signed-in experience.
