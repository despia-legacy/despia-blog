---
title: "How to Scan Documents With Native OCR in an iOS or Android WebView"
seoTitle: "Add document scanning to a web app with OCR"
seoDescription: "Add document scanning to a web app. Read multiple pages and photos on iOS and Android with Despia’s native OCR. Get editable text without a cloud OCR key."
datePublished: 2026-12-27T18:20:00.000Z
cuid: cmy66c9su000108i969jqhhmo
slug: webapp-ocr-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8e8c4e26-c60d-4522-a12a-16ca8853128b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8e8c4e26-c60d-4522-a12a-16ca8853128b.png
tags: javascript, ios, android, webview, ocr

---

Looking for a way to scan a document in your web app without uploading the image to an OCR service? Despia can open the phone’s document camera and return recognized text to your page on iOS and Android. Users can also choose an existing photo.

Use a sample receipt when you [test and submit your web app to the App Store and Google Play](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) with Despia.

## What does a multi-page scan return?

The phone can detect document edges and correct perspective before recognition. Your webpage gets the text of the confirmed batch, so it can present one editable result. If you need separate records, scan each document in its own request.

## Where should I load the document scanner?

Connect your published HTTPS form to a Despia test build. In the browser module shared by the camera and photo buttons, import the SDK once.

```javascript
import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
```

On a physical phone, try a two-page document with different headings. Keep a photo with a third heading nearby so you can tell which action produced the text.

## Get the recognized text back in your app

Register this callback in your browser code before the first scan. If you already use `window.onVisionEvent`, add the OCR branch to your existing callback so the other Vision features keep working.

Here’s a shortened example of a two-page test result. Use a first page headed “Inventory” and a second headed “Handover”. The individual lines below omit confidence values, as on Android.

```json
{
  "type": "ocr",
  "id": "scan",
  "status": "success",
  "text": "Inventory\n12 boxes\nHandover\nFriday",
  "lines": [
    { "text": "Inventory" },
    { "text": "12 boxes" },
    { "text": "Handover" },
    { "text": "Friday" }
  ]
}
```

`evt.text` provides the combined result for editing. `evt.lines[2].text` reads the third recognized line, not the third page. Line breaks don’t reliably identify page boundaries. For a workflow that needs one separate record per document, start a separate scan for each record.

## Keep the previous edit until the new scan is accepted

Add the following markup. The first textarea is the working document. The second is a candidate. A successful scan fills the candidate without replacing the work in progress.

```html
<label>Current document <textarea id="current" rows="6"></textarea></label>
<button id="scan" type="button">Scan document</button>
<button id="photo" type="button">Read a photo</button>
<p id="status" role="status"></p>
<section id="review" hidden>
  <label>New scan <textarea id="proposed" rows="6"></textarea></label>
  <details><summary>Recognized lines</summary><ol id="lines"></ol></details>
  <button type="button" id="accept">Replace current text</button>
  <button type="button" id="discard">Discard new scan</button>
</section>
```

Use this in the browser module with your SDK import after the markup exists. If another component owns the Vision callback, merge this branch into that handler. The two IDs distinguish a camera scan from a photo selection.

```javascript
const native = /despia/i.test(navigator.userAgent)
const scan = document.querySelector('#scan')
const photo = document.querySelector('#photo')
const status = document.querySelector('#status')
const current = document.querySelector('#current')
const proposed = document.querySelector('#proposed')
const review = document.querySelector('#review')
const lines = document.querySelector('#lines')
let pending = null
scan.disabled = photo.disabled = !native

window.onVisionEvent = evt => {
  if (evt.type !== 'ocr' || evt.id !== pending) return
  if (evt.status === 'queued') {
    status.textContent = 'Waiting for recognition…'
    return
  }
  pending = null
  if (evt.status !== 'success' || !evt.text?.trim()) {
    scan.disabled = photo.disabled = !native
    status.textContent = evt.status === 'dismissed' ? 'Scan cancelled.' : 'No usable text. Retry.'
    return
  }
  proposed.value = evt.text
  lines.replaceChildren()
  for (const line of evt.lines ?? []) {
    const row = document.createElement('li')
    row.textContent = line.text
    lines.append(row)
  }
  review.hidden = false
  status.textContent = 'Review the new document before replacing your text.'
}
scan.onclick = () => {
  if (!native || pending) return
  pending = 'scan'
  scan.disabled = photo.disabled = true
  despia('vision://ocr?id=scan&src=@documentscanner')
}
photo.onclick = () => {
  if (!native || pending) return
  pending = 'photo'
  scan.disabled = photo.disabled = true
  despia('vision://ocr?id=photo&src=@imagepicker')
}
function finishReview() {
  proposed.value = ''
  lines.replaceChildren()
  review.hidden = true
  scan.disabled = photo.disabled = !native
}
document.querySelector('#accept').onclick = () => {
  if (!proposed.value.trim()) return
  current.value = proposed.value
  finishReview()
  status.textContent = 'Text replaced. Changes are still local.'
}
document.querySelector('#discard').onclick = () => {
  finishReview()
  status.textContent = 'Previous text kept.'
}
```

Type a few words into Current document. Start a scan and close it without confirming. The typed words should remain. Scan the two test pages, correct one word in the proposed text and discard the scan. The original should still be there. Repeat and choose **Replace current text**. Only this final action should change the first textarea.

If a camera scan works but an image selection doesn’t, check the callback ID before changing recognition settings. A handler that accepts only `scan` ignores every `photo` event.

## What if the scanner doesn’t open?

On a physical device, check for `scanner_unsupported` and offer the photo picker if the camera scanner is unavailable. If the camera opens but nothing comes back, check whether the global callback was registered before the first request. The bridge doesn’t replay missed events.

Recognition runs on the device. Uploading recognized text to a database is a separate step. Give the user a chance to correct the result before saving it.

## Try your own documents

Read the [Despia Document Scanning documentation](https://setup.despia.com/machine-learning/vision/ocr) for the complete API. [Build your mobile app with Despia](https://despia.com/) using your existing project.