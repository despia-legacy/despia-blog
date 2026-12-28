---
title: "How to Add Native NFC to a Next.js Mobile App on iOS and Android"
seoTitle: "How to Add NFC to a Next.js Mobile App"
seoDescription: "Add NFC to a Next.js mobile app with Despia. Keep server rendering, call the native reader from a Client Component and write NFC tags on iOS and Android."
datePublished: 2026-12-24T07:53:22.672Z
cuid: cmy19lnny000002p35cs86zwp
slug: nextjs-nfc-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ad1cba60-3980-4817-add9-4bef33d85d8f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ad1cba60-3980-4817-add9-4bef33d85d8f.png
tags: javascript, ios, android, nfc, nextjs

---

If you’re trying to integrate NFC into Next.js, you’ll quickly run into a question the mobile tutorials tend to skip. Where does the NFC code go when your page renders on a server and the reader is on someone’s phone?

You can keep your Next.js app running on Vercel or your existing host. With Despia, the installed iOS and Android apps provide the native reader. Only the part of your interface that starts a scan and receives the result needs to run on the client.

Keep the lookup on your server when you [build and publish your Next.js app for both stores](https://blog.despia.com/nextjs-mobile-app-server-rendering) with Despia.

## Do I have to export my Next.js app as static HTML?

No. Use your deployed production URL in Despia. Server Components, Route Handlers and the rest of your backend can stay on the server. A Route Handler can process a value after the phone reads it, but it can’t start a scan on that phone.

For iOS, enable **NFC Tag Reading** on the main App ID under **Certificates, Identifiers & Profiles → Identifiers** in [Apple Developer](https://developer.apple.com/account/). In Despia, open **App → Addons**, enable **NFC** and install fresh native builds on your test phones.

## Which file needs use client?

Use the component that already handles the Scan and Write buttons. If it isn’t a Client Component yet, add [the client directive](https://nextjs.org/docs/app/api-reference/directives/use-client) before its imports. The parent page and layout can stay on the server.

Install the NPM package from your Next.js project.

```bash
npm install despia-native
```

At the top of the client file, use the following. If the directive is already there, add just the import.

```javascript
'use client'

import despia from 'despia-native'
```

## Pass server data into a client-side NFC lookup

Suppose you want a scan to reveal the correct guide for a machine. Start with two public guides and keep their destinations under your control. The reader only supplies the lookup value. It cannot choose an arbitrary destination.

In `app/machines/page.jsx` return a Client Component from the server page.

```jsx
import Scanner from './Scanner'

export default function Machines() {
  const guides = [
    { code: 'MX-1', title: 'Mixer setup', path: '/manuals/mixer' },
    { code: 'PR-2', title: 'Printer setup', path: '/manuals/printer' }
  ]
  return <Scanner guides={guides} />
}
```

Use existing routes for the two manual paths. Any data passed to this component can reach the browser, so keep private records and credentials on the server.

In `app/machines/Scanner.jsx` use the following complete component. The same effect handles cleanup when the page unmounts.

```jsx
'use client'
import { useEffect, useState } from 'react'
import despia from 'despia-native'
import Link from 'next/link'

export default function Scanner({ guides }) {
  const [result, setResult] = useState(null)
  useEffect(() => {
    function receive(event) { setResult(event) }
    window.onNFCEvent = receive
    return () => {
      if (window.onNFCEvent === receive) delete window.onNFCEvent
    }
  }, [])
  const guide = result?.type === 'read'
    ? guides.find(row => row.code === result.data)
    : null
  return <main>
    <h1>Machine manuals</h1>
    <button onClick={() => {
      setResult(null)
      if (/despia/i.test(navigator.userAgent)) despia('nfc://read')
      else setResult({ type: 'browser' })
    }}>Scan machine</button>
    <div role="status">
      {guide && <Link href={guide.path}>{guide.title}</Link>}
      {result?.type === 'read' && !guide && 'No matching manual'}
      {result?.type === 'dismissed' && 'Scan cancelled'}
      {result?.type === 'error' && result.error}
      {result?.type === 'browser' && 'Open the installed app'}
      {result?.type === 'write' && 'Written'}
    </div>
  </main>
}
```

Try this sample read.

```json
{
  "type": "read",
  "id": "04AB12",
  "data": "PR-2"
}
```

`result.data` matches `guides[1].code`. Expect a link labeled “Printer setup”. A tag containing a full URL should produce “No matching manual” in this particular implementation. The `browser` state is local UI feedback. It is never expected from Despia. Because all access to `window` and `navigator` is in the effect or click handler, the initial render can run on the server.

## Write a URL from Next.js

A link with multiple query parameters is a useful test. Use a writable test tag and put this in the Write button’s handler.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const value = 'https://example.com/?source=nfc&lang=en'
if (isDespia) despia('nfc://write?value=' + encodeURIComponent(value))
```

The URL is the payload. Encode the whole value once so its query parameters remain part of the tag content. A `write` event confirms completion. A `dismissed` event means the session was canceled. On `error`, check `event.error`.

## Why does the first scan work but the second screen misses the result?

Check which component registered `window.onNFCEvent`. A page change can unmount that component while the native interface is still open. If more than one route can scan, keep one listener in a persistent Client Component under the nearest shared layout. Registering a second callback overwrites the first.

Test with direct navigation to the page, a client-side route change and a full reload. None of those actions should trigger a scan until someone taps.

## Where should I look if a scan works only after a refresh?

Navigate to the NFC page from another route. Then load the same page directly. If only the direct visit works, check whether your client setup runs when the screen becomes available or only when the document first loads. For the button itself, the [React NFC example](https://blog.despia.com/react-web-app-nfc) separates user interaction from setup.

## Add native NFC to Next.js

Using a coding agent? [Connect the Despia documentation server](https://blog.despia.com/despia-mcp-server-stop-burning-credits-on-bad-code) and ask it to check the reader command before it changes your client component.

[See the supported NFC events](https://setup.despia.com/connectivity/nfc) or [build your Next.js mobile app with Despia](https://despia.com/).