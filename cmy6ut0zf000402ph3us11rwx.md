---
title: "Add Native Age Checks to a Lovable Web App With Despia"
seoTitle: "Add Native Age Checks to a Lovable Web App With Despia"
seoDescription: "Add Apple and Google age checks to a Lovable web app with Despia. Build one React card that adapts to Safari, Android and the installed iPhone app."
datePublished: 2026-12-28T05:45:49.368Z
cuid: cmy6ut0zf000402ph3us11rwx
slug: lovable-web-app-native-age-range-react
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/636bdee2-2ebe-466d-b171-1df7e341bf64.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/636bdee2-2ebe-466d-b171-1df7e341bf64.png
tags: ios, react, android

---

If you want an age check in the mobile app you built with Lovable, you can keep your existing React web project. [Despia](https://despia.com/) lets the installed iPhone and Android apps request a native age range from the same React settings page you serve to browsers.

To test the request outside Lovable’s preview, [take the published Lovable app through TestFlight and Google Play testing](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) with Despia.

## Connect the published Lovable site

Open your web project and [publish it in Lovable](https://docs.lovable.dev/features/publish). Copy the stable production address, sign in as a test customer and navigate to the account screen. Set the HTTPS launch URL under **Dynamic App Store Source** in Despia. Your backend stays where it is.

Enable **App → Addons → Age Assurance**. On the Apple App ID enable Declared Age Range and refresh the provisioning profile. In Google Play Console configure the terms and age bands under **App content → Age signals**. Use the [provider checklist](https://setup.despia.com/native-features/age-assurance) and make a fresh build with an increased version code.

## Check which Lovable project you’re editing

Look for the React DOM page that renders your settings or account screen. This guide uses HTML elements in a web project. If your [Lovable mobile project](https://docs.lovable.dev/features/mobile-apps) renders React Native components, keep that implementation separate. This snippet expects a document and the Despia web bridge.

Paste this into Lovable to locate the right file.

> Read https://setup.despia.com/native-features/age-assurance first. Explain what forgetting a result changes on the device and what account data remains on our server. Find the web account settings component. Show which routes mount it and whether the project already assigns window.onAgeAssuranceResult. Keep the browser fallback visible. Do not change auth, add a birthday field, or infer native support from screen width.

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

Open that same route as the top-level page. On a supported configuration, tap **Check range**.

Here’s a shortened example where the person shared a range but the threshold remains unresolved.

```json
{"ok":true,"status":"shared","gates":{"18":null}}
```

The real callback also carries the request ID. The matching screen should say **No definite answer**. On Android, compare your Play Console age boundaries with 18 before changing the React code. If the button never appears in the installed app, inspect `despia.ageAssuranceReason` and confirm you installed the rebuild. A Lovable web publish cannot add the missing native library.

## Release the same React card to both audiences

Once you’ve reviewed the Lovable change, test sign-out while the account page is open. Clear the displayed result and reset the retained answer with `despia('ageassurance://forget')` on logout inside Despia. Retire outstanding requests before letting a second account use the device.

Use [Despia](https://despia.com/) to send the iOS build to TestFlight and the Android build to a Play testing track. Compare the new account card with the browser version before you submit the builds.
