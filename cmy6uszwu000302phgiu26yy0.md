---
title: "Add Native Age Checks to a Base44 App With Despia"
seoTitle: "Add Native Age Checks to a Base44 App With Despia"
seoDescription: "Add a native age check to a Base44 app using Despia. Connect the published URL, read the result in React and clear it when a different user signs in."
datePublished: 2026-12-28T05:45:47.977Z
cuid: cmy6uszwu000302phgiu26yy0
slug: base44-mobile-app-clear-age-verdict-logout
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a99e7450-4b07-48c4-b85c-c84b1b2333e5.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a99e7450-4b07-48c4-b85c-c84b1b2333e5.png
tags: ios, react, android

---

If you want your Base44 mobile app to ask Apple or Google for an age range, you can keep your Base44 pages, data and login. [Despia](https://despia.com/) gives the installed app a native age check that you can call directly from a React button.

There’s one important detail when your app has accounts. A person can sign out of Base44 while the phone still has a response from the previous session. We’ll connect the check to the current screen and clear the result when that person leaves.

Use two test accounts when you [build and submit your Base44 app to the App Store and Google Play](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) with Despia.

## Use the published Base44 app as your starting point

Open the production URL that a Base44 customer uses and check the sign-in flow from a private tab. In Despia set **Dynamic App Store Source** to that HTTPS address. Choose the bundle ID and package name for your store builds. Keep your existing identity provider and add the native screen to the web project you already maintain.

In **App → Addons** enable **Age Assurance**. Follow the [Despia integration steps](https://setup.despia.com/native-features/age-assurance) to configure Declared Age Range for Apple or Age signals for Google Play. Rebuild with a higher version code. Install the SDK in the web package with `npm install despia-native`.

## Find the account boundary

The [Base44 auth reference](https://docs.base44.com/developers/references/sdk/docs/interfaces/auth) describes the web sign-out behavior. Search your Base44 project for `base44.auth.logout(`. Follow the sign-out button, any switch-account action and session expiry. They should all retire the current screen’s state. Start with the explicit sign-out button below.

## Put the reset before the redirect

In a standalone React test route, save this as `AccountCheck.jsx`. Pass your existing authenticated Base44 client as the `base44` prop. Mount the panel once for the active account. Use a different React key when the account changes and avoid having multiple screens own the same global callback.

```jsx
import { useEffect, useRef, useState } from 'react'
import despia from 'despia-native'

export default function AccountCheck({ base44 }) {
  const active = useRef(null)
  const [label, setLabel] = useState('No current answer')
  const [busy, setBusy] = useState(false)

  useEffect(() => {
    const receive = v => {
      if (!active.current || v?.requestId !== active.current) return
      active.current = null
      setBusy(false)
      const gate = v.ok === true && v.status === 'shared'
        ? v.gates?.['18'] : null
      setLabel(gate === true ? 'Meets 18' :
        gate === false ? 'Below 18' : 'No current answer')
    }
    window.onAgeAssuranceResult = receive
    return () => {
      active.current = null
      if (window.onAgeAssuranceResult === receive)
        delete window.onAgeAssuranceResult
    }
  }, [])

  return <section>
    <p role="status">{label}</p>
    <button disabled={busy || despia.ageAssuranceAvailable !== true}
      onClick={() => {
        if (active.current) return
        active.current = crypto.randomUUID()
        setBusy(true)
        setLabel('Waiting')
        despia('ageassurance://check?id=' + active.current + '&gates=18')
      }}>Check this session</button>
    <button onClick={() => {
      active.current = null
      setLabel('No current answer')
      if (navigator.userAgent.toLowerCase().includes('despia'))
        despia('ageassurance://forget')
      base44.auth.logout()
    }}>Sign out</button>
  </section>
}
```

The panel keeps sign-out available even if a check stalls. Follow the interruption steps below before enabling an account switch. Base44 logout can reload the page. Dispatch `forget` first. The command clears the retained answer without prompting. Never copy that value back into the new screen from a shared cache.

## Reproduce the race on a shared phone

Consider this abbreviated synthetic reply from a previous session.

```json
{"requestId":"session-a","ok":true,"status":"shared","gates":{"18":true}}
```

Even with a positive gate, `v.requestId` must match the active request. Once the user signs out, `active.current` is empty. A different user gets a fresh ID.

1. Sign in as test account A. Run a check and let it finish. Sign out and sign in as B without force-quitting. B should see **No current answer**.
2. Before B requests anything, inspect `window.ageAssuranceVerdict === null` in the installed top-level page. Inspect the boolean only. If false, investigate a missing reset or an outstanding operation.
3. Repeat with a delayed answer and a session expiry. Ignoring a late callback protects the display. It cannot cancel native work or guarantee that a late result won’t refill the retained value.

For a shared-device release, serialize account changes around outstanding checks. If sign-out interrupts one, keep the next account away from retained data, clear again after completion and verify the reset before reusing the feature. A fresh request also cannot prove the current Base44 member owns the device’s platform account. Keep account permissions on your server.

## Check the release with two test logins

Use your existing Base44 login screen and make this panel available from account settings. Publish the web change and test the sequence on the same physical device, first through TestFlight or a Play testing track and then after an upgrade from the previous build. If you currently ship another wrapper, verify that you control the signing credentials and can update the same store listing before switching.

[Connect your Base44 app to Despia](https://despia.com/) and start with a test build that can request and clear a single result.
