---
title: "Lovable Apple Login (Native Sign-In)"
seoTitle: "Lovable Apple Login (Native Sign-In)"
seoDescription: "Set up Apple login in a Lovable mobile app with Despia. Check Lovable Cloud account settings, preserve browser access and test the native Supabase flow."
datePublished: 2026-07-21T04:39:08.031Z
cuid: cmru5yyuj00010aj793380zqt
slug: lovable-apple-login-native-sign-in
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/43281177-f5ca-4982-8bdc-c4bbef98787d.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/43281177-f5ca-4982-8bdc-c4bbef98787d.png
tags: apple, reactjs, webview, auth, webapp, lovable, vibe-coding

---

If you want the native Apple sign-in sheet in a Lovable mobile app, first find out who verifies the customer’s Apple credential. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=lovable-apple-login-native-sign-in&utm_content=home_1) can present the sheet on iPhone. Whether your current login accepts the result depends on how Lovable Cloud or your own Supabase project is configured.

**Keep the existing web Services ID.** Replacing it with an iOS bundle ID in a single field can break sign-in on the website.

Follow the [Lovable publishing guide](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) to register the app identity you’ll use for Sign in with Apple.

## Which Lovable account settings do you have?

Open **More → Users** in Lovable. Compare what you see with [Lovable’s authentication guide](https://docs.lovable.dev/features/authentication#new-and-classic-user-accounts) and the [Despia Apple setup](https://setup.despia.com/native-features/oauth/apple).

| What you see | What to do next |
| --- | --- |
| Signups chart and Settings | For classic accounts with one Services ID field, keep the working browser-based Apple flow in the iOS app. |
| Accounts and a new authentication notice | Look under Sign-in methods → Apple for iOS bundle IDs. Confirm your exact bundle ID, developer team, external build support and any App Attest requirements with Lovable. |
| You manage Supabase Auth directly | Keep the web Services ID and allow the iOS bundle ID as a client ID in the Apple provider before testing native credentials. |

If Lovable manages your Apple credentials, review [Lovable’s migration instructions](https://docs.lovable.dev/features/apple-auth#managed-sign-in-with-apple) before App Store submission. Arrange another working way into existing accounts before a credential change. Use a test customer with saved data so you can identify an accidental duplicate account.

## Ask Lovable to find the existing login

> Read https://setup.despia.com/native-features/oauth/apple and https://docs.lovable.dev/features/apple-auth. Find the current Apple button, the client it calls and the listener that opens the signed-in screen. Identify the account provider without printing any secrets. Keep existing redirect URLs and browser sign-in. If the provider configuration is outside this repository, list the settings I must check first.

On a TanStack Start project, keep the native call in the browser click action. In a Vite app, check whether the login page and a global session listener both redirect after success. Pick one owner for navigation.

## Native Apple login with your own Supabase project

Use this section only if your provider accepts both client IDs and verifies the nonce. For Lovable Cloud classic accounts, keep your current browser flow.

Publish your Lovable site and enter its HTTPS URL in **Dynamic App Store Source**. Enable Sign in with Apple for the iOS identifier and rebuild with the matching provisioning profile. Install through [TestFlight](https://setup.despia.com/deployment/apple-ios/automatic). Test from the top-level login page on the configured origin.

Use your existing React Apple button with the following client-side handler. This example assumes `supabase` is your configured client, `startExistingLogin` is the website or Android sign-in action already used in your project, and your auth listener handles successful navigation. Replace those names with the ones Lovable found. Add `busy` and `message` to the component using React’s `useState`.

```javascript
const [busy, setBusy] = useState(false)
const [message, setMessage] = useState('')

async function continueWithApple() {
  if (busy) return
  setBusy(true)
  setMessage('')
  try {
    const apple = window.webkit?.messageHandlers?.despiaAppleAuth
    if (typeof apple?.postMessage !== 'function') {
      await startExistingLogin()
      return
    }
    const reply = await apple.postMessage({ scope: 'name email' })
    const { id_token, nonce } = reply?.authorization ?? {}
    if (!id_token || !nonce) {
      setMessage('No complete credential. Please try again.')
      return
    }
    const { data, error } = await supabase.auth.signInWithIdToken({
      provider: 'apple', token: id_token, nonce
    })
    if (error || !data?.session) setMessage('Unable to verify this account.')
  } catch (error) {
    setMessage(error?.message === 'popup_closed_by_user'
      ? 'Cancelled'
      : 'Sign-in did not finish. Try again.')
  } finally {
    setBusy(false)
  }
}
```

Bind your existing button to the handler. For a simple development test, put these elements in the component’s returned interface.

```jsx
<>
  <button type="button" onClick={continueWithApple} disabled={busy}>
    Continue with Apple
  </button>
  <p role="status">{message}</p>
</>
```

The important distinction is between `reply.authorization` and `data.session`. The first gives you the Apple credential. The second tells you Supabase established a session. Use the returned nonce unchanged. Keep verification enabled and keep tokens out of error messages and logs.

The native call needs no Apple JS import. If your existing browser path relies on Apple JS, keep that setup for the browser. On Android, verify the [system browser and return flow](https://setup.despia.com/native-features/oauth/apple) before relying on the fallback.

## What should I test before changing the live button?

1. Sign in on the website and save a recognizable record.
2. Cancel the iPhone sheet once. The existing button should become usable again.
3. Sign in on the iPhone with the same linked identity. Check the original record, close the app and open it again.
4. Open the website in a fresh browser session. A failure there after native setup is a reason to recheck the web Services ID.
5. With a different test customer, choose Hide My Email. Confirm the account stays separate and no records from the first customer appear.

If Apple accepts the tap but Supabase rejects the result, check the allowed audience and nonce flow before changing the button design. If Supabase succeeds but the screen returns to login, inspect the route guard and session restoration. For review-specific concerns, see [the sign-in rejection guide](https://blog.despia.com/fix-sign-in-with-apple-rejection-in-a-webview-app).
