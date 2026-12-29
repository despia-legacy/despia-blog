---
title: "Fix Sign in with Apple Rejection in a WebView App"
seoTitle: "Fix Sign in with Apple Rejection in a WebView App"
seoDescription: "Respond to a Sign in with Apple rejection in a WebView app. Check Guideline 4.8, enable the iOS capability and test a real Supabase session in Despia."
datePublished: 2026-06-30T23:08:21.031Z
cuid: cmr19cjh200000ako5owld1vt
slug: fix-sign-in-with-apple-rejection-in-a-webview-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/20e76653-9b3e-4e2e-ab80-9a8af4e03ce0.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/20e76653-9b3e-4e2e-ab80-9a8af4e03ce0.png
tags: webview, appst

---

If Apple rejected your WebView app over login, read the sentence after the guideline number. **A missing equivalent sign-in option and a button that never completes login need different fixes.** With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=fix-sign-in-with-apple-rejection-in-a-webview-app&utm_content=home_1) you can keep your web account system and connect the iOS sign-in sheet to it when your provider supports native credentials.

Test the corrected sign-in flow in TestFlight using the [WebView guide to building for iOS and Android](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one).

## Does your app need another login option?

Check [App Review Guideline 4.8](https://developer.apple.com/app-store/review/guidelines/#login-services). For a third-party or social login used to create or authenticate the primary account, Apple generally requires an equivalent option that limits data collection to name and email, lets people keep their email private and avoids collecting app interactions for advertising without consent.

Sign in with Apple is one way to offer that option. Check the exceptions in the guideline, including apps using only their own account system and certain education or enterprise apps. A Google button used to connect a calendar after login serves a different purpose from Google being the way people create their account.

If Apple instead reports that login stalls, reproduce the exact tap with a fresh account. A sheet closing successfully tells you very little about whether your backend accepted the credential.

## Connect the iPhone button to your existing Supabase account system

This example assumes you control the Supabase Apple provider. If you use Lovable Cloud, check the [account-specific instructions](https://setup.despia.com/native-features/oauth/apple) first. A classic project with one Services ID field needs to keep its working browser setup.

1. Use your published HTTPS website as the app source in Despia. Enable Sign in with Apple for the iOS app, check the matching Apple identifier and signing profile, then install a fresh signed build if the capability changed.
2. In the Supabase Apple provider, keep the web Services ID and allow the exact iOS bundle ID for native tokens. Leave nonce verification enabled.
3. On your top-level login page, use the existing Supabase client. Keep the working browser login available. Show this additional example button only when the Despia handler exists.

```html
<button type="button" id="nativeApple" hidden>Continue with Apple</button>
<p id="loginStatus" role="status"></p>
```

Use the [Apple button design guidance](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple) for the shipping interface. Put this JavaScript after the elements are mounted. The native handler supplies the credential directly, so this path needs no Apple JS script or NPM import.

```javascript
const apple = window.webkit?.messageHandlers?.despiaAppleAuth
const button = document.querySelector('#nativeApple')
const status = document.querySelector('#loginStatus')
button.hidden = typeof apple?.postMessage !== 'function'

button.onclick = async () => {
  button.disabled = true
  status.textContent = 'Waiting for Apple…'
  try {
    const reply = await apple.postMessage({ scope: 'name email' })
    const { id_token, nonce } = reply?.authorization ?? {}
    if (!id_token || !nonce) {
      status.textContent = 'Sign-in incomplete. Try again.'
      return
    }
    const { data, error } = await supabase.auth.signInWithIdToken({
      provider: 'apple', token: id_token, nonce
    })
    status.textContent = !error && data?.session
      ? 'Signed in'
      : 'Could not verify your account. Try again.'
  } catch (error) {
    status.textContent = error?.message === 'popup_closed_by_user'
      ? 'Sign-in cancelled'
      : 'Sign-in did not finish. Try again.'
  } finally {
    button.disabled = false
  }
}
```

The important fields are `reply.authorization.id_token` and `reply.authorization.nonce`. Pass the returned nonce to Supabase unchanged. Keep credentials out of URLs, console output and analytics. Let your existing session listener open the account once Supabase confirms the session.

## What if the same website also runs on Android?

Keep the iOS-only button hidden there. Follow [Despia’s OAuth return flow](https://setup.despia.com/native-features/oauth/introduction) for the Android system browser. Check the exact provider return URL, the registered app scheme and what happens when the customer cancels. A browser that displays “Success” while the app still shows “Sign in” points you to the handoff or session exchange.

## How to test the fix before replying to Apple

| Action | Expected result |
| --- | --- |
| Cancel the sheet, then tap again | The button becomes usable and starts a fresh request |
| Choose Hide My Email with a test account | Your server accepts the verified identity and the profile opens |
| Sign out, then return with the same Apple account | The original account reopens without a duplicate profile |
| Sign in on the website | The existing browser flow still works |

Install the [iOS release build](https://setup.despia.com/deployment/apple-ios/automatic) through TestFlight. Save an item, close the app and reopen it. Confirm the item belongs to the right account. In Review Notes, identify the sign-in screen, describe the option you added or repaired and provide the access needed to test the rest of the app. Never send a personal Apple Account password.
