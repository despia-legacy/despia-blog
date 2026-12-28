---
title: "How to Add Native NFC to a Replit Mobile App"
seoTitle: "How to Add NFC to a Replit Mobile App"
seoDescription: "Add NFC to a Replit mobile app with Despia. Read and write tags on iOS and Android, connect the frontend and send validated results to your backend."
datePublished: 2026-12-24T07:56:00.140Z
cuid: cmy19p15c000108lbbhg8cpfr
slug: replit-nfc-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8b9a4300-dd8b-465d-99dd-f1ea86f88d60.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8b9a4300-dd8b-465d-99dd-f1ea86f88d60.png
tags: javascript, ios, android, nfc, replit

---

If you’ve asked Replit Agent to add NFC to a web app, it’s worth checking where it put the code. Installing an NFC library on a server won’t give that server access to the reader inside your phone. You need to start the scan in the installed app and send the result to Replit only if your backend needs it.

Despia lets you do that while keeping your web project hosted on Replit. Here’s how to separate the mobile and server parts of the integration.

Use the deployed Replit site to [build the mobile app for the App Store and Google Play](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) with Despia before testing a physical tag.

## Which version of my Replit app do I use?

[Publish the web app from Replit](https://docs.replit.com/cloud-services/deployments/about-deployments) and open its production URL on your phone. Use that URL in [Despia for Replit](https://setup.despia.com/platform-support/replit). A working deployment should still load when you close the development workspace.

For iOS, sign in to [Apple Developer](https://developer.apple.com/account/). Open **Certificates, Identifiers & Profiles → Identifiers**, select the App ID for the main iOS app and enable **NFC Tag Reading**. Save.

In the Despia Editor, open **App → Addons**, enable **NFC** and install fresh builds on the phones you want to test.

## What do I ask Replit Agent?

```plaintext
Read https://setup.despia.com/connectivity/nfc first.
Add despia-native to the frontend project. Keep the native
NFC commands in the browser. Use my existing Scan and Write
buttons and register window.onNFCEvent once before either
button is enabled. Leave the backend unchanged until we have
verified a real tag on the phone.
```

If you’re using the Replit Shell, install the NPM package in the frontend directory.

```bash
npm install despia-native
```

In the file that handles the buttons, import Despia once.

```javascript
import despia from 'despia-native'
```

## Show a tag lookup in the Replit client

Give Replit Agent a concrete test. A tag marked `K-17` should show “Studio keys”. An unknown tag should offer another scan and clear the old result. Use a small public fixture first so you can debug the reader and the deployment independently.

Save `keys.json` in your frontend’s public directory, served at `/keys.json` for this example.

```json
{
  "items": [
    { "code": "K-17", "name": "Studio keys" },
    { "code": "K-22", "name": "Bike lock" }
  ]
}
```

Add this HTML to a plain client page.

```html
<button id="scan" disabled>Scan label</button>
<output id="match" aria-live="polite">Loading directory…</output>
```

In the client module, after the SDK import above, load the directory before allowing a scan. This prevents an earlier lookup from arriving after a later scan and replacing its result.

```js
const scan = document.querySelector('#scan')
const match = document.querySelector('#match')
let items = []

window.onNFCEvent = event => {
  if (event.type === 'read') {
    const item = items.find(row => row.code === event.data)
    match.value = item ? item.name : 'Unknown label. Scan again.'
  } else if (event.type === 'error') {
    match.value = 'NFC error: ' + event.error
  } else {
    match.value = event.type
  }
}
scan.onclick = () => {
  match.value = 'Waiting for label…'
  if (/despia/i.test(navigator.userAgent)) despia('nfc://read')
  else match.value = 'Open the installed app to scan.'
}
fetch('/keys.json').then(async response => {
  if (!response.ok) throw Error('Directory unavailable')
  const data = await response.json()
  if (!Array.isArray(data.items)) throw Error('Missing items')
  items = data.items
  match.value = 'Ready'
  scan.disabled = false
}).catch(() => { match.value = 'Check the deployment of /keys.json' })
```

Here is the corresponding sample native event.

```json
{
  "type": "read",
  "id": "04AB12",
  "data": "K-17"
}
```

`event.data` matches `data.items[0].code` in this fixture. Swap the two records and the result should still be “Studio keys” because `find` uses the code. If the button stays disabled on the published URL, check that `/keys.json` contains JSON there. Keep private inventory behind your authenticated server routes.

## What should I send to my Replit backend?

Decide which value you need first. The text on the tag is `event.data`. The optional tag identifier is `event.id`. If you only need one, avoid uploading both by default.

Send the value through your existing authenticated API, validate the expected format and check the signed-in user’s access before returning private records. Treat a scanned string the same way you’d treat text someone typed into a form. A tag alone doesn’t prove who is holding the phone.

## Can I write a value from my Replit app?

Yes. Use a separate button and a writable test tag whose contents you can replace.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const value = 'https://example.com/?source=nfc&lang=en'
if (isDespia) despia('nfc://write?value=' + encodeURIComponent(value))
```

Wait for the `write` event, then read the tag again. A `dismissed` result means the user canceled, while `error` includes a message in `event.error`. Keep those separate from a later network failure. A successful scan and a successful save to your database are two independent outcomes.

## How do I separate a reader problem from a deployment problem?

Show the result of a harmless test tag in the page before sending it to the backend. If it appears on the phone but the deployed app saves nothing, inspect the destination of the request. Check for a workspace URL left over from development. Changing the native NFC settings won’t fix a request sent to the wrong deployment.

## Ship the mobile app

[Review Despia’s NFC commands](https://setup.despia.com/connectivity/nfc) or [build your Replit web app for iOS and Android](https://despia.com/).
