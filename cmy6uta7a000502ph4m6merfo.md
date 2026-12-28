---
title: "Why Native Age Checks Fail in a Bolt.new Web App Preview"
seoTitle: "Bolt.new Preview, iFrames and Despia Age Checks"
seoDescription: "Diagnose a framed Bolt.new preview, move a native request into the top-level page and test the published URL inside your Despia mobile app."
datePublished: 2026-12-28T05:46:01.305Z
cuid: cmy6uta7a000502ph4m6merfo
slug: bolt-new-web-app-age-check-iframe
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ac988ec8-d6ab-4bb9-827b-f3df0c17011a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ac988ec8-d6ab-4bb9-827b-f3df0c17011a.png
tags: javascript, ios, android

---

If you’re building a web app on Bolt.new, resizing the preview to an iPhone is useful for checking your layout. It can’t tell you whether Apple will share a declared age range. There’s also a second issue that can survive deployment. Your button might live inside an embedded widget.

[Despia’s Age Assurance API](https://setup.despia.com/native-features/age-assurance) exposes the provider to the top-level page. A framed page can’t initiate the check. You can isolate the two problems before changing your SDK setup.

## Trace the button’s actual document

Use [Bolt’s preview controls](https://support.bolt.new/building/preview-controls) to inspect the screen. Add the following snippet to the document containing your button. If an external widget owns that document, put the diagnostic on a test page you control and compare it with the outer shell.

```html
<output id="context"></output>
<script>
  document.querySelector('#context').textContent = JSON.stringify({
    framed: window.self !== window.top,
    hasProvider: window.ageAssuranceAvailable === true
  })
</script>
```

The expression compares window references. It doesn’t read the parent’s URL or ask for permission. Example browser output for a framed page follows.

```json
{"framed":true,"hasProvider":false}
```

[Publish the Bolt project](https://support.bolt.new/bolt-cloud/hosting/publish) and open the same route directly. Seeing `framed` change to false while `hasProvider` stays false is expected in an ordinary browser. You have isolated the embedding issue. Now test the native runtime.

## Move the control above the widget

For a Vite web project, run `npm install despia-native`. Place this markup in the top-level `index.html` outside the iframe and outside any root element replaced by React. Use the existing embed in your app. The sample needs no widget to run.

```html
<button id="range" type="button" disabled>Check range</button>
<p id="notice" role="status">Check unavailable</p>
<script type="module" src="/range.js"></script>
```

Create `range.js` at the project root. Keep one handler in this document. The outer page can show a message without sending personal data to the widget.

```js
import despia from 'despia-native'

const button = document.querySelector('#range')
const notice = document.querySelector('#notice')
let ticket = null

if (window.self === window.top && despia.ageAssuranceAvailable === true) {
  window.onAgeAssuranceResult = v => {
    if (!ticket || ticket !== v?.requestId) return
    ticket = null
    button.disabled = false
    const gate = v.ok === true && v.status === 'shared'
      ? v.gates?.['18'] : null
    notice.textContent = gate === true ? 'Meets 18' :
      gate === false ? 'Below 18' : 'Range unresolved'
  }
  notice.textContent = 'Ready in the app'
  button.disabled = false
  button.onclick = () => {
    button.disabled = true
    notice.textContent = 'Waiting for your device'
    ticket = crypto.randomUUID()
    despia('ageassurance://check?id=' + ticket + '&gates=18')
  }
}
```

## Repeat the test inside the mobile app

Load your published HTTPS URL directly in [Despia](https://despia.com/). Enable **App → Addons → Age Assurance**, finish the provider configuration in the linked documentation and install a fresh build with a higher version code. A configured device should show **Ready in the app**. The framed copy should remain unavailable.

If the parent works and the widget still needs to change, render the alternative content in the parent when possible. Avoid broadcasting the verdict to every embedded frame. Keep authorization on your backend. A user who can modify page markup can also enable a disabled button.
