---
title: "Fix Lost Age Check Callbacks With Grok Build (Formerly Cursor)"
seoTitle: "Grok Build (Formerly Cursor) and Despia Age Callbacks"
seoDescription: "Use Grok Build to trace overwritten callbacks in a single-page app and keep a delayed Despia age result tied to its original request."
datePublished: 2026-12-28T05:46:02.003Z
cuid: cmy6utaqn000502p0hnsihl6r
slug: grok-build-cursor-web-app-age-callback
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/166faa3e-266c-4339-bac8-c72b2f6ac89b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/166faa3e-266c-4339-bac8-c72b2f6ac89b.png
tags: javascript, ios, android

---

An age check opens on your phone. You navigate back to settings, answer the system prompt and nothing changes. Before you ask Grok Build to reinstall the SDK, check whether the code that requested the result still owns the callback.

[Cursor is now Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623). If your project started in Cursor, you can use the same repository to investigate. The issue here is how a single-page web app handles a delayed native reply.

## Find every writer before changing the code

Run this from your Git repository. It searches tracked source files, so also check any new files you haven’t added yet.

```bash
git grep -n -E 'onAgeAssuranceResult|ageassurance://(check|resolve)' -- '*.js' '*.jsx' '*.ts' '*.tsx' '*.vue' '*.svelte'
```

Two routes assigning `window.onAgeAssuranceResult` deserve attention. If the second route assigns a function while the first is waiting, the original callback is gone. A cleanup function that unconditionally deletes the global can break another route as well.

Give Grok Build the following investigation task.

> Trace one age request from click to callback. List the module that owns each assignment and the cleanup that runs on route change. Propose a persistent owner outside the router. Preserve the original request ID and prevent parallel prompts. Show me a failing navigation test before editing the app.

## Keep a status strip outside the route outlet

For a Vite single-page app, insert this beside the existing router root in `index.html`. It must stay mounted across client-side navigation. Install `despia-native` via NPM. Load the file once per document and remove competing assignments when you adopt it.

```html
<aside aria-label="Device age check">
  <button id="start-check" disabled>Request range</button>
  <output id="state">Unavailable</output>
</aside>
<script type="module" src="/age-owner.js"></script>
```

Save `age-owner.js` at the web root. This instrument reports whether the reply reached the correct request. It doesn’t grant any permissions.

```js
import despia from 'despia-native'

const view = document.querySelector('#state')
const start = document.querySelector('#start-check')
let inFlight = null

window.onAgeAssuranceResult = result => {
  if (!inFlight || result?.requestId !== inFlight) return
  inFlight = null
  start.disabled = false
  view.textContent = result.status === 'shared' && result.ok === true
    ? 'Range received' : 'No shared range'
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
window.onAgeAssuranceResult({requestId:'old', status:'shared', ok:true})
```

The strip should still say **Awaiting reply**. Replace the quoted string `'old'` with the expression `window.testId` and repeat. Expect **Range received**. Replaying that event should have no effect. A shared range can still leave `result.gates?.['18']` unknown.

For a real run, remove the temporary script, reload the page, enable **App → Addons → Age Assurance** in [Despia](https://despia.com/), complete the [store configuration](https://setup.despia.com/native-features/age-assurance) and install a rebuilt app with an increased version code. Test a delayed reply with the same account. A full page reload destroys this owner. Treat logout separately, invalidate outstanding IDs and clear the retained verdict before another account uses the device.
