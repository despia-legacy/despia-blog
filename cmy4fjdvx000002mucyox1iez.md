---
title: "How to Add a Native Share Sheet to a v0 Mobile App"
seoTitle: "How to Add a Native Share Sheet to a v0 Mobile App"
seoDescription: "Open a native share sheet from a v0 mobile app using Despia and Next.js. Keep query parameters intact and give browser users a public link they can copy."
datePublished: 2026-12-26T13:02:52.922Z
cuid: cmy4fjdvx000002mucyox1iez
slug: v0-native-share-sheet-nextjs
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4c44b68d-b0f8-4bb0-933f-bbc5b238d79c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4c44b68d-b0f8-4bb0-933f-bbc5b238d79c.png
tags: javascript, react, nextjs, v0

---

If you want someone to share a page from your v0 mobile app, the easy mistake is to send the address you’re currently testing. A link that opens perfectly for you can ask the recipient to sign in to Vercel.

Choose a public destination first. Then use the [Despia share dialog](https://setup.despia.com/native-features/share-dialog) to open the iOS or Android sharing options from your Next.js button.

If sharing works only in the browser so far, [build the v0 project for iPhone and Android](https://blog.despia.com/v0-web-app-to-ios-android) with Despia.

## What should the recipient receive?

Try a link with two filters and a section of the page.

```text
https://example.com/walks?day=1&area=west#map
```

Replace the example domain and path with your own public page. Open it in a signed-out browser. Check both filters and the map. Leave session tokens and private preview links out of the message.

## Add the Share button in v0

Install the Despia SDK with NPM in your web project.

```bash
npm install despia-native
```

For a v0 project using Next.js App Router, create `app/walks/options.json`. This small example offers two days and two areas. It intentionally excludes the user’s current session and any preview-only query parameters.

```json
{
  "days": [1, 2],
  "areas": [
    { "id": "west", "label": "West bank" },
    { "id": "east", "label": "East bank" }
  ]
}
```

Create `app/walks/Actions.jsx`. Replace `https://example.com` with your own production site. The rendered link is always visible. That makes the destination inspectable in preview and gives browser users a fallback when the native command isn’t available.

```jsx
'use client'
import { useState } from 'react'
import options from './options.json'

export default function Actions() {
  const [day, setDay] = useState('1')
  const [area, setArea] = useState('west')
  const [notice, setNotice] = useState('')
  const link = new URL('/walks', 'https://example.com')
  link.searchParams.set('day', day)
  link.searchParams.set('area', area)
  link.hash = 'map'

  async function share() {
    setNotice('Use the public link below if sharing is unavailable.')
    if (!/despia/i.test(navigator.userAgent)) return
    const { default: despia } = await import('despia-native')
    if (!despia.permissions?.includes('shareapp')) return
    const text = encodeURIComponent('Walks & cafés')
    const url = encodeURIComponent(link.href)
    despia('shareapp://message?=' + text + '&url=' + url)
  }

  return <section>
    <label>Day <select value={day} onChange={e => setDay(e.target.value)}>
      {options.days.map(n => <option key={n} value={n}>{n}</option>)}
    </select></label>
    <label>Area <select value={area} onChange={e => setArea(e.target.value)}>
      {options.areas.map(item => <option key={item.id} value={item.id}>
        {item.label}
      </option>)}
    </select></label>
    <button type="button" onClick={share}>Share this walk</button>
    <p role="status">{notice}</p>
    <a style={{ overflowWrap: 'anywhere' }} href={link.href}>{link.href}</a>
  </section>
}
```

Import `Actions` into the existing walks page with `import Actions from './Actions'` and render `<Actions />`. The receiver must already understand the two public filters. Give the map section `id="map"` so the fragment has a destination.

## Check what the receiving page reads

`options.areas[0].label` is “West bank”, but the query string uses `options.areas[0].id`, which is `west`. On the receiving page, read the query and fragment in client code. This is a local check for the sample URL, independent of the native share sheet.

```javascript
const received = new URL('https://example.com/walks?day=1&area=west#map')
const selection = {
  day: received.searchParams.get('day'),
  area: received.searchParams.get('area'),
  target: received.hash
}
```

Expect `{"day":"1","area":"west","target":"#map"}`. The day comes back as a string. If your filters compare it to a number, normalize it before matching. Switch the form to day two and East bank. The visible destination should change to `/walks?day=2&area=east#map` without a page reload.

## Why does the second filter disappear?

An ampersand separates the message from the URL in the Despia command. Your destination also contains an ampersand between the two filters. Encode each value separately so that inner ampersand travels as `%26`.

With the original selection, look for `day%3D1%26area%3Dwest%23map` inside the encoded URL. Decode the URL parameter once and compare it with the link displayed under the button.

That verifies the outgoing string. To check delivery, [build your app with Despia](https://despia.com/), share to a messaging app on each platform and open the received link on a second phone. Opening the sheet alone doesn’t tell you someone sent the message.