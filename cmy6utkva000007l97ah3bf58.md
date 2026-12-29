---
title: "Add Google Play Age Signals to an Android WebView App"
seoTitle: "Add Google Play Age Signals to an Android WebView App"
seoDescription: "Add Google Play Age Signals to an Android WebView app with Despia. Request a range, offer Play verification once and handle an unresolved result safely."
datePublished: 2026-12-28T05:46:15.099Z
cuid: cmy6utkva000007l97ah3bf58
slug: android-webview-play-age-verification-required
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bd9ed52d-dd4d-4108-ac78-0288ad8ecbc7.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bd9ed52d-dd4d-4108-ac78-0288ad8ecbc7.png
tags: javascript, android

---

If you want to add Google Play Age Signals to your Android WebView app, you can keep the web interface you already built. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=android-webview-play-age-verification-required&utm_content=home_1) packages your HTTPS site with the native integration. From the page you can ask Play for an age signal and offer the user a way to complete verification when Play requires it.

For a first Play release, follow the Android section of the [Despia WebView guide to Google Play and the App Store](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one).

## Connect the site you already run

Create an Android app in Despia, enter the live launch page in **Dynamic App Store Source** and set the package name that belongs to your Play listing. For an existing app, confirm your upload signing setup before planning an update. A new package name creates a different app.

Think of the integration as two user actions. **Check range** requests a signal. **Continue with Google Play** appears only when Play reports that verification is needed and the build supports that command. The second action gives the person control over opening the verification flow.

## Configure the Android provider first

Review [Google Play Age Signals](https://developer.android.com/google/play/age-signals/use-age-signals-api). In Play Console open **Policy and programs → App content → Age signals**, review the terms and set the age boundaries relevant to your app. This example tests 18.

Enable **App → Addons → Age Assurance** in Despia Editor. Increase the version code and install an Android test build. In the web project run `npm install despia-native`.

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

## Put the tested build on Google Play

Use [Despia’s Android publishing steps](https://setup.despia.com/deployment/google-android/automatic) to generate a signed AAB. Roll it out to an internal testing track, join with a test account and install from Play. Test once with a definitive answer and once without one. If verification remains pending after the second tap, leave restricted actions unavailable under your product policy. Test access decisions on your backend independently of this display.

When the test version behaves as expected, prepare the release in the same Play listing. [Connect the Android project in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=android-webview-play-age-verification-required&utm_content=home_2) before changing anything in your web frontend.
