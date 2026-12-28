---
title: "How to Build a Mobile App With v0 for iOS and Android"
seoTitle: "How to Build a Mobile App With v0 for iOS and Android"
seoDescription: "Build a mobile app with v0 and Despia from your first prompt to the App Store and Google Play. Try a working Next.js example with native haptics and more."
datePublished: 2026-12-26T13:05:37.495Z
cuid: cmy4fmwvg000102t4a2e0ho53
slug: v0-web-app-to-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1e7287d9-c744-417f-8386-d5a07bffbd56.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1e7287d9-c744-417f-8386-d5a07bffbd56.png
tags: mobile-development, nextjs, vercel, v0

---

If you want to build a mobile app with v0 and publish it on the App Store and Google Play, you can start with a Next.js web app, deploy it to Vercel and use [Despia](https://despia.com/) to create your iOS and Android builds. Your server routes can stay on Vercel. Your React components can call native features through the Despia SDK.

In this guide we’ll start with a blank project and build **Pocket Walks**. You choose how much time you have, browse walks that fit, open a route and save it. Inside the installed app, a successful save triggers a native haptic. In the browser, the same button still works.

![Pocket Walks in a mobile browser showing the 30 minute filter and a saved walk](https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2a28dbbe-f241-419d-8f8a-519574afc14f.png)

These are screenshots of the running example in a mobile-sized Chromium browser. The walks are fictional sample data. We’ll cover what we tested locally and what you need to check on an actual phone. Allow additional time for account setup, builds and store review.

**Already have a v0 project?** Keep your screens. Start with the Vercel deployment section and use the save button as a pattern for your first native interaction. If your app already authenticates users, pay particular attention to the section about signing in on a fresh install.

## What does Despia add to a v0 project?

Imagine someone selects **20 min**. The screen sends a request to `/api/walks?max=20`. The server decides which walks to return. When the user taps a row, Next.js serves the details at `/walk/pier`. The server still needs to run after you put the app on a phone.

This is where the hosted approach is useful. You can continue changing the product in v0, use Vercel for the parts that need a server and configure the mobile build in Despia. You don’t have to turn an authenticated server route into a collection of static files just to show it in the app.

| Part of Pocket Walks | Where it runs | What to test |
| --- | --- | --- |
| List and time selector | React in the browser or installed app | Switching between filters changes the list. |
| Walk lookup | Next.js on the server | Invalid requests return an error. |
| Saved state | Local storage in the current web context | The saved walk survives a reload on that install. |
| Haptic on save | Despia on the phone | A successful save triggers one native command. |
| Store distribution | Despia builds and your store accounts | Testers can install and open the correct version. |

This example deliberately starts without accounts, paid plans or a database. You can finish the core interaction before introducing credentials. Later sections show where sign-in, push and paid access belong if your own product needs them.

## 1. Give v0 a prompt with an observable result

Open a project in [v0](https://v0.app/). Start with the user journey. A prompt that only asks for a mobile-friendly design can produce an attractive list where all the buttons do exactly the same thing.

> Create a mobile-first Next.js App Router project called Pocket Walks. Use JavaScript, React and plain CSS. Give the user 20, 30 and 60 minute choices. Default to 30. Fetch walks from a same-origin GET route at /api/walks?max=30. Each walk has id, title, minutes and hint. Open a separate detail URL for each ID. Include loading, empty and retry states. A saved walk must remain saved after reloading the detail URL. Do not add maps, authentication or external APIs yet. Show me the files you changed and how I can test each filter.

When the preview appears, press every time option. Ask v0 to show the file that handles the request. The [v0 full-stack guide](https://v0.app/docs/full-stack-apps) explains how projects can include backend logic. Inspect your generated project before applying the code below. If you see `src/app` rather than `app`, use that directory consistently. Don’t add a second App Router tree.

You can compare the generated app with this complete implementation. For a local copy, use an empty directory with a supported Node.js installation and run the following commands. In an existing v0 project, keep the installed framework versions and add only `despia-native`.

```bash
npm init -y
npm install next react react-dom despia-native
npm pkg set scripts.dev="next dev" scripts.build="next build --webpack" scripts.start="next start"
```

Here’s the file tree for the example. The brackets in `[id]` are part of the folder name.

```text
app/
  layout.jsx
  walks.css
  data.js
  page.jsx
  api/walks/route.js
  walk/[id]/page.jsx
  walk/[id]/save.jsx
```

The example was compiled with Next.js 16.5.3, React 19.3.1 and `despia-native` 1.0.28. If you use a different version, check your project’s lockfile and run the build before publishing. You can inspect installed versions with `npm ls next react react-dom despia-native`.

## 2. Give the phone a real server endpoint

Add the following records to `app/data.js`. The short IDs allow you to change the name of a walk later without breaking a saved URL.

```javascript
export const walks = [
  { id: 'pier', title: 'The old pier', minutes: 18,
    hint: 'Start at the clock. Follow the water to the pier and return.' },
  { id: 'park', title: 'Fig tree loop', minutes: 24,
    hint: 'Enter by the fountain. Circle the orchard and return by the lawn.' },
  { id: 'hill', title: 'Observatory hill', minutes: 42,
    hint: 'Take the east steps. Return by the winding garden path.' }
]
```

Now create `app/api/walks/route.js`. The [Next.js Route Handler](https://nextjs.org/docs/app/api-reference/file-conventions/route) reads the selected time from the URL and accepts exactly three values. When the request is invalid, the app receives an HTTP 400 response.

```javascript
import { walks } from '../../data'

export function GET(request) {
  const limit = new URL(request.url).searchParams.get('max')
  if (!['20', '30', '60'].includes(limit)) {
    return Response.json({ error: 'Choose 20, 30 or 60 minutes' }, { status: 400 })
  }
  return Response.json({
    walks: walks.filter(walk => walk.minutes <= Number(limit))
  })
}
```

Once the remaining files are in place, start the app with `npm run dev`. Open the development URL printed by your terminal and append `/api/walks?max=20`. The response should look like this.

```json
{
  "walks": [
    {
      "id": "pier",
      "title": "The old pier",
      "minutes": 18,
      "hint": "Start at the clock. Follow the water to the pier and return."
    }
  ]
}
```

The outer object contains `data.walks`. The first record is `data.walks[0]`, and its title is `data.walks[0].title`. A list component calling `data.map()` would fail because the array lives one level deeper. The details link uses `walk.id`. A row can move when the filter changes, so its position is a poor identifier.

Try `/api/walks?max=abc` as well. You should see an error instead of a list. This simple test tells you whether the server is responding correctly before you start debugging your phone.

## 3. Render the list in a mobile React screen

Create `app/page.jsx`. This is a [Client Component](https://nextjs.org/docs/app/getting-started/server-and-client-components) because it responds to taps and updates state. The URL is relative. That lets a preview use its own server and the production app use its production server.

```jsx
'use client'

import Link from 'next/link'
import { useEffect, useState } from 'react'

export default function Home() {
  const [max, setMax] = useState(30)
  const [retry, setRetry] = useState(0)
  const [rows, setRows] = useState([])
  const [status, setStatus] = useState('Loading walks…')

  useEffect(() => {
    const controller = new AbortController()
    setRows([])
    setStatus('Loading walks…')
    fetch('/api/walks?max=' + max, { signal: controller.signal })
      .then(async response => {
        if (!response.ok) throw new Error('Request failed')
        const data = await response.json()
        if (!Array.isArray(data.walks)) throw new Error('Missing walks')
        if (controller.signal.aborted) return
        setRows(data.walks)
        setStatus(data.walks.length ? '' : 'No walks fit this time.')
      })
      .catch(() => {
        if (!controller.signal.aborted) setStatus('Could not load walks.')
      })
    return () => controller.abort()
  }, [max, retry])

  return <main>
    <small>POCKET WALKS</small>
    <h1>Time for a walk?</h1>
    <div role="group" aria-label="Time available">
      {[20, 30, 60].map(n =>
        <button key={n} aria-pressed={max === n}
          onClick={() => setMax(n)}>{n} min</button>
      )}
    </div>
    <p role="status">{status}</p>
    {status === 'Could not load walks.' &&
      <button onClick={() => setRetry(retry + 1)}>Retry</button>}
    {rows.map(walk =>
      <Link key={walk.id} href={'/walk/' + walk.id}>
        <small>{walk.minutes} MIN</small>
        <strong>{walk.title} →</strong>
      </Link>
    )}
  </main>
}
```

Try this sequence. Select 60, then quickly choose 20. A slow response for 60 should never replace the newer list. The effect cancels the previous request when the selection changes. If the API returns an empty array, the screen says **No walks fit this time.** If the server fails, the reader gets a **Retry** button.

For your own project, ask v0 the following question before connecting your real data.

> Show the JSON returned by my list endpoint using invented records. Point to the exact array property that the page maps over. Show how the page behaves if that property is missing, if the list is empty and if the request takes five seconds. Keep authentication and database credentials on the server.

You don’t need to send customer records or tokens into the chat to get a useful answer.

## 4. Open a real detail route and add native feedback

Save this as `app/walk/[id]/page.jsx`. A user can now open a walk from a link and reload it without first visiting the homepage. An unknown ID uses the framework’s missing-page response.

```jsx
import Link from 'next/link'
import { notFound } from 'next/navigation'
import { walks } from '../../data'
import Save from './save'

export default async function Walk({ params }) {
  const { id } = await params
  const walk = walks.find(item => item.id === id)
  if (!walk) notFound()
  return <main>
    <Link href="/">← All walks</Link>
    <small>{walk.minutes} MIN</small>
    <h1>{walk.title}</h1>
    <p>{walk.hint}</p>
    <Save key={walk.id} id={walk.id} />
  </main>
}
```

The **All walks** link consistently returns to the homepage with its default selection. If you want to preserve a filter across shared links, put the selected time in the URL and validate it on return. Avoid making an account screen depend on browser history alone. A user can arrive directly from a notification.

In `app/walk/[id]/save.jsx`, add the client-side button. For an existing v0 project the NPM command is `npm install despia-native`. Import the SDK in the component that owns the interaction.

```jsx
'use client'

import { useEffect, useState } from 'react'
import despia from 'despia-native'

export default function Save({ id }) {
  const key = 'walk:' + id
  const [saved, setSaved] = useState(null)
  const [error, setError] = useState('')

  useEffect(() => {
    try {
      setSaved(localStorage.getItem(key) === 'yes')
    } catch {
      setError('Storage unavailable on this device.')
    }
  }, [key])

  return <>
    <button disabled={saved === null} aria-pressed={saved === true}
      onClick={() => {
        try {
          if (saved) localStorage.removeItem(key)
          else localStorage.setItem(key, 'yes')
        } catch {
          setError('Change could not be saved.')
          return
        }
        setError('')
        setSaved(!saved)
        if (!saved && navigator.userAgent.toLowerCase().includes('despia')) {
          despia('successhaptic://')
        }
      }}>
      {saved ? 'Remove saved walk' : 'Save walk'}
    </button>
    <p role="status">{error || (saved ? 'Saved on this device' : '')}</p>
  </>
}
```

The native call is a single line, `despia('successhaptic://')`. Place it **after** the save succeeds. If you save a record on your backend, wait for the authenticated request to succeed before announcing success. If the request fails, show a recovery action and leave the original state intact.

Our key for the pier is `walk:pier`. Pick **Save walk** and refresh. The button should read **Remove saved walk**. Removing the walk should clear that key without triggering a second success haptic. Check the [haptics reference](https://setup.despia.com/native-features/haptic-feedback) before changing the feedback style.

Local storage belongs to this origin and browser context. A walk saved in Safari may be absent from an installed app. A second device won’t know about this selection. For durable, cross-device favorites, store the walk ID against the authenticated account on your server and reconcile it when the user signs in.

## 5. Give the layout room around the notch and home indicator

The layout belongs in `app/layout.jsx`. If v0 already generated a root layout with fonts, providers or analytics, merge the viewport settings and stylesheet import into that file. Keep the existing providers.

```jsx
import './walks.css'

export const viewport = {
  width: 'device-width',
  initialScale: 1,
  viewportFit: 'cover'
}

export default function Layout({ children }) {
  return <html lang="en"><body>{children}</body></html>
}
```

Apply this CSS in `app/walks.css`. It gives the document one owner for the device insets. Buttons wrap at narrow widths. The layout leaves ordinary browser zoom available.

```css
* { box-sizing: border-box }
body { margin: 0; background: #f5f3eb; color: #123b32;
  font: 18px/1.5 system-ui, sans-serif }
main {
  max-width: 34rem; margin: auto;
  padding-top: calc(2rem + var(--safe-area-top, env(safe-area-inset-top, 0px)));
  padding-bottom: calc(2rem + var(--safe-area-bottom, env(safe-area-inset-bottom, 0px)));
  padding-left: calc(1.3rem + var(--safe-area-left, env(safe-area-inset-left, 0px)));
  padding-right: calc(1.3rem + var(--safe-area-right, env(safe-area-inset-right, 0px)));
}
small { font-size: .75rem; font-weight: 750; letter-spacing: .12em }
h1 { font: bold 3rem/1.04 Georgia, serif; letter-spacing: -.04em;
  margin: 1rem 0 1.7rem }
div[role=group] { display: flex; gap: .4rem; flex-wrap: wrap }
button { min-height: 48px; padding: .65rem 1rem; font: inherit;
  border: 1px solid #326255; background: transparent;
  color: inherit; border-radius: 2rem }
button[aria-pressed=true] { background: #123b32; color: white }
a { display: block; padding: 1.25rem; background: white;
  color: inherit; border-radius: 1.3rem; margin-bottom: 1rem;
  text-decoration: none }
a strong { display: block; font-size: 1.4rem }
a:has(strong) { border-left: .45rem solid #e98b49 }
a:nth-of-type(even) { border-color: #719989 }
```

Despia can supply the `--safe-area-*` values. The browser’s `env()` value is the fallback. A regular browser with neither value still gets the design padding. See the [Despia safe area examples](https://setup.despia.com/native-features/safe-areas) and the [Next.js viewport options](https://nextjs.org/docs/app/api-reference/functions/generate-viewport).

Rotate an actual phone. Open the longest title and try a larger text size. When you add a fixed toolbar later, account for the space it occupies so it doesn’t cover the final row. If you see double padding at the top, look for another layout component applying the same inset.

## 6. Test the project before you publish from v0

Run `npm run build` and then `npm start` for the production version of the local example. Your own project might use a different package manager. Use the corresponding scripts in its package file.

We built the example locally. The production output classified the home page as static and both the API and the detail route as dynamic. That’s why a successful homepage screenshot tells you very little about whether the entire app works.

| Action | Expected result |
| --- | --- |
| Start at 30 minutes | The old pier and Fig tree loop appear. |
| Switch to 60 minutes | Observatory hill joins the list. |
| Switch to 20 minutes | Only The old pier remains. |
| Open `/walk/pier` and save | The saved message appears and survives a reload. |
| Request `/walk/invalid` | The server returns 404 in the sample build. |
| Return an empty walks array | The page shows the empty message. |
| Simulate an HTTP 503, restore the endpoint and tap Retry | The list reappears. |

We exercised these paths in Chromium. We also simulated the Despia bridge to check that the first save dispatched one haptic command. A simulated bridge can confirm the command string and timing. Check the physical vibration on a supported phone with feedback enabled.

## 7. Publish on Vercel and choose the right URL

Use [v0’s deployment workflow](https://v0.app/docs/deployments) to publish your project. In the corresponding Vercel project, identify the production domain. A branch preview can be correct today and still be the wrong place to send every installed customer next month.

Open these three addresses in a private browser tab on your phone. Replace the host with your actual production domain.

```text
https://your-domain.example/
https://your-domain.example/api/walks?max=20
https://your-domain.example/walk/pier
```

If the homepage works and the API returns a 404, check the root directory and deployment target. If it returns HTML instead of JSON, inspect redirects and access rules. A login page returned with an HTTP 200 can still break `response.json()`.

If Vercel asks the tester to join your team, check [Deployment Protection](https://vercel.com/docs/deployment-protection). Use a production address accessible to your intended customers. Keep private previews protected. An app with private user data should still authenticate its customers.

Check that the frontend never tries to call `localhost` in production. On a phone, that address points at the device itself. A separate API needs a reachable HTTPS endpoint and the correct authentication and origin settings.

## 8. Turn the Vercel deployment into a Despia mobile app

[Create your Despia project](https://despia.com/). In **Dynamic App Store Source**, paste the production HTTPS page that should launch on a fresh install. For Pocket Walks that’s the homepage. If you have a marketing website at the root and a product under `/app`, use the product address.

1. Set your app’s display name. Upload your app icon and launch artwork following the requirements for each platform.
2. Choose the iOS bundle identifier and Android package name. For a new project you might choose `com.yourcompany.pocketwalks`. Verify availability in your own developer accounts. An existing app update needs the correct existing identity and signing arrangement.
3. Select only the integrations you actually plan to ship. The core example doesn’t require you to configure billing, push credentials or location access.
4. Connect your store accounts as described below. Generate a test build before you ask customers to install anything.
5. On the installed version, open a walk, save it, leave the page and come back. Check both the state and the native feedback. Confirm that the mobile app reaches the same production API you tested in the browser.

The important decision is how much of your existing product you can keep. If your project uses server actions, request cookies or authenticated routes, your hosted deployment still serves them. For a project you plan to package as local files, [compare the same Next.js route in Despia and Capacitor](https://blog.despia.com/despia-vs-capacitor-v0-nextjs-ssr) before deciding how to deliver the frontend.

## 9. Make sign-in survive a real mobile session

Pocket Walks works anonymously. If your v0 project already uses accounts, test authentication before adding paid features. A developer signed in on a laptop can miss a production redirect that fails for every new customer.

Open your app while signed out. Sign in with a dedicated test account. Open a private page, close the app and launch it again. For an OAuth flow, confirm that the browser returns to the right destination and that the server can read the session. Check the [Next.js cookies API](https://nextjs.org/docs/app/api-reference/functions/cookies) if the private page depends on server-side cookies.

Try a second account on the same phone. Its private records should replace the first account’s records. If your interface shows the previous person’s favorites while refreshing, change the cache keys or clear the private state on logout. Avoid using a cached browser flag as proof that a request is authorized.

A useful prompt for your own repository follows.

> Trace sign-in from the first tap through the provider callback to the first authenticated server request. List the callback hosts and the environment variable names used in production. Do not print secret values. Show how logout clears account-specific caches. Identify the smallest test that would reveal a session belonging to the wrong account.

## 10. Offer a native reminder with OneSignal

Suppose your customer wants a reminder when a new route becomes available. Offer that choice after they save a walk. Give them the option to continue using the app without reminders.

Create a OneSignal application with the native iOS and Android platforms. Configure Apple push credentials and the correct Firebase project for Android. Follow [OneSignal’s current Firebase instructions](https://documentation.onesignal.com/docs/en/android-firebase-credentials) for the credentials used by the provider. Keep server API keys off the phone.

In Despia Editor open **App → Settings → Integrations → OneSignal**. Follow the [integration guide](https://setup.despia.com/native-features/onesignal/introduction). If you want to control the prompt yourself, disable **Automatic Prompt** and create a fresh build with that configuration.

Here’s an optional client component for that build. Save it as `app/reminders.jsx` and render `<Reminders />` in an account or settings page. Import it from the matching relative path. This example checks permission and gives the user an action. Sending and targeting the message happen separately.

```jsx
'use client'
import { useState } from 'react'
import despia from 'despia-native'

export default function Reminders() {
  const [status, setStatus] = useState('')
  return <section>
    <button onClick={async () => {
      if (!navigator.userAgent.toLowerCase().includes('despia')) {
        setStatus('Open the mobile app')
        return
      }
      setStatus('Checking…')
      try {
        const { nativePushStatus } = await despia(
          'checkNativePushPermissions://', ['nativePushStatus']
        )
        setStatus(nativePushStatus || 'Status unavailable')
      } catch {
        setStatus('Check again later')
      }
    }}>Check reminder permission</button>
    <p role="status">{status}</p>
    {status === 'notDetermined' &&
      <button onClick={() => {
        setStatus('Check again after answering')
        despia('registerpush://')
      }}>Allow route reminders</button>}
    {(status === 'denied' || status === 'disabled') &&
      <button onClick={() => {
        despia('settingsapp://')
      }}>Open notification settings</button>}
  </section>
}
```

On Android, `disabled` alone can’t tell you why notifications are off. On iOS, someone who already denied the permission may need to open settings. On either platform, check the status again after returning. An authorized operating system setting alone doesn’t prove a particular OneSignal subscription is receiving messages.

Send a test message to your own test subscription. Verify the notification arrives, opens the intended walk and behaves sensibly when the account is signed out. For account-specific messages, use the [OneSignal identity and routing guide for v0](https://blog.despia.com/v0-native-push-notifications-onesignal). Keep the signing secret on your backend.

## 11. Sell an optional subscription with RevenueCat

If your product offers paid route collections, you can present a native paywall inside the installed app. Decide what the customer gets before creating products. For example, a monthly and a yearly product might both grant the same `premium` entitlement.

1. Create the appropriate store products in App Store Connect and Play Console. Match the app identifiers you entered in Despia.
2. In RevenueCat connect each store app and import the corresponding products. Attach them to the entitlement, assign packages to an offering and configure the offering’s paywall.
3. Open **App → Settings → Integrations → RevenueCat** in Despia, enter the platform-specific public SDK keys and follow the [RevenueCat setup guide](https://setup.despia.com/payments/revenuecat/introduction). Rebuild before testing native purchases.
4. For an account-based product, identify the customer before showing an offer. Follow the [v0 purchase walkthrough](https://blog.despia.com/v0-mobile-app-in-app-purchases-revenuecat) to associate the correct account and verify existing access. Avoid using an email address as a public account identifier.

The optional component below assumes a configured native build with current-user paywall support and a customer already identified. It shows how to distinguish a dismissal from a change in access. Place it in `app/membership.jsx` and mount one copy on the signed-in membership screen. If you already own these callbacks centrally, keep their logic there so screens don’t overwrite each other.

```jsx
'use client'
import { useEffect, useState } from 'react'
import despia from 'despia-native'

export default function Membership() {
  const [label, setLabel] = useState('Open the mobile app')
  useEffect(() => {
    if (!navigator.userAgent.toLowerCase().includes('despia')) return
    window.onRevenueCatCustomer = customer => {
      const ids = customer?.entitlements?.active
      if (customer?.ok !== true || !Array.isArray(ids)) {
        setLabel('Access unknown')
        return
      }
      setLabel(ids.includes('premium') ? 'Premium active' : 'View plans')
    }
    window.onRevenueCatResult = outcome => {
      if (outcome?.source !== 'paywall') return
      if (outcome.cancelled) {
        setLabel('Offer closed')
        return
      }
      setLabel('Checking access')
      despia('revenuecat://customer')
    }
    setLabel('Checking access')
    despia('revenuecat://customer')
    return () => {
      delete window.onRevenueCatCustomer
      delete window.onRevenueCatResult
    }
  }, [])
  return <section>
    <p role="status">{label}</p>
    {label === 'View plans' &&
      <button onClick={() => {
        setLabel('Opening offer')
        despia('revenuecat://launchPaywall')
      }}>View plans</button>}
    {['Access unknown', 'Offer closed'].includes(label) &&
      <button onClick={() => {
        setLabel('Checking access')
        despia('revenuecat://customer')
      }}>Refresh access</button>}
  </section>
}
```

In a successful customer response, `customer.entitlements.active` contains entitlement identifiers. Here’s a shortened example.

```json
{"ok":true,"entitlements":{"active":["premium"]}}
```

The component should show **Premium active** for that response. An empty array means the queried customer doesn’t currently have that entitlement. An error means you haven’t established access. Don’t sell someone a second subscription because a lookup failed.

The paywall is responsible for its localized store presentation. For a custom screen, use the matching product’s `priceString` and confirm the period. Never infer the monthly product from its array position. Include a restore route in your production experience and test it on a clean install. Enforce access to paid content on your own server using [verified RevenueCat data](https://setup.despia.com/best-practices/backend/revenuecat/webhooks).

## 12. Publish the iPhone app with Despia and TestFlight

For App Store distribution you’ll need Apple Developer Program access and permission to work on the correct app. Create the matching App Store Connect record for a new app. For an update, use your existing record.

In App Store Connect follow the [Despia iOS automatic publishing instructions](https://setup.despia.com/deployment/apple-ios/automatic) to create the **App Manager** API key required for this workflow. In Despia go to **Publish → iOS → Build Settings → Add Development Team**. Provide the private key, Key ID and Issuer ID through the publishing interface. Never commit the private file to your v0 project.

Choose **Publish App** for iOS. Monitor the build and allow time for Apple to process the upload. In [TestFlight](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/), make the processed build available to your intended testers. Check the version and build number on the phone before investigating missing functionality.

Give a tester a specific task. Ask them to find a walk under 20 minutes, open it from a cold launch, save it and return to it. For your production app, replace fictional content with real, useful material you have rights to use. The tutorial by itself is a development example. Apple evaluates the actual product under its [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).

Prepare accurate screenshots, product information, privacy disclosures and review notes. Give reviewers a working account if required. Select the tested build for the intended app version and submit the completed version for review. Our [v0 App Store guide](https://blog.despia.com/publish-v0-app-apple-app-store) covers the release handoff in more detail.

## 13. Publish the Android app through Google Play

Create or open the Play Console app and check its package name. Follow [Despia’s Android publishing guide](https://setup.despia.com/deployment/google-android/automatic) to configure signing and the upload workflow you intend to use. Keep publishing credentials separate from any service account you use for purchase verification.

Build a signed Android App Bundle for Google Play. For an existing release, use a higher version code and verify the upload signing credentials. An APK can be useful for direct device testing, but the Play installation path is worth testing separately.

Start an internal test release. Add your testers, share the opt-in link and install with an eligible account. Check the Android Back action from the detail page. Try a narrow screen, rotate the phone, change notification permissions and reopen the app from the launcher. For purchases, verify the store test account and product availability on the track.

Complete the store listing, app access information and applicable policy forms. Check [Google Play’s current testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465) for your account. An internal test is different from the closed testing requirements some accounts must meet before production. Follow the [v0 Android release guide](https://blog.despia.com/publish-v0-android-app-google-play) to prepare the appropriate track.

## 14. Ship the next change without breaking existing installs

After your first release, try a small edit in v0. Change a walk description and publish it to Vercel. Open the production URL and then reopen the page inside the installed app. Once the app loads the fresh response, the wording should match.

If the website changed and the app didn’t, check the production domain, cached responses and service worker before creating another build. The [v0 deployment troubleshooting guide](https://blog.despia.com/v0-mobile-app-old-version-production-deployment) shows how to identify the web release a phone actually loaded.

| Change | Delivery path |
| --- | --- |
| Fix text on an existing detail page | Deploy the web change and verify cache behavior. |
| Change the server’s filtering rules | Deploy the backend and test the existing request format. |
| Add an SDK that isn’t in installed builds | Configure it in Despia, rebuild and distribute the update. |
| Add an entitlement or native permission | Update the platform configuration and release a compatible build. |

Follow [Despia’s update guidance](https://setup.despia.com/best-practices/updates/overview). Check store requirements for material changes to what the app does. Keep a working fallback for older binaries while customers upgrade.

## What should you build next?

For a walking app, the next question is what happens when someone loses reception halfway through a route. Local storage remembers the saved ID in this example. It doesn’t cache the route, its directions or the Next.js server. Use the [v0 offline guide](https://blog.despia.com/v0-mobile-app-offline-nextjs-service-worker) to plan a real offline screen. If you want people to send a route to a friend, add the [native share sheet](https://blog.despia.com/v0-native-share-sheet-nextjs) to the detail page.

For your own project, pick the one action a person should be able to finish on a phone. Publish that route from v0, [connect the production URL to Despia](https://despia.com/) and test the action from an installed build. Once that works, you have a concrete starting point for the next release.
