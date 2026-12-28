---
title: "How to Add an Age Range Check to a Lovable Web App on iOS and Android"
seoTitle: "Lovable Web Apps and Native Age Checks With Despia"
seoDescription: "Use a React component to show a native age check in a Despia build while keeping the same Lovable website usable in a mobile browser."
datePublished: 2026-12-28T05:45:49.368Z
cuid: cmy6ut0zf000402ph3us11rwx
slug: lovable-web-app-native-age-range-react
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c18c24d3-216f-468e-ad14-7a37173a8905.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c18c24d3-216f-468e-ad14-7a37173a8905.png
tags: ios, react, android

---

You’ve built your app in Lovable. A user opens it in Safari and sees a button asking Apple for an age range. They tap it and nothing happens. Why does that same button work inside your installed app?

A phone-sized screen tells you very little about the APIs behind it. If you [publish a Lovable website](https://docs.lovable.dev/features/publish) and load that web project in [Despia](https://despia.com/), you can serve the same React page to both audiences. Let the installed build tell the page whether to show the action.

## Check which Lovable project you’re editing

Look for the React DOM page that renders your settings or account screen. This guide uses HTML elements in a web project. If your [Lovable mobile project](https://docs.lovable.dev/features/mobile-apps) renders React Native components, keep that implementation separate. This snippet expects a document and the Despia web bridge.

Paste this into Lovable to locate the right file.

> Find the web account settings component. Show which routes mount it and whether the project already assigns window.onAgeAssuranceResult. Keep the browser fallback visible. Do not change auth, add a birthday field, or infer native support from screen width.

## Add one React card to the web page

Add the [NPM dependency](https://docs.lovable.dev/tips-tricks/npm-packages) with `npm install despia-native`. In `src/AgeCard.jsx` use the following standalone component. Mount one `<AgeCard />` in settings. If your app already routes native events centrally, put the response logic there instead.

```jsx
import { useEffect, useRef, useState } from 'react'
import despia from 'despia-native'

export default function AgeCard() {
  const id = useRef(null)
  const [ready, setReady] = useState(false)
  const [busy, setBusy] = useState(false)
  const [text, setText] = useState('Device check unavailable here')

  useEffect(() => {
    if (despia.ageAssuranceAvailable !== true) return
    const reply = v => {
      if (!id.current || v?.requestId !== id.current) return
      id.current = null
      setBusy(false)
      const result = v.ok === true && v.status === 'shared'
        ? v.gates?.['18'] : null
      setText(result === true ? 'Meets 18' :
        result === false ? 'Below 18' :
        v.status === 'declined' ? 'Sharing declined' : 'No definite answer')
    }
    window.onAgeAssuranceResult = reply
    setText('Check whether the shared range meets 18')
    setReady(true)
    return () => {
      id.current = null
      if (window.onAgeAssuranceResult === reply)
        delete window.onAgeAssuranceResult
    }
  }, [])

  return <section aria-label="Age range">
    <p role="status">{text}</p>
    {ready && <button type="button" disabled={busy} onClick={() => {
      if (id.current) return
      id.current = crypto.randomUUID()
      setText('Waiting for device')
      setBusy(true)
      despia('ageassurance://check?id=' + id.current + '&gates=18')
    }}>Check range</button>}
  </section>
}
```

## Test the same URL twice

First publish the web change. Open the HTTPS account URL on your phone in a regular browser. You should see **Device check unavailable here** with no dead button. Keep the rest of the account page accessible.

Next enable **App → Addons → Age Assurance** in Despia. Follow the [provider setup](https://setup.despia.com/native-features/age-assurance) for your bundle ID or Play listing, increase the version code and install the new binary. Open that same route as the top-level page. On a supported configuration, tap **Check range**.

Here’s a shortened example where the person shared a range but the threshold remains unresolved.

```json
{"ok":true,"status":"shared","gates":{"18":null}}
```

The real callback also carries the request ID. The matching screen should say **No definite answer**. On Android, compare your Play Console age boundaries with 18 before changing the React code. If the button never appears in the installed app, inspect `despia.ageAssuranceReason` and confirm you installed the rebuild. A Lovable web publish cannot add the missing native library.
