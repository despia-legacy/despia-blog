---
title: "How to Read and Write NFC Tags in a WeWeb Mobile App"
seoTitle: "How to Add NFC to a WeWeb Mobile App"
seoDescription: "Add NFC to a WeWeb mobile app on iOS and Android. Load Despia from a CDN, run scans from button workflows and handle the result on the published page."
datePublished: 2026-12-24T07:56:06.086Z
cuid: cmy19p5qw000102mc0gk74wtn
slug: weweb-nfc-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7e78dd03-3ce8-4ad5-9ae6-38716cdc3dac.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7e78dd03-3ce8-4ad5-9ae6-38716cdc3dac.png
tags: javascript, ios, android, nfc, weweb

---

If you’re building a mobile app with WeWeb, you can add NFC without exporting the project or setting up an NPM build. Load the Despia SDK once in your published app, then use a Custom JavaScript action in the workflow for each button.

There’s one detail that makes this different from calling an ordinary API in WeWeb. The workflow asks the phone to start scanning. The tag data comes back later, after someone taps a tag.

## Where do I load the SDK in WeWeb?

In [WeWeb’s Custom scripts settings](https://docs.weweb.io/editor/settings/custom-scripts.html), add the following script in the Head location. The first line loads the UMD version of the SDK. The second keeps a stable reference to `despia` for repeated calls. Add this block only once, in the order shown.

```html
<script src="https://cdn.jsdelivr.net/npm/despia-native/index.min.js"></script>
<script>const despia = globalThis.despia</script>
```

Publish your changes. WeWeb applies custom scripts to the live application, so testing only in the editor can make it look like the package is missing.

## Enable the NFC reader on the phone

Use your published WeWeb URL in Despia. For iOS, sign in to [Apple Developer](https://developer.apple.com/account/) and open **Certificates, Identifiers & Profiles → Identifiers**. Select the main App ID, enable **NFC Tag Reading** and save.

In the Despia Editor, enable **NFC** under **App → Addons**. Generate fresh builds and install them on compatible phones. The script connects your page to the native feature included in those builds.

## Which workflow receives the scan result?

Register this callback once in a [Custom JavaScript action](https://docs.weweb.io/workflows/actions/custom-javascript.html) that runs when your page initializes, before the user can start a scan.

First add an empty container to the WeWeb page with the HTML ID `tag-result`. Reserve the inside of that element for this example. Place your Scan and Write buttons outside it. We’ll generate a small result card there so you can check the values before connecting a database workflow.

A sample read event for a bin label looks like this.

```json
{
  "type": "read",
  "id": "04AB12",
  "data": "BIN-27"
}
```

The browser receives one object. Read the tag content with `event.data` and its identifier with `event.id`. The callback runs later, so returning a value from this function won't supply a result to the original click action.

```js
window.onNFCEvent = event => {
  const target = document.getElementById('tag-result')
  if (!target) return
  target.replaceChildren()
  const status = document.createElement('p')
  target.append(status)

  if (event.type === 'read') {
    status.textContent = 'Check this bin before continuing'
    const details = document.createElement('dl')
    for (const [label, key] of [['Bin', 'data'], ['Tag ID', 'id']]) {
      const term = document.createElement('dt')
      const value = document.createElement('dd')
      term.textContent = label
      value.textContent = event[key] || 'Unavailable'
      details.append(term, value)
    }
    target.append(details)
  } else if (event.type === 'dismissed') {
    status.textContent = 'Cancelled. No bin selected.'
  } else if (event.type === 'write') {
    status.textContent = 'Written. Read the tag again to check it.'
  } else if (event.type === 'error') {
    status.textContent = 'Could not scan: ' + event.error
  }
}
```

Inside the loop, `event[key]` becomes `event['data']` on the first pass and `event['id']` on the second. `event.key` would search for a field literally called “key”. You should see Bin paired with BIN-27 and Tag ID paired with 04AB12.

Try a second scan, then cancel it. The previous bin should disappear. This card is a visual preview only. If you need a WeWeb variable, update it when the read arrives and clear it at the start of the next attempt. Avoid binding WeWeb content inside this manually updated container.

Next, open the Scan button’s click workflow. Add a Custom JavaScript action containing these lines.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('nfc://read')
```

You might be tempted to add a second workflow action that immediately reads the previous action’s output. At that point, the user may still be looking at the NFC prompt. Use the callback as the place to handle the result.

When `event.type` is `read`, the stored content is available as `event.data`. Connect that value to the WeWeb state you use for displaying the result. Keep the identifier, `event.id`, separate. It can be empty.

## How to write a tag from another workflow

Add a Write button and put this in its own Custom JavaScript action. Use a writable test tag whose contents you can replace.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const value = 'https://example.com/?source=nfc&lang=en'
if (isDespia) despia('nfc://write?value=' + encodeURIComponent(value))
```

After a successful write the original callback receives `write`. Read the tag again to check that both URL parameters survived. When you replace the test URL with the user’s input, keep the encoding around the value.

If the user changes their mind, `dismissed` should leave the form available. For `error`, inspect `event.error` before trying another write.

## How to test the three environments

Use the WeWeb editor to check the layout, the published site to check that the script loads and the installed Despia build to test the actual reader. When the published site changes but the phone never opens the NFC interface, check whether the build on that device includes the add-on.

## What if the workflow saves the previous scan?

Read one tag, then close the second scan without reading anything. If your workflow saves the first value twice, check whether the save step runs immediately after the button action. Move it to the successful read path. The [JavaScript NFC event examples](https://blog.despia.com/web-app-nfc-javascript-ios-android) show where a request ends and a result begins.

## Add NFC to WeWeb

If you still need the installed app, [follow the WeWeb publishing steps for iOS and Android](https://blog.despia.com/weweb-pwas-vs-weweb-native-apps-with-despia-what-you-really-need-to-know) and test the tag on a compatible phone.

[See Despia’s NFC guide](https://setup.despia.com/connectivity/nfc) or [build your WeWeb app for iOS and Android](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=weweb-nfc-mobile-app&utm_content=home_1).