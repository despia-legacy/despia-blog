---
title: "How to Publish a v0 App on the Apple App Store"
seoTitle: "How to Publish a v0 App on the Apple App Store"
seoDescription: "Publish a v0 app on the Apple App Store with Despia. Prepare your iOS build, test the production login in TestFlight and write useful App Review notes."
datePublished: 2026-12-26T13:04:56.518Z
cuid: cmy4fm19f000002kfevfi7enq
slug: publish-v0-app-apple-app-store
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/51812fda-b784-4441-9b9d-dfa4515c3869.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/51812fda-b784-4441-9b9d-dfa4515c3869.png
tags: ios, app-store, nextjs, v0

---

Already published your v0 app on Vercel? You can use that deployment to build an iPhone app with [Despia](https://despia.com/). Your Next.js server stays where it is, and Apple receives a signed build through App Store Connect.

## Give your iPhone app the right v0 address

In v0, [publish to Vercel](https://v0.app/docs/deployments) and open the production domain. Copy the published URL into **Dynamic App Store Source** in a [new Despia project](https://v3.despia.com/). Choose a route an ordinary customer can open. A reviewer who encounters Vercel deployment protection needs access to your site before they can even reach your app login.

Set the app’s name, artwork and bundle ID. If the app depends on a hardware feature, configure it before building and plan how a reviewer can exercise the flow.

## Connect Despia to App Store Connect

1. [Register the bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic) for the app and the extensions in your build. In App Store Connect go to **Apps → + → New App**, choose iOS and select the matching main bundle ID.
2. In **Users and Access → Integrations**, create a team API key with the **App Manager** role. Keep its .p8 file out of v0 and your Vercel project.
3. In Despia, select **Publish → iOS → Build Settings → Add Development Team**. [Upload the key file, enter the Key ID and Issuer ID](https://setup.despia.com/deployment/apple-ios/publishing-credentials) and save.
4. Choose **Publish App**. After Apple processes the build, assign it to an internal TestFlight group and invite an eligible tester. Install it from TestFlight and finish sign-in on a phone without your v0 session.

## Send the tested app to Apple

Take screenshots from the installed product, complete the listing and privacy answers and include access details. Attach the tested build. Choose **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). For an example of what to put in the review notes, see the equipment lookup below before you send it.

[Publishing the Android app too?](https://blog.despia.com/publish-v0-android-app-google-play) You can use the same Vercel deployment.

## Make the review task reproducible without your personal data

For a concrete v0 example, imagine a maintenance app that identifies equipment with an NFC tag and shows a service history. A reviewer without that exact tag should still be able to explore a clearly labeled sample record. The sample cannot demonstrate an actual scan. Keep the real scan flow available and explain what hardware or test materials it needs.

Create `app/examples/equipment.json` with fictional records. Give the example a normal route visible to customers rather than a hidden review-only mode. Never put credentials or production customer records in this file.

```json
[
  {
    "id": "demo-pump",
    "name": "Pump A",
    "history": [
      { "id": "v1", "date": "2026-04-01", "work": "Filter replaced" },
      { "id": "v2", "date": "2026-05-03", "work": "Seal checked" }
    ]
  },
  { "id": "demo-fan", "name": "Fan B", "history": [] }
]
```

For a Next.js App Router project, add `app/examples/page.jsx`. Reuse your existing record detail view if you have one. The example below shows both a populated history and an empty state.

```jsx
'use client'
import { useState } from 'react'
import equipment from './equipment.json'

export default function Examples() {
  const [id, setId] = useState(equipment[0].id)
  const selected = equipment.find(item => item.id === id)
  return <main>
    <h1>Sample equipment</h1>
    <p>These fictional records show how service history works. No tag was scanned.</p>
    <label>Equipment
      <select value={id} onChange={event => setId(event.target.value)}>
        {equipment.map(item => <option key={item.id} value={item.id}>
          {item.name}
        </option>)}
      </select>
    </label>
    <section aria-live="polite">
      <h2>{selected.name}</h2>
      {!selected.history.length && <p>No service visits recorded.</p>}
      <ul>{selected.history.map(visit => <li key={visit.id}>
        <time dateTime={visit.date}>{visit.date}</time> · {visit.work}
      </li>)}</ul>
    </section>
  </main>
}
```

`equipment[0].history[1].work` is **Seal checked**. That gives you an exact result to verify instead of a vague instruction to “check the equipment screen”. Link to `/examples` from the equipment screen, then try the route on the published domain and in the TestFlight build.

For this example your review notes could say, “Open Equipment, choose Sample equipment, then select Pump A. The history shows two visits, including Seal checked. Switch to Fan B to see the empty state. These records are examples. Use Scan tag on the Equipment screen for the physical NFC workflow.” Add the actual instructions for accessing and testing that hardware workflow. Sample data doesn’t replace required access to the real service.

## Rehearse the review in TestFlight

Install the build on a phone without your development session. Use the account you intend to provide for review. If sign-in sends a code to your own phone, the reviewer may get stuck. Provide a working review path and keep the backend available.

Use this outline in the private review notes, replacing every bracket.

```text
Start at [screen] and choose [sign-in option].
Use the demo account supplied in the review fields.
Open [tab], tap [action] and expect [visible result].
The app requests [permission] here because [purpose].
If access is declined, [explain the available path].
```

Record the Vercel deployment you tested. Recheck that path if you deploy again. Complete the listing, screenshots, privacy disclosures and review details, then [select the build and submit it to Apple](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). A successful TestFlight install is only the rehearsal.
