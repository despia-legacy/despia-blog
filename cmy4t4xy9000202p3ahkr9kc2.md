---
title: "Keep a QR Code Bright in an iOS or Android WebView App"
seoTitle: "Keep a QR Code Bright in an iOS or Android WebView App"
seoDescription: "Keep a QR code bright in a mobile WebView app with Despia. Choose between maximum brightness and preventing dimming, then restore normal screen behavior."
datePublished: 2026-12-26T19:23:33.722Z
cuid: cmy4t4xy9000202p3ahkr9kc2
slug: webview-mobile-app-qr-code-screen-brightness
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/731993dc-5083-4c35-b620-eb643ea2f02b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/731993dc-5083-4c35-b620-eb643ea2f02b.png
tags: javascript, ios, android

---

If a QR code looks sharp on your website but people keep turning up their phone’s brightness at the scanner, you can handle the display change in your mobile app. A white background changes the page color. Despia’s [screen brightness commands](https://setup.despia.com/native-features/screen-brightness) let you control how the phone behaves while that screen is visible.

This feature is for showing a code to another scanner. Reading a barcode through the camera is a separate task.

Use the [WebView publishing walkthrough](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) to install your Despia app on iPhone and Android before scanning a ticket.

## Which mode should I choose?

| Screen | Mode | Effect |
| --- | --- | --- |
| A pass held under a reader | on | Maximum brightness and no automatic dimming or lock |
| A longer display session | auto | Normal brightness management with automatic dimming and lock suppressed |
| The rest of the app | off | Return control to the operating system |

Run `npm install despia-native` in your NPM project and add the import to the client module that controls the code screen.

```javascript
import despia from 'despia-native'
```

When the code becomes visible, use this direct call.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('scanningmode://on')
```

For the longer session, replace `on` with `auto`. To finish, use the same environment check in the screen’s exit handler.

```javascript
if (isDespia) despia('scanningmode://off')
```

Keep `isDespia` accessible to both handlers. In a framework, put the exit call in the screen’s cleanup path as well as handling any case where a modal hides without unmounting.

## Build a QR dialog that releases brightness on dismissal

Here’s an example for a plain HTML WebView app. It uses a native HTML dialog, so dismissing with the close control and canceling the dialog both lead to the same `close` listener. Provide a test QR image at `/sample-pass.png`. Don’t put a real membership pass in your public files.

```html
<button id="show-pass" type="button">Show membership code</button>
<dialog id="pass" aria-labelledby="pass-title">
  <h2 id="pass-title">Membership code</h2>
  <img id="code" alt="Sample membership code" width="280" height="280">
  <p id="feedback" role="status"></p>
  <form method="dialog"><button>Close code</button></form>
</dialog>
<style>
  #pass { border: 0; border-radius: 20px; padding: 24px; background: white; color: #161616; }
  #code { display: block; width: min(70vw, 280px); height: auto; }
  #pass::backdrop { background: rgb(0 0 0 / 60%); }
</style>
```

Put the following in the browser module with the SDK import above. Use it instead of the isolated commands. It assumes the dialog is the only owner of scanning mode.

```javascript
const native = /despia/i.test(navigator.userAgent)
const dialog = document.querySelector('#pass')
const image = document.querySelector('#code')
const feedback = document.querySelector('#feedback')
let ready = false
let bright = false

function updateDisplay() {
  const wanted = dialog.open && ready && !document.hidden
  if (wanted === bright) return
  bright = wanted
  if (native) despia(wanted ? 'scanningmode://on' : 'scanningmode://off')
}
image.onload = () => {
  ready = true
  feedback.textContent = 'Hold the code under the reader.'
  updateDisplay()
}
image.onerror = () => {
  ready = false
  feedback.textContent = 'Code unavailable. Close and try again.'
  updateDisplay()
}
document.querySelector('#show-pass').onclick = () => {
  ready = false
  feedback.textContent = 'Loading code…'
  dialog.showModal()
  image.src = '/sample-pass.png'
}
dialog.addEventListener('close', updateDisplay)
document.addEventListener('visibilitychange', updateDisplay)
window.addEventListener('pagehide', () => {
  ready = false
  updateDisplay()
  if (dialog.open) dialog.close()
})
```

The three conditions answer different questions. `dialog.open` tells you whether the pass is visible in this interface. `ready` confirms the image loaded. `document.hidden` describes the current document’s visibility. If someone closes the dialog while the image is loading, the late load event won’t brighten the next screen.

Try a broken image path in staging. Expect an error message with no brightness change. Restore the image and open the dialog. Now test the close button and the system dismissal gesture. If a client router removes the dialog without closing it, call `dialog.close()` and `updateDisplay()` in the route’s teardown before removing the element. A single-page route change may never trigger `pagehide`.

## Why does the rest of my app stay bright?

A close button covers one way out. A swipe, back navigation or automatic redirect can skip that button. Check each route out of the screen.

In a simulated bridge we captured the commands for a complete visit and for one with the exit step omitted. The complete visit ended with `off`. The incomplete visit left `on` as the last command. That check catches a missing instruction without measuring screen brightness.

[Build the app in Despia](https://despia.com/) and start the device at a comfortable midrange brightness. Open the code, scan it, return using the phone’s back gesture and inspect the next page. Repeat with a cancelled presentation. Keep the bright interval as short as the task allows.

If the code belongs to a pass people need at the door, [add the pass to Apple Wallet](https://blog.despia.com/webapp-apple-wallet-mobile-app) so they have another way to retrieve it.