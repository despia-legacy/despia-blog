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

In a Next.js App Router project, save this as `app/Actions.jsx`. The click handler runs on the phone after the page has loaded.

```text
'use client'
import despia from 'despia-native'

export default function Actions() {
  return <button onClick={() => {
    const isDespia = navigator.userAgent.toLowerCase().includes('despia')
    const text = 'Walks & cafés'
    const url = 'https://example.com/walks?day=1&area=west#map'
    if (isDespia && despia.permissions?.includes('shareapp')) {
      despia('shareapp://message?=' + encodeURIComponent(text) + '&url=' + encodeURIComponent(url))
    } else {
      document.querySelector('output').textContent = url
    }
  }}>Share</button>
}
```

In `app/page.jsx`, add `import Actions from './Actions'`. Place the button and a single output element together inside the returned markup.

```text
<div>
  <Actions />
  <output aria-live="polite" />
</div>
```

This example assumes one output on the page. In a browser the visitor gets a link to copy. In a Despia build that lists `shareapp` among its [available commands](https://setup.despia.com/native-features/native-compliance), the button requests the native share sheet. Older builds without that list get the link.

## Why does the second filter disappear?

An ampersand separates the message from the URL in the Despia command. Your destination also contains an ampersand between the two filters. Encode each value separately so that inner ampersand travels as `%26`.

We ran this component locally in Chromium with a simulated native bridge. A browser and a simulated app missing the command both displayed the URL. With the command available, one tap sent one request containing `day%3D1%26area%3Dwest%23map`.

That verifies the outgoing string. To check delivery, [build your app with Despia](https://despia.com/), share to a messaging app on each platform and open the received link on a second phone. Opening the sheet alone doesn’t tell you someone sent the message.
