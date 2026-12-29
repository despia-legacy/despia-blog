---
title: "Add Native Age Checks to a Bolt.new App With Despia"
seoTitle: "Add Native Age Checks to a Bolt.new App With Despia"
seoDescription: "Publish a Bolt.new web app, connect it to Despia and add an age range button for iOS and Android that works outside the embedded editor preview."
datePublished: 2026-12-28T05:46:01.305Z
cuid: cmy6uta7a000502ph4m6merfo
slug: bolt-new-web-app-age-check-iframe
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bc93fee4-5b11-4629-9892-a4ec924b43cc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bc93fee4-5b11-4629-9892-a4ec924b43cc.png
tags: javascript, ios, android

---

If you’re building a web app in Bolt.new and want to add Apple Declared Age Range or Google Play Age Signals, start with your published site. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=bolt-new-web-app-age-check-iframe&utm_content=home_1) loads that site inside the mobile app and connects its JavaScript to the operating system. The button can live alongside the settings you already built.

Use the published URL when you [connect Bolt.new to Despia and prepare your store builds](https://blog.despia.com/bolt-new-web-app-ios-android).

## Publish your Bolt project and connect it to Despia

[Publish the web app from Bolt](https://support.bolt.new/bolt-cloud/hosting/publish). Copy the deployed HTTPS address and open it directly on a phone. Set that address as **Dynamic App Store Source** in Despia. Keep the editor preview for layout work.

Go to **App → Addons → Age Assurance**. Enable the integration, follow the [Apple and Google setup](https://setup.despia.com/native-features/age-assurance) and install a new build with a higher version code. Adding the NPM dependency below changes your web project. Only the new binary contains the provider.

Give Bolt this instruction to locate the correct insertion point.

> Read https://setup.despia.com/native-features/age-assurance first. Compare the top-level app origin with the iframe origin before placing any provider check. Find the document that loads the app root. Show where the settings page mounts and whether the age button is inside an iframe. Place the control in the outer page. Keep the embedded widget isolated from the age response.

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

## Test the page your customers will open

Publish the change in Bolt and follow the navigation from the home page to settings in the [Despia build](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=bolt-new-web-app-age-check-iframe&utm_content=home_2). **Ready in the app** means the top-level page can make the request. Tap once. If the action is unavailable, confirm the top-level URL and installed build. If a test person declines, the screen should return to **Range unresolved** and allow a later attempt. Run this on both store test builds before submitting them.
