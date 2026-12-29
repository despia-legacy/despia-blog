---
title: "How to Update Your Lovable Mobile App Without Resubmitting It to the App Store"
seoTitle: "Lovable OTA Updates for iOS and Android with Despia"
seoDescription: "Use Lovable OTA updates with Despia to publish changes to your web interface on iOS and Android. Learn when to rebuild and how to fix a stale screen."
datePublished: 2026-12-23T09:30:00.000Z
cuid: cmxzxn28p000208ld5latgwqm
slug: lovable-ota-updates
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8daca95a-c97f-4ffb-8360-c4c013560b7e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8daca95a-c97f-4ffb-8360-c4c013560b7e.png
tags: ios, android, webview, ota, lovable

---

If you’ve turned your Lovable project into an iOS and Android app, do you have to submit a new version to both stores every time you change something in Lovable? With Despia, a change to an existing web screen can reach your installed app as soon as it loads the updated deployment.

That’s an over-the-air update, usually shortened to OTA. Here’s how to use it, what still requires a new build and what to check if your phone keeps showing the old version.

If the app hasn’t shipped yet, [publish the first Lovable build to the App Store and Google Play](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) with Despia.

## How do Lovable updates reach the installed app?

When you [connect your Lovable project to Despia](https://setup.despia.com/platform-support/lovable), you give Despia the published URL. The native iOS and Android apps open your interface from that address. They can also use native features included in the installed build.

Change a heading in Lovable, publish the project and open the production URL in a browser. Once you see the new heading there, load the page again in the installed app. You’ve just tested the entire update path without uploading another binary.

An already open page may still have the previous JavaScript in memory. Publishing doesn’t force an immediate refresh in every user’s hands.

## What can I change without another store submission?

| Change | How it reaches the installed app |
| --- | --- |
| Fix spacing, copy or validation on a web screen | Publish the updated web project |
| Change data returned by your backend | The app receives it on its next request |
| Use a native command the current build already supports | Publish the web code and check compatibility with older versions |
| Add a new permission, entitlement or native SDK | Build and distribute a new app version |
| Change the app icon packaged in the binary | Create a new native build |

A web deployment still has to respect the rules of each store. If a release materially changes the purpose or behavior of the app, review the applicable requirements before shipping it. [Despia’s update guide](https://setup.despia.com/best-practices/updates/overview) covers the distinction.

## Why does the website update while the mobile app stays the same?

Start with the URL in Despia. It’s common to have a Lovable preview, a published Lovable address and a custom domain open at the same time. Check the exact address the installed build uses, including any redirects.

Next, check your browser’s network panel. If the HTML still references an older JavaScript bundle, look at the deployment and caching headers before changing anything in the mobile app. If a service worker controls the page, check which version it serves when the phone goes back online.

There’s one more place to check if you enabled [Despia Local Server](https://setup.despia.com/local-server/reference). The app can load a downloaded web build from the device. Confirm that your deployment updates the files used by Local Server, then test a launch with a connection and a subsequent launch offline.

## What happens to users who haven’t updated the native app?

They can still receive the new web interface. That’s why it’s worth checking for a feature before displaying a control that depends on it.

For example, if you already use the Despia NPM package, you can check whether the installed runtime exposes contact records.

```javascript
import despia from 'despia-native'

const hasContactRecords = despia.contactsReadAvailable === true
```

Use that value to decide whether to offer the native option. Keep the existing web experience available on older builds. When a feature requires a native update, distribute the binary first and then enable the interface for versions that support it.

## What should I verify before rolling out a Lovable update?

Open the updated page on the oldest installed version you still support. Try the action that depends on the newest native feature. If the control is hidden, check that the fallback still completes the task. If your deployment also changes domains, use the [hosting migration checklist](https://blog.despia.com/move-off-lovable) before switching traffic.

## Show which Lovable release the phone actually loaded

When a customer sends a screenshot of an old button, you need two pieces of evidence. Which JavaScript bundle drew the screen? Which release does the deployment currently advertise? A version label fetched from the server alone can report the newest version even while an older bundle draws the interface.

For a root-hosted Vite project, put `release.json` in `public`. Use your own unique release ID for each deployment. Keep it public and leave credentials and user data out.

```json
{ "release": "web-104" }
```

Save this component as `ReleaseCheck.jsx` and render it in a support screen. Set the constant and the JSON value together for each build. In production, have the build process generate both from the same revision to avoid mistakes.

```jsx
import { useState } from 'react'

const bundled = 'web-104'

export default function ReleaseCheck() {
  const [remote, setRemote] = useState(null)
  const [busy, setBusy] = useState(false)
  const [error, setError] = useState('')
  async function check() {
    setBusy(true)
    setRemote(null)
    setError('')
    try {
      const response = await fetch('/release.json', { cache: 'no-store' })
      if (!response.ok) throw Error('HTTP ' + response.status)
      const data = await response.json()
      if (typeof data.release !== 'string' || !data.release) {
        throw Error('Missing release ID')
      }
      setRemote(data.release)
    } catch {
      setError('Could not check the deployment')
    } finally { setBusy(false) }
  }
  return <section>
    <p>Running web bundle: {bundled}</p>
    <button type="button" disabled={busy} onClick={check}>Check release</button>
    <p role="status">{error || (remote &&
      (remote === bundled ? 'Versions match' : 'Deployment reports ' + remote))}</p>
  </section>
}
```

Leave web-104 open on a test phone. Publish web-105 with both values changed, then tap Check release in the old screen. If `data.release` says web-105 while the bundle still says web-104, the open document hasn't switched bundles. Save any work before reloading. If both show web-104, compare the exact configured URL against a fresh browser request. A service worker or CDN can still affect the response despite the browser cache option.

These IDs describe your web deployment only. You still need to test native capability availability on an older installed binary. A matching web version cannot show whether someone has installed the latest native add-on.

## Keep publishing from Lovable

[Read how Despia handles OTA updates](https://setup.despia.com/best-practices/updates/overview) or [connect your Lovable app to Despia](https://despia.com/). You can keep one web project for your website and your installed mobile apps.

Moving to another host at the same time? [Check the native app’s dependencies on the old domain](https://blog.despia.com/change-hosting-without-breaking-your-native-app) before switching traffic.