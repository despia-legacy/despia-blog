---
title: "How to Test Native NFC in a Mobile App Built With Codex"
seoTitle: "Test Native NFC in a Codex Mobile App With Despia"
seoDescription: "Test a Codex mobile app before scanning a tag. Verify the Despia command, simulate cancellation and see which tests need an iPhone or Android phone."
datePublished: 2026-12-25T10:33:23.112Z
cuid: cmy2ura2p000008l4gfqohb8w
slug: codex-mobile-app-nfc-tests
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/51b126e4-ad59-48d6-a462-ccb72b608414.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/51b126e4-ad59-48d6-a462-ccb72b608414.png
tags: javascript, testing, nfc, codex

---

If you’ve asked Codex to add NFC to your mobile app, a passing browser test can leave you with a surprisingly basic question. Did the Scan button actually ask the phone to start reading?

With Despia, you can check the JavaScript request and the result handling separately before you pick up a phone. This guide shows what we tested with a simulated receiver, what broke when we left out the callback and which tests need a physical tag.

## What should I ask Codex to test?

Open your existing web project and give Codex the following task.

> Read https://setup.despia.com/connectivity/nfc first. Match each test event to a documented NFC callback field and identify what still needs a physical tag. Find the Scan button and the client code that handles NFC results. Show me the exact command sent on one tap. Test the read, cancellation and error paths with simulated events. Verify that rendering the page sends no command. Report device checks separately and leave deployment settings alone.

If you use the same instructions for several changes, keep the testing rule in the project’s [AGENTS.md](https://developers.openai.com/codex/guides/agents-md/). For the actual API, give Codex the [Despia NFC reference](https://setup.despia.com/connectivity/nfc).

## What should the implementation look like?

Install the NPM package in your web project.

```bash
npm install despia-native
```

At the top of the client module that owns the Scan button, import the SDK once.

```javascript
import despia from 'despia-native'
```

In the browser entry point, register the result handler before the first scan. This diagnostic logs only the event type. If you already handle NFC events, add the diagnostic inside that handler so you keep your existing behavior.

```javascript
window.onNFCEvent = event => {
  console.log(event.type)
}
```

Place the request inside the Scan button’s existing click handler.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('nfc://read')
```

The request starts a single scan. On a successful read, the installed runtime reports the tag’s NDEF payload in `event.data`. A cancellation should leave any previous form value alone. Treat the payload as untrusted input and avoid logging real tag contents.

## Can I test the callback without a tag?

Yes. Open a local development copy after it has registered the diagnostic above. In the browser console, run these three calls one at a time. They send sample data straight to your callback. They don’t start the reader.

```javascript
window.onNFCEvent({ type: 'read', id: '01', data: 'sample' })
window.onNFCEvent({ type: 'dismissed' })
window.onNFCEvent({ type: 'error', error: 'test error' })
```

With the diagnostic handler, you should see `read`, `dismissed` and `error` in order. If the first call says the handler isn’t a function, check where it’s registered. Repeat after leaving the scanner page and coming back. A component may have replaced or removed the callback.

## What did the automated test prove?

We ran the client snippets with Node.js 24.12.0 and despia-native 1.0.28 in an isolated JavaScript environment. We supplied a simulated command receiver and ran the button code with two different user agents.

| Test | Observed result |
| --- | --- |
| Load the callback without tapping | Zero commands |
| Run the button code with a browser user agent | Zero commands |
| Run it once with a simulated Despia user agent | One `nfc://read` request |
| Deliver the three sample events | All three event types logged in order |
| Deliver an event before installing the callback | The test failed because the handler was missing |

The negative test matters. You can have a correct command and still lose the result if the app isn’t listening. Changing the user agent in a test doesn’t equip a browser with NFC hardware.

Give the next person who runs the test two separate results. Record the callback payload that passed in the browser and leave the physical scan marked untested until someone reads a real tag. If you switch coding tools, put that distinction in [the project’s AGENTS.md](https://blog.despia.com/agents-md-mobile-app-claude-code-cursor-codex) so an automated pass doesn’t become a hardware claim.

If the automated test passed in a Codex worktree, confirm that the deployed page contains the new scan handler. Look for a visible change from the same revision on the phone, then check the deployment record. The [Codex mobile build guide](https://blog.despia.com/codex-web-app-ios-android) shows why two local copies can share a commit ID while displaying different screens.

## Turn those events into a visible test history

Imagine the tester scans the same tag twice, then closes the reader. Should the history have two identical entries? For this test, yes. You want to see every callback, including duplicates. A production inventory count might have different rules.

Here is a sample sequence in JSON. These are simulated inputs to your test screen. A real callback delivers one object at a time.

```json
[
  { "type": "read", "id": "01", "data": "sample" },
  { "type": "read", "id": "01", "data": "sample" },
  { "type": "dismissed" }
]
```

In a Vite test project with the SDK installed, put this in `index.html`.

```html
<button id="scan">Scan</button>
<p id="state" role="status">Ready</p>
<ol id="history"></ol>
<script type="module" src="/src/main.js"></script>
```

Use this as `src/main.js` instead of the logging example. It owns the callback for the whole test page.

```js
import despia from 'despia-native'

const scan = document.querySelector('#scan')
const state = document.querySelector('#state')
const historyList = document.querySelector('#history')

window.onNFCEvent = event => {
  if (event.type === 'read') {
    const item = document.createElement('li')
    item.textContent = event.id + ' — ' + event.data
    historyList.append(item)
    state.textContent = 'Reads: ' + historyList.children.length
  } else if (event.type === 'dismissed') {
    state.textContent = 'Scan cancelled'
  } else if (event.type === 'error') {
    state.textContent = 'Scan failed: ' + event.error
  }
}

scan.onclick = () => {
  if (/despia/i.test(navigator.userAgent)) despia('nfc://read')
  else state.textContent = 'Open the installed app to scan'
}
```

In a browser console, assign the sample array to `const events` and run `events.forEach(event => window.onNFCEvent(event))`. The second object's payload is `events[1].data`. Expect two rows reading “01 — sample” and a final status of “Scan cancelled”. Send the error example above. The status should change while the row count stays at two. An error should never enter the history as a successful scan.

Use disposable test labels. Remove this diagnostic history before shipping if the tags carry personal data.

## What’s left to verify on iPhone and Android?

For iOS, enable **NFC Tag Reading** on the primary App ID in Apple Developer. Enable **App → Addons → NFC** in Despia and install a fresh build on each NFC-capable phone. Check that the build loads the deployment containing your changes.

Use a known NDEF text tag. Compare the displayed text in your actual interface with what you wrote to the tag. Cancel a second scan, confirm the previous value remains and try another read. Record the phone model, OS and build number alongside the result.

[Build your mobile app with Despia](https://despia.com/) when you’re ready for the physical test. If the callback works until a React route changes, see [where to register the NFC listener in React](https://blog.despia.com/react-web-app-nfc).
