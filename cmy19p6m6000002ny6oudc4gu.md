---
title: "How to Add Native NFC to a Webflow and Wized Mobile App"
seoTitle: "How to Add NFC to a Webflow Mobile App with Wized"
seoDescription: "Add NFC to a Webflow mobile app with Wized and Despia. Use the CDN script and Wized button events to read and write NFC tags on iOS and Android."
datePublished: 2026-12-24T07:56:07.211Z
cuid: cmy19p6m6000002ny6oudc4gu
slug: webflow-wized-nfc-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/54603d47-7403-4ab4-83f6-6e87d6cd1f07.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/54603d47-7403-4ab4-83f6-6e87d6cd1f07.png
tags: javascript, ios, android, nfc, webflow

---

If you’ve built your interface in Webflow and your app logic in Wized, where should you add NFC? Webflow can load the Despia SDK, Wized can start a scan when someone taps a button, and the native app built with Despia can access the phone’s reader.

You can keep both projects where they are. The most important part of the setup is separating the click that starts a scan from the event that delivers what’s on the tag.

For the installed app, [connect your published Webflow and Wized portal to Despia and build for both stores](https://blog.despia.com/webflow-wized-web-app-ios-android).

## Add Despia to your Webflow site

Open [Webflow’s custom code settings](https://help.webflow.com/hc/en-us/articles/33961357265299-Custom-code-in-head-and-body-tags). If more than one page uses NFC, place this script in the site-wide head code. Include it once, then publish the site.

```html
<script src="https://cdn.jsdelivr.net/npm/despia-native/index.min.js"></script>
<script>const despia = globalThis.despia</script>
```

Keep the two lines together and load them only once. The first loads the UMD script. The second keeps a stable reference to the SDK for repeated calls. You don’t need to import another copy inside each Wized action. For a Webflow site using only custom JavaScript, the [plain HTML and WebView guide](https://blog.despia.com/web-app-nfc-javascript-ios-android) covers the module alternative.

## Which domain do I use in Despia?

Choose the production HTTPS address where your Webflow page and Wized project both run. Check the published page on your phone first. If a click doesn’t reach Wized there, adding NFC won’t fix the event binding.

For iOS, open **Certificates, Identifiers & Profiles → Identifiers** in [Apple Developer](https://developer.apple.com/account/). Enable **NFC Tag Reading** on the main App ID and save. In Despia, enable **App → Addons → NFC**, then build and install your iOS and Android apps.

## Build the scan result in Webflow Designer

Place a Text Block under your buttons. Give it the ID `nfc-state` and initial text “Ready”. Add an empty list with ID `nfc-items`. If the Designer adds placeholder rows, remove them from this list. You can also use a Code Embed with this markup.

```html
<p id="nfc-state" role="status">Ready</p>
<ul id="nfc-items"></ul>
```

Leave these two elements outside any Wized repeating list. The code below creates the rows itself. Keep your buttons connected to Wized and assign one owner to the result list so another render doesn't overwrite it.

Here is an illustrative read event for a text tag. Despia delivers a JavaScript object to `window.onNFCEvent`.

```json
{ "type": "read", "id": "04AB12", "data": "Shelf 7" }
```

In Wized, use a [Run function action](https://docs.wized.com/global-events/actions-available) in your page initialization event. Paste only the JavaScript. Register the callback once before enabling Scan or Write.

```js
window.onNFCEvent = event => {
  const state = document.getElementById('nfc-state')
  const items = document.getElementById('nfc-items')
  if (!state || !items) return

  if (event.type === 'read') {
    const row = document.createElement('li')
    const name = document.createElement('strong')
    name.textContent = event.data || 'Empty tag'
    row.append(name, ' · ' + (event.id || 'No ID'))
    items.prepend(row)
    state.textContent = 'Tags read: ' + items.children.length
  } else if (event.type === 'write') {
    state.textContent = 'Written. Scan again to verify.'
  } else if (event.type === 'dismissed') {
    state.textContent = 'Scan cancelled'
  } else if (event.type === 'error') {
    state.textContent = 'NFC error: ' + event.error
  }
}
```

`event.data` supplies the bold label. `event.id` supplies the smaller piece of identifying text alongside it. Use `textContent` so a tag containing markup appears as text. The list shows recent scans on this page only. Reloading starts a fresh list.

To test the layout on the published site, run `window.onNFCEvent({type:'read', id:'04AB12', data:'Shelf 7'})` in the browser console. Expect “Shelf 7 · 04AB12” and a count of one. Send `window.onNFCEvent({type:'dismissed'})`. The status should change without adding a second row. You still need the installed build for a real scan.



## Connect your Wized Scan button

Add a click event to the [Wized element](https://docs.wized.com/elements/events) representing your Scan button. Use these two lines in its Run function action.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('nfc://read')
```

Make sure the Webflow button doesn’t also navigate to a new page or submit a form. If the page reloads while the prompt is open, the callback you registered belongs to the old document.

## Write a URL using the same SDK

On a separate Write button, use the following action with a writable test tag you can overwrite.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const value = 'https://example.com/?source=nfc&lang=en'
if (isDespia) despia('nfc://write?value=' + encodeURIComponent(value))
```

A `write` event means the phone completed the write. Read the tag again and compare the returned text with the original URL. Encoding the value keeps the second query parameter attached to the link.

Wait for the result before showing success. If someone cancels, you’ll receive `dismissed`. On `error`, the message is in `event.error`. Those are NFC events, separate from the completion of your Wized button action.

## Is Webflow or Wized opening the scanner twice?

Pick one owner for the tap. If a Webflow embed already listens to the button and a Wized workflow also calls the reader, disable one binding in your test project. Try the published page again. One tap should make one request.

## What if it only works on the first page?

Check that the script loads on each destination and that each new document initializes the callback. A site-wide script can make the SDK available across the project, but a callback assigned on one page doesn’t survive a full navigation.

## Build your Webflow mobile app

[Review the Despia NFC commands](https://setup.despia.com/connectivity/nfc) or [turn your Webflow project into a mobile app](https://despia.com/).