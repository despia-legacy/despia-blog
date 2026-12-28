---
title: "How to Test React Mobile App Haptics With Cursor or Codex"
seoTitle: "Test React Mobile App Haptics With Cursor or Codex"
seoDescription: "Test React mobile app haptics with Playwright. Catch duplicate Despia commands, verify browser behavior and give Cursor or Codex a test before release."
datePublished: 2026-12-26T07:07:09.326Z
cuid: cmy42tx2m000002mne8jxgvww
slug: react-mobile-app-haptics-cursor-codex
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dfebffd3-b967-41f4-9490-55271031297a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dfebffd3-b967-41f4-9490-55271031297a.png
tags: javascript, reactjs, playwright, codex

---

You asked Cursor or Codex to add a small vibration when someone saves a change in your React app. The button still says Saved in the browser. How do you tell whether the mobile app will send the native command once, twice or even before the user taps?

We tested the same Save button in Chromium with two user agents. A deliberately duplicated command left the screen looking identical. The test caught the extra call.

## What should I ask the coding agent to change?

For a React DOM project that also runs inside [Despia](https://despia.com/), start with the existing save flow. Give Cursor or Codex a narrow task it can check.

> Read https://setup.despia.com/native-features/haptic-feedback first. Show how a failed save avoids the success haptic. Find the code that confirms a successful save. Add Despia success feedback there. Keep the visible confirmation on the web. Show me the failure path and explain why a failed request, a rerender or a second event handler won’t send another command. Run the browser test and report both counts.

For a device build, follow the [React publishing guide](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app) or the project walkthrough for [Cursor](https://blog.despia.com/cursor-web-app-first-ios-android-build) or [Codex](https://blog.despia.com/codex-web-app-ios-android). If your team uses Claude Code with several NPM workspaces, [check where you installed the SDK](https://blog.despia.com/claude-code-mobile-app-npm-workspaces).

## Where does the native call go?

Install the NPM package with `npm install despia-native` and import it once in the client module.

```javascript
import despia from 'despia-native'
```

Add these lines inside your existing [React event handler](https://react.dev/learn/responding-to-events), after the operation has succeeded. Keep the button’s normal visual confirmation.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('successhaptic://')
```

[Despia documents this command for a completed action](https://setup.despia.com/native-features/haptic-feedback). If you save through a form, check whether both the button click and the form submission call the same completion logic. Pick one place to send feedback.

## Can Playwright catch duplicate haptics without a phone?

It can count what the JavaScript SDK sends. In `despia-native` 1.0.28 the SDK writes command strings to a receiver on `window`. The following test installs a simulated receiver [before page scripts start](https://playwright.dev/docs/api/class-browsercontext#browser-context-add-init-script). Use this only in a test browser with the NPM import above. Keep the simulated receiver out of your application code.

Use a disposable test page where the button’s accessible name changes from **Save** to **Saved** after success. The page should stay on the same document. This test clicks Save twice across two separate browser sessions, so point it at a local fixture with no production writes.

```bash
npm install --save-dev playwright
npx playwright install chromium
```

Save this as `check-haptics.mjs` in your test project. The shell command below writes that file in the current folder. Use a fresh filename if you already have one.

```bash
cat > check-haptics.mjs <<'JS'
import assert from 'node:assert/strict'
import { chromium } from 'playwright'

const browser = await chromium.launch({ executablePath: process.env.CHROME_PATH })
try {
  for (const native of [false, true]) {
    const page = await browser.newPage({
      userAgent: native ? 'Despia test' : 'Browser test'
    })
    await page.addInitScript(() => {
      window.testCalls = []
      Object.defineProperty(window, 'despia', {
        set(value) {
          if (value === 'successhaptic://') window.testCalls.push(value)
        }
      })
    })
    await page.goto(process.env.TEST_URL)
    const save = page.getByRole('button', { name: 'Save', exact: true })
    await save.waitFor()
    assert.deepEqual(await page.evaluate(() => window.testCalls), [])
    await save.click()
    await page.getByRole('button', { name: 'Saved', exact: true }).waitFor()
    await page.waitForTimeout(250)
    const calls = await page.evaluate(() => window.testCalls)
    assert.deepEqual(calls, native ? ['successhaptic://'] : [])
    console.log(native ? 'Despia' : 'Browser', calls.length)
    await page.close()
  }
} finally {
  await browser.close()
}
JS
TEST_URL=http://localhost:5173 node check-haptics.mjs
```

Replace the URL with your running test page. Adapt the two button names if your UI uses different labels. If saving navigates to another document, the page’s in-memory count resets and this particular test cannot establish the result.

## What did the test catch?

We ran a production React 19.3.1 fixture with Playwright and the actual Despia NPM package. The fixture wrote a value to local storage and updated the button label. We then introduced a second identical command in the same handler and ran it again.

| Save handler | Browser test | Simulated Despia test |
| --- | --- | --- |
| One guarded command | 0 calls | 1 call, passed |
| Two guarded commands | 0 calls | 2 calls, assertion failed |

The 250 ms window caught both queued commands in this fixture. A delayed retry outside that window needs a longer observation tied to your own workflow. If you see zero calls in both runs, check the client bundle and whether your Save action reached its success branch.

## Connect the haptic to a confirmed React save

Here’s a complete client component for a preference screen. The example assumes your own `PUT /api/preferences` endpoint accepts a JSON object with a `digest` field. A successful save must return the persisted option in this shape.

```json
{ "saved": true, "preferences": { "digest": "weekly" } }
```

The server owns that response. Despia supplies the feedback command. If your endpoint returns 204, change the success check to match that contract before using the example.

```jsx
'use client'
import { useState } from 'react'
import despia from 'despia-native'

export default function Digest() {
  const [digest, setDigest] = useState('weekly')
  const [state, setState] = useState('idle')
  const pending = state === 'pending'

  async function submit(event) {
    event.preventDefault()
    if (pending || state === 'saved') return
    setState('pending')
    try {
      const result = await fetch('/api/preferences', {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ digest })
      })
      if (!result.ok) throw Error('Request failed')
      const data = await result.json()
      if (data.saved !== true || data.preferences?.digest !== digest) {
        throw Error('Save unconfirmed')
      }
    } catch {
      setState('error')
      return
    }
    setState('saved')
    if (/despia/i.test(navigator.userAgent)) despia('successhaptic://')
  }

  return <form onSubmit={submit}>
    <label>Digest frequency
      <select disabled={pending} value={digest} onChange={e => {
        setDigest(e.target.value)
        setState('idle')
      }}>
        <option value="weekly">Weekly</option>
        <option value="daily">Daily</option>
      </select>
    </label>
    <button disabled={pending || state === 'saved'}>
      {pending ? 'Saving…' : state === 'saved' ? 'Saved' : 'Save'}
    </button>
    <p role="status">{state === 'error' && 'Could not confirm. Try again.'}</p>
  </form>
}
```

To test a subtle failure, select Daily and have your test endpoint return the Weekly example above. The HTTP request succeeds, but `data.preferences.digest` disagrees with the selected value. You should see a retry message and zero success commands. Return `daily` and retry. The button should read Saved and stay disabled until the next change.

## What still needs a phone?

This test cannot measure a physical vibration or confirm native configuration. [Create a Despia build of your React app](https://despia.com/) and try it on a supported device with haptics enabled. Confirm that a failed save gives the user an error without success feedback. Repeat with haptics disabled to make sure the screen still communicates the result.

For a feature where the phone also sends data back, see [how to test the NFC callback with Codex](https://blog.despia.com/codex-mobile-app-nfc-tests).
