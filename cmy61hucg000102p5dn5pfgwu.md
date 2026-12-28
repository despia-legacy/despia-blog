---
title: "How to Add Apple Wallet Passes to a WebView App on iPhone"
seoTitle: "Add Apple Wallet to a web app on iPhone"
seoDescription: "Add Apple Wallet to a web app. Present a signed pass on iPhone with Despia, encode its URL and handle a dismissed sheet or a failed download."
datePublished: 2026-12-27T16:05:00.000Z
cuid: cmy61hucg000102p5dn5pfgwu
slug: webapp-apple-wallet-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d4695241-2455-4afb-bf98-04143e826387.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d4695241-2455-4afb-bf98-04143e826387.png
tags: apple, javascript, ios, webview

---

If you’ve been trying to add an Apple Wallet button to your web app, you’ll need a signed pass and a way to present it on the iPhone. Despia opens Apple’s native pass sheet from your existing interface. The user can inspect the pass and decide whether to add it.

For the iPhone build, start with the Apple section of the [Despia guide to publishing your web app on both stores](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one).

## Can I reuse passes my website already issues?

Yes, if the app can retrieve the signed pass directly. A button that downloads a pass on the website can keep its browser behavior. For the installed Despia app, send the URL to the native sheet.

## How can I isolate a pass signing problem?

First open a non-sensitive test pass on the target iPhone and confirm that Wallet recognizes it. Then connect your hosted HTTPS page to Despia and place this CDN import in the module with the Add to Wallet control.

```javascript
import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
```

Use that same signed pass in both tests. If the first test fails, investigate the file and its delivery before changing your button. Keep access checks on the server.

## Where does the pass come from?

Start with an existing, valid `.pkpass` file. If you issue your own passes, follow [Apple’s pass creation guide](https://developer.apple.com/documentation/walletpasses/building-a-pass). Keep signing credentials on your server. Despia handles presentation, so signing must already be complete when the user taps.

Host a non-sensitive test pass at an HTTPS URL the native downloader can fetch directly. A page that requires your browser’s login cookies can return HTML instead of a pass. For personal passes, authorize the request on your server first and issue a short-lived download link. Keep it out of analytics.

## How do I know if the sheet opened?

The [Wallet callback](https://setup.despia.com/wallet/pkpass) describes the native presentation. Here are two sample events, one when the sheet appears and one when someone backs out.

```json
[
  { "action": "add", "status": "presented" },
  { "action": "add", "status": "dismissed" }
]
```

The callback receives one object per event. Check `payload.action` before reading `payload.status`. An error can include `payload.error`. Don’t change the button to “Added” just because you received `presented`.

## List passes and fetch one fresh link on demand

Add these elements to the signed-in page. The two rows in the example represent test tickets. Each request should return a short-lived link for the selected pass after the backend verifies the signed-in account owns it.

```html
<h1>My tickets</h1>
<ul id="tickets"></ul>
<p id="wallet-state" role="status"></p>
```

Here’s the expected shape of your own download endpoint’s response. Substitute your route and file host. The sample address is fictional.

```json
{ "passUrl": "https://passes.example.com/entry.pkpass?ticket=day1&signature=example" }
```

Run this in the module with the Despia import, after the markup exists. Use the existing callback if your project already handles Wallet events.

```javascript
const tickets = [
  { id: 'day1', name: 'Friday entry' },
  { id: 'day2', name: 'Saturday entry' }
]
const list = document.querySelector('#tickets')
const state = document.querySelector('#wallet-state')
const native = /despia/i.test(navigator.userAgent) && /iphone/i.test(navigator.userAgent)
let loading = false

window.onWalletEvent = payload => {
  if (payload.action !== 'add') return
  if (payload.status === 'presented') state.textContent = 'Review the pass in Wallet.'
  if (payload.status === 'dismissed') state.textContent = 'Pass dismissed. You can try again.'
  if (payload.status === 'failed') {
    state.textContent = 'Could not open the pass. Request a fresh link.'
  }
}
for (const ticket of tickets) {
  const row = document.createElement('li')
  const button = document.createElement('button')
  button.type = 'button'
  button.textContent = 'Add ' + ticket.name + ' to Apple Wallet'
  button.disabled = !native
  button.onclick = async () => {
    if (!native || loading) return
    loading = true
    state.textContent = 'Preparing pass…'
    try {
      const response = await fetch('/api/tickets/' + encodeURIComponent(ticket.id) + '/pass',
        { cache: 'no-store' })
      if (!response.ok) throw new Error('Pass unavailable')
      const data = await response.json()
      if (new URL(data.passUrl).origin !== 'https://passes.example.com') {
        throw new Error('Unexpected pass host')
      }
      despia('wallet://pkpass?url=' + encodeURIComponent(data.passUrl))
    } catch {
      state.textContent = 'Could not prepare this ticket. Try again.'
    } finally {
      loading = false
    }
  }
  row.append(button)
  list.append(row)
}
if (!native) state.textContent = 'Use the iPhone app for this test.'
```

The second button captures `ticket.id` as `day2`. It should request `/api/tickets/day2/pass`. Check that Saturday appears in the pass itself. A correct web label with a Friday pass points to an issuance or lookup problem. Preserve the complete query string when encoding `data.passUrl`. The SDK needs the address of the signed file, not the JSON object containing it.

## Test a dismissal and an invalid pass

Open the sheet on an iPhone and close it. `presented` means the sheet appeared. It gives you no proof the pass was saved. Treat `dismissed` as a normal exit and leave the button available.

For `failed`, inspect `payload.error` privately. A download failure points to reachability or expiry. For `invalid_pass`, check the downloaded bytes and signature. Confirm the successful path by opening Wallet and finding the test pass there. Google Wallet uses a separate issuance flow.

## Test your first pass

Read the [Despia Apple Wallet documentation](https://setup.despia.com/wallet/pkpass) for the complete API. [Build your mobile app with Despia](https://despia.com/) using your existing project.