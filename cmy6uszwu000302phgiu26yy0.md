---
title: "How to Clear Age Results When Users Sign Out of a Base44 Mobile App"
seoTitle: "Base44 Mobile App Logout and Despia Age Assurance"
seoDescription: "Prevent stale age results after a Base44 account switch. Clear the Despia verdict, reject late replies and test two accounts on one phone."
datePublished: 2026-12-28T05:45:47.977Z
cuid: cmy6uszwu000302phgiu26yy0
slug: base44-mobile-app-clear-age-verdict-logout
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2ec3794a-1224-4ab5-8b29-ae499c94c63d.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2ec3794a-1224-4ab5-8b29-ae499c94c63d.png
tags: ios, react, android

---

If two people share a phone, signing out of your Base44 app can leave a question unanswered. What happens to the age range the first person shared with the installed app?

[Base44’s logout method](https://docs.base44.com/developers/references/sdk/docs/interfaces/auth) handles the web session. [Despia Age Assurance](https://setup.despia.com/native-features/age-assurance) retains its most recent result for the lifetime of the app process. A page reload alone is a poor test of whether that result was cleared.

## Find the account boundary

Search your Base44 project for `base44.auth.logout(`. Follow the sign-out button, any switch-account action and session expiry. They should all retire the current screen’s state. Start with the explicit sign-out button below.

This example assumes you already use [Despia](https://despia.com/) for the installed mobile app. Enable **App → Addons → Age Assurance**, configure your store account using the linked reference and install a rebuild with a higher version code. Add `despia-native` to your web dependencies with `npm install despia-native`.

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
