---
title: "How to Add Native NFC to a Mobile App Built with v0"
seoTitle: "How to Add Native NFC to a v0 Mobile App"
seoDescription: "Add NFC to a v0 mobile app with Despia. Keep your Vercel deployment, replace simulated scans and read or write real NFC tags on iOS and Android."
datePublished: 2026-12-24T07:53:28.907Z
cuid: cmy19lsgp000202qihw6yejc9
slug: v0-nfc-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/20d2b370-d66c-4d95-ac25-666624e8e396.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/20d2b370-d66c-4d95-ac25-666624e8e396.png
tags: javascript, ios, android, nfc, v0

---

If you’ve asked v0 to add NFC to your app, you may already have a Scan button and a screen that shows what a successful scan looks like. How do you get that button to open the actual NFC reader on an iPhone or Android phone?

You can leave your project hosted on Vercel. Despia builds the mobile apps with native NFC support, and v0 can connect your existing interface to two JavaScript commands.

## Which v0 deployment do you connect to Despia?

[Publish the project to Vercel](https://v0.app/docs/deployments) and open the production URL on your phone. Check that you can reach your app without first signing in to the Vercel team. Use that production address in Despia.

There’s a practical reason to do this before asking v0 to change the code. The v0 preview, a Vercel preview deployment and your production domain can all be showing different revisions. Your installed app needs to load the deployment you’re updating.

## Enable native NFC for iOS and Android

In [Apple Developer](https://developer.apple.com/account/), open **Certificates, Identifiers & Profiles → Identifiers**. Select the main iOS App ID you use in Despia, enable **NFC Tag Reading** and save.

In Despia, enable **NFC** under **App → Addons**. Generate and install new builds for the platforms you support. Deploying the site to Vercel doesn’t change the capabilities of the app on your phone.

## What should I ask v0 to change?

Paste this prompt into the existing project along with the SDK calls below.

```plaintext
Read https://setup.despia.com/connectivity/nfc before making changes.
Keep my existing interface. Install despia-native from NPM.
Remove any simulated scan timeout and placeholder tag data.
Register window.onNFCEvent once in the browser before a scan.
Call the native commands directly from the existing Scan and
Write buttons. Only show success when the matching event arrives.
```

The only import needed for NFC is the following.

```javascript
import despia from 'despia-native'
```

If your v0 project uses the Next.js App Router, keep this in the Client Component responsible for the controls. [The Next.js NFC guide](https://blog.despia.com/nextjs-nfc-mobile-app) explains where the client boundary belongs.

## Replace v0’s sample card with the actual NFC result

Give v0 a specific empty state. Before the first scan the card should have no identifier, no sample label and no green checkmark. After a read like this one, show the contents as the heading and the tag ID as secondary text.

```json
{
  "type": "read",
  "id": "04AB12",
  "data": "Desk 14"
}
```

Use `components/TagCard.jsx` in a React-based v0 project. Keep your existing layout and colors. This standalone JavaScript component includes the imports and handles both buttons. Mount it once.

```jsx
'use client'
import { useEffect, useState } from 'react'
import despia from 'despia-native'

export default function TagCard() {
  const [tag, setTag] = useState(null)
  const [message, setMessage] = useState('No scan yet')
  const [ready, setReady] = useState(false)
  const [text, setText] = useState('')

  useEffect(() => {
    function receive(event) {
      setTag(event.type === 'read' ? event : null)
      if (event.type === 'read') setMessage('Tag received')
      if (event.type === 'dismissed') setMessage('Cancelled')
      if (event.type === 'error') setMessage(event.error)
      if (event.type === 'write') setMessage('Written. Read back to verify.')
    }
    const native = /despia/i.test(navigator.userAgent)
    setReady(native)
    if (!native) setMessage('Open the installed app to scan')
    window.onNFCEvent = receive
    return () => {
      if (window.onNFCEvent === receive) delete window.onNFCEvent
    }
  }, [])

  return <section>
    <p role="status">{message}</p>
    {tag && <article>
      <h2>{tag.data || 'Empty label'}</h2>
      <small>Tag ID {tag.id || 'unavailable'}</small>
    </article>}
    <button type="button" disabled={!ready} onClick={() => {
      setTag(null)
      setMessage('Waiting for tag')
      despia('nfc://read')
    }}>Scan</button>
    <label>Replacement text
      <input value={text} onChange={e => setText(e.target.value)} />
    </label>
    <button type="button" disabled={!ready || !text.trim()} onClick={() => {
      const value = text.trim()
      setTag(null)
      setMessage('Waiting to write')
      despia('nfc://write?value=' + encodeURIComponent(value))
    }}>Write</button>
  </section>
}
```

Why does the JSX say `tag.data`? The callback stores the entire `event` object in React state. After React renders again, `tag.data` contains “Desk 14” and `tag.id` contains “04AB12”. The write callback deliberately clears the card. Keep the input separate so editing the replacement text cannot make it appear that a tag has already changed.

Only write to a disposable test tag. After the first successful scan, cancel a second scan. If “Desk 14” stays on screen, look for a second card that v0 left populated with preview data.

## How do I know the v0 mockup is gone?

Open the web preview with no native app running. Waiting a few seconds should never produce a tag value. Then install the Despia build, scan two tags with different known contents and cancel a third scan. Check that the interface shows each new value only after the phone reads it.

Once the native capability is installed, you can revise the layout and publish through Vercel without generating a new binary for every visual change.

## Does the scan still work after changing pages?

Start on a different screen and navigate to the scanner without reloading the app. Read a tag, leave the screen and return through the bottom navigation. Read a second tag with different content.

If the event appears in the console but the old screen updates, check which component owns the global callback. Assigning a second handler to the same window property replaces the first. Give the active scanner one owner and, when it unmounts, clear the handler only if it still owns it.

## How can I check the change v0 generated?

Review the diff around the button and the route that contains it. The reader belongs in the tap handler. The scan result belongs in the callback. Ask v0 to show exactly where each is registered. Then check that publishing a preview hasn’t changed the production URL your native build loads.

## What if the tag contains a link?

Display the destination before opening it. Treat the contents as untrusted input and only allow destinations your app supports. If the customer needs to send a public link to someone else, use the [v0 share sheet example](https://blog.despia.com/v0-native-share-sheet-nextjs).

## Turn your v0 project into a mobile app

If you only have a v0 preview, [choose a stable production URL for your build](https://blog.despia.com/turn-a-web-app-into-a-mobile-app) before testing the scanner on a phone.

[Read the Despia NFC reference](https://setup.despia.com/connectivity/nfc) or [connect your Vercel URL to Despia](https://despia.com/).

For the complete build process, follow [the v0 mobile app guide](https://blog.despia.com/v0-web-app-to-ios-android).
