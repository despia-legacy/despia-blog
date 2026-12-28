---
title: "Handle Google Play Verification in an Android WebView App"
seoTitle: "Android WebView Age Signals and verification_required"
seoDescription: "Show a Google Play verification option only when Despia reports support. Handle a repeated verification request without triggering a prompt loop."
datePublished: 2026-12-28T05:46:15.099Z
cuid: cmy6utkva000007l97ah3bf58
slug: android-webview-play-age-verification-required
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/973f0832-2a70-4134-ad62-03e31b0588a4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/973f0832-2a70-4134-ad62-03e31b0588a4.png
tags: javascript, android

---

Your Android WebView app asks for an age range. Google Play replies `verification_required`. Should the page immediately ask again?

A repeated check can put someone back at the same screen. With [Despia](https://despia.com/), you can offer one explicit **Continue with Google Play** action and wait for the next result. This guide shows how to stop if verification remains unresolved.

## Configure the Android provider first

Review [Google Play Age Signals](https://developer.android.com/google/play/age-signals/use-age-signals-api). In Play Console open **Policy and programs → App content → Age signals**, review the terms and set the age boundaries relevant to your app. This example tests 18.

Enable **App → Addons → Age Assurance** in Despia Editor. Increase the version code, rebuild and install the updated Android app. In your web project run `npm install despia-native`. Adding JavaScript to an arbitrary WebView can’t supply the native provider this example needs.

## Give the user a choice

Place these controls on the top-level page of your test build.

```html
<button id="check" disabled>Check range</button>
<button id="verify" hidden>Continue with Google Play</button>
<p id="result" role="status">Device check unavailable</p>
```

Load this browser module after the controls. It sends one command at a time. The second button is available only after the initial check and only when the build advertises `resolve`.

```js
import despia from 'despia-native'

const check = document.querySelector('#check')
const verify = document.querySelector('#verify')
const output = document.querySelector('#result')
let pending = null
let phase = 'idle'

window.onAgeAssuranceResult = v => {
  if (!pending || v?.requestId !== pending) return
  pending = null
  if (phase === 'checking' && v.status === 'verification_required' &&
      despia.ageAssuranceProvider === 'google' &&
      despia.ageAssuranceFeatures?.includes('resolve')) {
    phase = 'offered'
    output.textContent = 'Google Play needs verification'
    verify.hidden = false
    return
  }
  phase = 'idle'
  check.disabled = false
  const answer = v.ok === true && v.status === 'shared'
    ? v.gates?.['18'] : null
  output.textContent = answer === true ? 'Meets 18' :
    answer === false ? 'Below 18' : 'No answer. Try again later.'
}

if (despia.ageAssuranceAvailable === true) {
  check.disabled = false
  output.textContent = 'Ready'
  check.onclick = () => {
    if (phase !== 'idle') return
    phase = 'checking'
    check.disabled = true
    pending = crypto.randomUUID()
    output.textContent = 'Checking'
    despia('ageassurance://check?id=' + pending + '&gates=18')
  }
}

verify.onclick = () => {
  if (phase !== 'offered') return
  phase = 'resolving'
  verify.hidden = true
  pending = crypto.randomUUID()
  output.textContent = 'Waiting for Play'
  despia('ageassurance://resolve?id=' + pending + '&gates=18')
}
```

## Test the reply that usually causes a loop

Here’s the key part of a synthetic callback. Use the current request ID in your test harness.

```json
{"requestId":"first-request","status":"verification_required"}
```

1. Return that status on the first check with Google and `resolve` available. The screen should show **Continue with Google Play**. No second call should fire yet.
2. Tap the button once. Return the same status with the new ID. The screen should say **No answer. Try again later.** The verification button stays hidden.
3. Repeat with a successful shared reply and `gates["18"]` set to false. Expect **Below 18**. The distinction matters because an incomplete verification says nothing about someone’s actual age.

The [Despia reference](https://setup.despia.com/native-features/age-assurance) documents no equivalent resolution flow for an iOS decline. Keep that action hidden when the feature is absent. If the user leaves the system flow without a callback, avoid launching a second operation automatically. Provide a way back to the rest of the app and test recovery on a physical device.
