---
title: "Add an Age Check to a Grok Build Mobile App With Despia"
seoTitle: "Add an Age Check to a Grok Build Mobile App With Despia"
seoDescription: "Add an age check to a Grok Build web app with Despia. Keep native replies working across route changes and test late callbacks before your mobile release."
datePublished: 2026-12-28T05:46:02.003Z
cuid: cmy6utaqn000502p0hnsihl6r
slug: grok-build-cursor-web-app-age-callback
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/380031f2-d221-4e6d-b8c6-fd104089ea66.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/380031f2-d221-4e6d-b8c6-fd104089ea66.png
tags: javascript, ios, android

---

If you’ve built a single-page web app in Grok Build, you can use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=grok-build-cursor-web-app-age-callback&utm_content=home_1) to request a native age range on iOS and Android. Put the request in a part of the app that stays mounted as people navigate. That way someone can move between screens while the system is still waiting for an answer.

To run the callback outside the Grok preview, [build and publish your Grok Build app on iOS and Android](https://blog.despia.com/grok-build-mobile-app-ios-android) with Despia.

## Start with the web app you built in Cursor or Grok Build

[Cursor is now Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623). Open the existing repository, deploy its web frontend and set the production HTTPS address as your **Dynamic App Store Source** in Despia. Enable **App → Addons → Age Assurance** and [configure your Apple or Google provider](https://setup.despia.com/native-features/age-assurance). Install a new build with an increased version code.

Ask Grok Build to identify the root element that survives client-side navigation. In React that may be the layout containing your router outlet. In a plain Vite app you can put the control just above the root element. Either way, a single owner needs to receive the response.

## Keep a status strip outside the route outlet

For a Vite single-page app, insert this beside the existing router root in `index.html`. It must stay mounted across client-side navigation. Install `despia-native` via NPM. Load the file once per document and remove competing assignments when you adopt it.

```html
<aside aria-label="Device age check">
  <button id="start-check" disabled>Request range</button>
  <output id="state">Unavailable</output>
</aside>
<script type="module" src="/age-owner.js"></script>
```

Save `age-owner.js` at the web root. The strip only displays a matching result. It doesn’t grant any permissions.

```js
import despia from 'despia-native'

const view = document.querySelector('#state')
const start = document.querySelector('#start-check')
let inFlight = null

window.onAgeAssuranceResult = result => {
  if (!inFlight || result?.requestId !== inFlight) return
  inFlight = null
  start.disabled = false
  const gate = result.ok === true && result.status === 'shared'
    ? result.gates?.['18'] : null
  view.textContent = gate === true ? 'Meets 18' :
    gate === false ? 'Below 18' : 'No definite answer'
}

if (despia.ageAssuranceAvailable === true) {
  view.textContent = 'Ready'
  start.disabled = false
  start.onclick = () => {
    if (inFlight) return
    inFlight = crypto.randomUUID()
    start.disabled = true
    view.textContent = 'Awaiting reply'
    despia('ageassurance://check?id=' + inFlight + '&gates=18')
  }
}
```

## Prove the navigation fix

For a browser-only rehearsal on localhost, add this temporary script immediately before the module tag in your development copy. It lets the SDK see a synthetic capability and captures the command locally. Keep this out of deployed pages and native builds.

```html
<script>
  window.ageAssuranceAvailable = true
  Object.defineProperty(window, 'despia', {
    configurable: true,
    set(command) {
      window.testId = new URL(command).searchParams.get('id')
    }
  })
</script>
```

Click **Request range**, then navigate inside the app without reloading the document. In the console, send this abbreviated synthetic reply.

```js
window.onAgeAssuranceResult({requestId:'old', status:'shared', ok:true, gates:{18:true}})
```

The strip should still say **Awaiting reply**. Replace the quoted string `'old'` with the expression `window.testId` and repeat. Expect **Meets 18**. Replaying that event should have no effect. A shared range can still leave `result.gates?.['18']` unknown.

Remove the temporary script and reload before installing the real app.

## Find every writer before changing the code

Run this from your Git repository. It searches tracked source files, so also check any new files you haven’t added yet.

```bash
git grep -n -E 'onAgeAssuranceResult|ageassurance://(check|resolve)' -- '*.js' '*.jsx' '*.ts' '*.tsx' '*.vue' '*.svelte'
```

Two routes assigning `window.onAgeAssuranceResult` deserve attention. If the second route assigns a function while the first is waiting, the original callback is gone. A cleanup function that unconditionally deletes the global can break another route as well.

Give Grok Build the following investigation task.

> Read https://setup.despia.com/native-features/age-assurance first. Check how the response requestId is matched before you allow a second tap. Trace one age request from click to callback. List the module that owns each assignment and the cleanup that runs on route change. Propose a persistent owner outside the router. Preserve the original request ID and prevent parallel prompts. Show me a failing navigation test before editing the app.

## Put the check in your production layout

For a privacy-sensitive action, use `result.gates?.['18']` only on a successful shared reply. Read explicit true and false separately. An absent value is inconclusive. Route changes should preserve an outstanding request, while an account change should invalidate it. Keep your access checks on the server.

[Build the app in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=grok-build-cursor-web-app-age-callback&utm_content=home_2) and run one more navigation test from the installed version before releasing the update through your stores.
