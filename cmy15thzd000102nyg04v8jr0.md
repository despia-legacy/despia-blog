---
title: "How to Add Google AdMob to a Replit Mobile App on iOS and Android"
seoTitle: "How to Add Google AdMob to a Replit Mobile App"
seoDescription: "Add Google AdMob to a Replit mobile app with Despia. Show native ads from JavaScript and verify AdMob reward callbacks on your Replit backend."
datePublished: 2026-12-24T06:07:30.102Z
cuid: cmy15thzd000102nyg04v8jr0
slug: replit-admob-interstitial-rewarded-ads
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b3b414e8-2ce9-4e31-8981-7d136097bd07.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b3b414e8-2ce9-4e31-8981-7d136097bd07.png
tags: admob, javascript, ios, android, replit

---

If you’ve built a web app on Replit and want to monetize it with Google AdMob, installing a package in the Replit Shell is only part of the setup. Google’s Mobile Ads SDK has to run on the user’s iPhone or Android device. In this guide we’ll show you how to add it through Despia while keeping your frontend and backend on Replit.

Use your production deployment in the [Replit guide to TestFlight and Google Play](https://blog.despia.com/replit-web-app-to-ios-android) before testing the reward flow.

## Can I keep hosting my app on Replit?

Yes. [Publish your Replit web app](https://docs.replit.com/cloud-services/deployments/about-deployments) and paste its public HTTPS URL into [Despia](https://setup.despia.com/platform-support/replit). If you have a custom domain, use the URL you plan to keep after release.

You’ll be working in two places. Your frontend asks the phone to show an ad. Your backend can receive a separate confirmation from Google when someone earns a reward. Running the frontend command on your Replit server won’t open anything on a phone.

## Create your ads and enable them in Despia

Open [Google AdMob](https://admob.google.com/) and choose **Apps → Add app**. Create separate entries for iOS and Android. In each entry, create an **Interstitial** ad unit and a **Rewarded** ad unit. For rewarded ads, set the amount and item to match your offer.

Copy the App IDs and the corresponding unit IDs into **App → Integrations → AdMob** in the Despia Editor. App IDs contain a tilde and unit IDs contain `/`. Set up **Privacy & messaging** in AdMob, add [Privacy choices](https://setup.despia.com/native-features/admob/privacy-choices) where required and build both apps. Changing the IDs later requires another native build.

## Install the Despia SDK in the Replit Shell

Open the folder containing your frontend’s package.json and run the following command. Replit Agent can also install the NPM package for you.

```bash
npm install despia-native
```

Import the package in your frontend file.

```javascript
import despia from 'despia-native'
```

## Which JavaScript calls display the ads?

For an interstitial, put the following at a natural pause after the user has finished an activity.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('admob://interstitial')
```

## Show the Replit account balance without crediting it in JavaScript

When the benefit belongs to an account, use the server setup below before enabling the offer. Here is a concrete client contract you can give Replit Agent. These two JSON examples are your own backend responses. Despia does not create these endpoints.

An authenticated `POST /api/reward-offer` returns a single-use opaque token and the public account reference for this attempt. Use synthetic values for UI tests only.

```json
{ "accountId": "demo-07", "rewardToken": "example-only" }
```

An authenticated `GET /api/me/credits` returns the latest verified total.

```json
{ "credits": 12 }
```

Add this markup to the client page.

```html
<button id="watch" disabled>Watch an ad for one extra practice credit</button>
<button id="refresh">Refresh balance</button>
<p id="notice" role="status"></p>
<output id="credits">Balance unknown</output>
```

Use this in your browser module after the SDK import. The server must derive identity from the signed-in session, apply its usual request protections and verify each reward before changing the balance.

```js
const watch = document.querySelector('#watch')
const notice = document.querySelector('#notice')
const credits = document.querySelector('#credits')
const native = /despia/i.test(navigator.userAgent)
window.onAdMobRewardedResult = event => {
  notice.textContent = event.status === 'rewarded'
    ? 'Ad completed. Refresh after verification.' : event.status
  watch.disabled = !native
}
watch.disabled = !native
watch.onclick = async () => {
  watch.disabled = true
  try {
    const response = await fetch('/api/reward-offer', { method: 'POST' })
    if (!response.ok) throw Error()
    const offer = await response.json()
    if (!offer.accountId || !offer.rewardToken) throw Error()
    const params = new URLSearchParams({
      user_id: offer.accountId, custom_data: offer.rewardToken
    })
    despia('displayrewardedad://?' + params)
  } catch {
    notice.textContent = 'Offer unavailable'
    watch.disabled = !native
  }
}
document.querySelector('#refresh').onclick = async () => {
  try {
    const response = await fetch('/api/me/credits', { cache: 'no-store' })
    if (!response.ok) throw Error()
    const data = await response.json()
    if (!Number.isInteger(data.credits)) throw Error()
    credits.value = data.credits + ' credits'
  } catch { credits.value = 'Balance unavailable' }
}
```

If the app receives `{"status":"rewarded"}` before verification, the screen can still say 12 credits. Refresh after the verified transaction and expect 13 for this one-credit offer. Refresh again. The total must stay at 13. Clear account-specific UI on sign-out and never log reward tokens.

## How do I save the reward to a user’s account?

If your app keeps balances on Replit, use [Google’s server-side verification](https://support.google.com/admob/answer/9603226). Google sends a signed callback directly to your backend. You can verify that callback even after the user has closed the app.

1. Deploy a public HTTPS callback endpoint and enter its URL in each rewarded unit’s verification settings.
2. When an authenticated user requests an offer, issue a single-use token bound to their account.
3. Pass that token to Despia as `custom_data`. You can include an opaque account identifier as `user_id`. Leave personal information out of both.
4. Follow [Google’s verification guide](https://developers.google.com/admob/android/ssv). Validate the original signed query, expected unit, reward and account token. Credit each verified `transaction_id` only once.

For step three, use this instead of the plain rewarded call. Here `accountId` and `rewardToken` are the values your backend has already returned.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const params = new URLSearchParams({ user_id: accountId, custom_data: rewardToken })
if (isDespia) despia('displayrewardedad://?' + params)
```

## How do I test the callback?

Use the callback tester in AdMob to check the endpoint. Then register your phones as test devices on [iOS](https://developers.google.com/admob/ios/test-ads) and [Android](https://developers.google.com/admob/android/test-ads). Use your own verification-enabled units for that test. Google’s demo units let you test the interface without testing delivery to your own endpoint.

## What if the callback reaches Replit but the balance is wrong?

Compare the account attached to the test offer with the account credited by your backend. Check that retrying the same verified transaction leaves the balance unchanged. If two devices display different balances, reload both from the server before changing how the app handles video completion. For a separate check of what happens on the phone, see the [native rewarded ad flow](https://blog.despia.com/webview-admob-interstitial-rewarded-ads).

## Get it on the stores

[See the Despia server verification example](https://setup.despia.com/native-features/admob/rewarded-ads#verify-rewards-on-your-server) or [connect your Replit app to Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=replit-admob-interstitial-rewarded-ads&utm_content=home_1).