---
title: "Save a Next.js Image to Photos From a Mobile App"
seoTitle: "Save a Next.js Image to Photos From a Mobile App"
seoDescription: "Save a Next.js image to the phone’s photo library with Despia. Choose the full-size public asset instead of a thumbnail, temporary Blob or preview URL."
datePublished: 2026-12-27T19:35:00.000Z
cuid: cmy68znak000002pabxwtey01
slug: nextjs-mobile-app-save-image-original-url
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/938862c7-a0b0-4fb8-86f3-236546e87248.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/938862c7-a0b0-4fb8-86f3-236546e87248.png
tags: javascript, mobile-development, nextjs

---

A customer saves a poster from your Next.js app and the downloaded image looks blurry. Before increasing the quality of every thumbnail, check which address the Save button sends to the phone.

For a [Despia mobile app](https://despia.com/), keep the optimized Next.js preview in the list. Give the Save button the full-resolution file URL from the same record. That way people can browse fifty posters without downloading fifty originals.

Try this with a poster whose dimensions you know. If the source is 2400 × 3600 and the preview is 400 × 600, you can tell which one reached Photos without judging the image by eye.

A responsive image can display a smaller file than the original poster. Keep an explicit download address for the full-size image.

Keep the image endpoint on your server when you [turn the Next.js project into an iOS and Android app](https://blog.despia.com/nextjs-mobile-app-server-rendering) with Despia.

## Pass the public asset to a Client Component

Use your [Server Component](https://nextjs.org/docs/app/getting-started/server-and-client-components) to look up the published poster and pass its public HTTPS image URL as `originalUrl`. You can still render the small preview separately.

## Keep an original and a preview in the same record

For a local example, create `app/posters/catalog.json`. Replace the sample URLs with your own publicly accessible test artwork. Give the small preview a different filename so you can tell at a glance which one you requested.

```json
[
  {
    "id": "summer",
    "title": "Summer program",
    "previewUrl": "https://images.example.com/summer-400.jpg",
    "originalUrl": "https://images.example.com/summer-2400.jpg"
  },
  {
    "id": "autumn",
    "title": "Autumn program",
    "previewUrl": "https://images.example.com/autumn-400.jpg",
    "originalUrl": "https://images.example.com/autumn-2400.jpg"
  }
]
```

`catalog[1].previewUrl` is the smaller autumn image. `catalog[1].originalUrl` is the one we want in Photos. If you read `img.currentSrc` instead, you get the resource selected for display. On a responsive page that could be an optimized derivative.

## Render the poster list on the server

Create `app/posters/page.jsx`. The page uses standard image elements for this test. You can keep your existing Next.js Image component in production. The important part is which field you pass to the save control.

```jsx
import catalog from './catalog.json'
import SavePoster from './SavePoster'

export default function Posters() {
  return <main>
    <h1>Event posters</h1>
    {catalog.map(poster => (
      <article key={poster.id}>
        <h2>{poster.title}</h2>
        <img src={poster.previewUrl} alt={poster.title}
          width={200} height={250} loading="lazy" />
        <SavePoster originalUrl={poster.originalUrl} />
      </article>
    ))}
  </main>
}
```

## Put the native command on the button

Run `npm install despia-native` in the Next.js project. Create `app/posters/SavePoster.jsx`. The ordinary link stays available even when the native command cannot open Photos.

```jsx
'use client'
import { useEffect, useState } from 'react'

export default function SavePoster({ originalUrl }) {
  const [native, setNative] = useState(false)
  const [message, setMessage] = useState('')
  useEffect(() => { setNative(/despia/i.test(navigator.userAgent)) }, [])

  async function save() {
    if (!native) return
    try {
      const { default: despia } = await import('despia-native')
      despia('savethisimage://?url=' + encodeURIComponent(originalUrl))
      setMessage('Save requested. Check your photo library.')
    } catch {
      setMessage('Could not start the request. Open the original instead.')
    }
  }

  return <div>
    {native && <button type="button" onClick={save}>Save to Photos</button>}
    <a href={originalUrl} target="_blank" rel="noopener noreferrer">Open original</a>
    <p role="status">{message}</p>
  </div>
}
```

The server supplies a URL string. The client encodes it as one command parameter, including any image transformation query string. A quality or width limit embedded in `originalUrl` still applies. Check the actual image dimensions even if the filename says “original”. The catch block handles errors starting the command. Permission decisions happen on the phone.

Only pass trusted URLs from your own catalog. [The native command](https://setup.despia.com/native-features/camera-roll) needs a publicly downloadable HTTPS image. A canvas data URL or a temporary Blob won’t work. Don’t make private user images public to meet that requirement.

## Run a two-resolution test

Use an original that measures 2400 by 3000 pixels and a visibly different 400-pixel preview. Check the original address in a signed-out browser. It should return image bytes, without a page around them.

Install the [Despia build](https://despia.com/), tap Save and check the saved file’s dimensions in Photos. Then test denied photo access. Keep a way to open the original available and avoid claiming that a tap alone saved the file.
