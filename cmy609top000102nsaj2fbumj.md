---
title: "Add Face ID to a v0 iPhone App With Despia Storage Vault"
seoTitle: "Add Face ID to a v0 iPhone App With Despia Storage Vault"
seoDescription: "Add a Face ID confirmation to a v0 iPhone app using Despia Storage Vault. Handle cancellation, test older builds and keep account access on the server."
datePublished: 2026-12-27T15:30:00.000Z
cuid: cmy609top000102nsaj2fbumj
slug: v0-iphone-face-id-storage-vault
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0acbeb9f-5947-4784-a824-20acd7a2de84.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0acbeb9f-5947-4784-a824-20acd7a2de84.png
tags: javascript, mobile-development, v0

---

If you’ve built a dashboard in v0, how do you ask someone to confirm with Face ID before showing a panel on their iPhone? A web preview can draw the button, but the biometric prompt needs to come from the installed app.

[Despia Storage Vault](https://setup.despia.com/native-features/storage-vault#protect-a-sensitive-action-with-face-id) lets your JavaScript save a value that requires device authentication when you read it. In this guide you’ll build a small Next.js component that reveals a sample balance, hides it again when you leave the app and lets you retry after a cancellation.

**Use this for a local display preference.** Your server still decides who can access an account. Hiding text in React provides no protection for data already delivered to the browser. A successful marker read is not a server credential.

Use the iPhone steps in the [v0 guide to TestFlight and Google Play](https://blog.despia.com/v0-web-app-to-ios-android) to try Face ID in your installed Despia app.

## How the native call works

In your deployed v0 project, install the Despia SDK with NPM.

```bash
npm install despia-native
```

Set the project’s deployed HTTPS address as the Start URL in [Despia](https://despia.com/). Use an iOS build with Storage Vault available and test on a physical iPhone with Face ID enrolled. Keep the existing sign-in flow. The person should be signed in before reaching this screen.

Here are the two calls behind the interaction. They run in an async button handler after loading the default export from `despia-native`.

```javascript
await despia('setvault://?key=confirm&value=yes&locked=true')
const result = await despia('readvault://?key=confirm', ['confirm'])
```

The first line stores a harmless string. The **read** asks the device to authenticate. The second argument names the property to wait for. A successful response for this example looks like this.

```json
{ "confirm": "yes" }
```

Read `result.confirm` when the key is fixed. If the key is held in a variable called `key`, the equivalent expression is `result[key]`. The string `'yes'` is the value you wrote. Despia doesn’t send a face image or a biometric score to your app. Avoid testing just `if (result)` because even an empty object is truthy.

## Add the complete button and panel to v0

Create `app/BalancePreview.jsx`. Use this component instead of running the short example separately. The import happens inside the tap handler so your Next.js server never has to call a device API.

```jsx
'use client'

import { useEffect, useRef, useState } from 'react'

export default function BalancePreview() {
  const [visible, setVisible] = useState(false)
  const [busy, setBusy] = useState(false)
  const [notice, setNotice] = useState('Balance hidden')
  const active = useRef(false)

  useEffect(() => {
    const hide = () => {
      if (document.hidden) {
        setVisible(false)
        setNotice('Balance hidden')
      }
    }
    document.addEventListener('visibilitychange', hide)
    return () => document.removeEventListener('visibilitychange', hide)
  }, [])

  async function reveal() {
    if (active.current) return
    setVisible(false)
    const ua = navigator.userAgent.toLowerCase()
    if (!ua.includes('despia') || !ua.includes('iphone')) {
      setNotice('Open this example in the installed iPhone app.')
      return
    }
    active.current = true
    setBusy(true)
    setNotice('Waiting for confirmation…')
    try {
      const { default: despia } = await import('despia-native')
      await despia('setvault://?key=confirm&value=yes&locked=true')
      try {
        const result = await despia('readvault://?key=confirm', ['confirm'])
        if (result?.confirm !== 'yes') throw new Error('Not confirmed')
      } finally {
        await despia('setvault://?key=confirm&value=&locked=false')
      }
      if (!document.hidden) {
        setVisible(true)
        setNotice('Sample balance visible')
      } else {
        setNotice('Balance hidden')
      }
    } catch {
      setVisible(false)
      setNotice('Could not confirm. Try again or use account verification.')
    } finally {
      active.current = false
      setBusy(false)
    }
  }

  return (
    <section aria-labelledby="balance-title">
      <h2 id="balance-title">Sample balance</h2>
      <p>{visible ? '$124.50' : '••••••'}</p>
      {visible ? (
        <button type="button" onClick={() => {
          setVisible(false)
          setNotice('Balance hidden')
        }}>Hide balance</button>
      ) : (
        <button type="button" disabled={busy} onClick={reveal}>
          {busy ? 'Confirming…' : 'Show balance'}
        </button>
      )}
      <p role="status">{notice}</p>
    </section>
  )
}
```

Import the component from `app/page.jsx` and place it inside the authenticated portion of your page. The value in the example is fictional. Reserve the `confirm` key for this action so you don’t overwrite an existing Vault value.

```jsx
import BalancePreview from './BalancePreview'

export default function Page() {
  return <main><BalancePreview /></main>
}
```

If your dashboard already has a page component, add only the import and `<BalancePreview />`. When switching users, unmount the previous account’s panel. Provide your normal account verification option alongside it.

## What should happen on the phone?

| Action | Expected screen |
| --- | --- |
| Open the dashboard | Masked amount and Show balance |
| Tap twice quickly | A single confirmation attempt |
| Cancel or fail verification | The balance stays hidden |
| Confirm on the enrolled phone | The sample amount and Hide balance |
| Leave after revealing, then return | The balance is masked again |

If the browser message appears on the phone, check whether you opened the page in Safari. If no prompt appears in the app, confirm the build supports Storage Vault and inspect the order of the two calls. Writing the marker alone won’t display Face ID.

For a different use case, such as keeping a stored value between launches, review the [full Storage Vault reference](https://setup.despia.com/native-features/storage-vault). To try this interaction with your existing v0 interface, [create a Despia iOS build](https://despia.com/).