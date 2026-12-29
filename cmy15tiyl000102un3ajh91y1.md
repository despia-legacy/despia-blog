---
title: "How to Add Google AdMob to a React Web App Without React Native"
seoTitle: "How to Add Google AdMob to a React Web App"
seoDescription: "Add Google AdMob to a React web app for iOS and Android with Despia. Show native interstitial and rewarded ads without rewriting your app in React Native."
datePublished: 2026-12-24T06:07:31.375Z
cuid: cmy15tiyl000102un3ajh91y1
slug: react-admob-interstitial-rewarded-ads
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3f56339d-b981-49f6-93ed-627faa088196.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3f56339d-b981-49f6-93ed-627faa088196.png
tags: admob, javascript, ios, react, android

---

If you’ve searched for a way to integrate Google AdMob into a React app, you’ve probably come across quite a few tutorials for React Native. What if your app is already built in React for the web and you don’t want to rewrite it just to show ads?

You can keep your React components, routing and backend. Despia builds your web project into an iOS and Android app with Google Mobile Ads included, so you can display native ads directly from your React code.

Use the same web components when you [publish the React app on iOS and Android](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app) and check that one tap opens one test ad.

## Why a React Native AdMob package won’t work in React DOM

A React Native package expects a React Native app on the other end of the JavaScript call. Installing that dependency in a React website doesn’t give the browser access to Google’s iOS or Android SDK.

With Despia, the same React app can run in the browser and inside the mobile app. The installed version runs in a WebView and has access to the native SDK. That’s why you’ll see a check for Despia in the code below.

## Connect your AdMob account

Publish your React web app and use its production URL in Despia. In [Google AdMob](https://admob.google.com/), open **Apps → Add app**. Add iOS and Android separately and create an **Interstitial** and a **Rewarded** ad unit under each app.

Go to **App → Integrations → AdMob** in Despia. Enable the integration and paste in the App ID and both Ad Unit IDs for each platform. The App ID contains a tilde. Each unit ID has a `/`.

Set up Google’s messages under **Privacy & messaging**, follow the [privacy choices setup](https://setup.despia.com/native-features/admob/privacy-choices) and generate fresh builds. You’ll need those builds on your phones to test either format.

## Install the Despia NPM package

```bash
npm install despia-native
```

In the React file that handles the action, import Despia once.

```javascript
import despia from 'despia-native'
```

## How do I display an interstitial in React?

Put this directly inside the existing event that runs at the end of an activity.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('admob://interstitial')
```

React can mount the same screen more than once. If you put an ad request in `useEffect` just because the screen appeared, returning to that route can trigger another ad. [React Strict Mode](https://react.dev/reference/react/useEffect) also runs an extra effect cycle during development. The user finishing an activity gives you a much more reliable place to call Despia.

An interstitial returns immediately. Save any work before requesting it and don’t use its return value to decide when the ad closed.

## How do I show a rewarded ad in React without granting twice?

Keep the ad request inside the click handler. Use an effect for the listeners only. This matters during development because React Strict Mode can run setup and cleanup again to expose missing cleanup logic.

For a local benefit, use one boolean. Here’s a sample result object from the status channel.

```json
{ "status": "rewarded" }
```

Your UI can read `event.status`. Separately, Despia calls `window.updateRewardedStatus('true')` when the reward is earned. Crediting points in both places could turn one ad into two rewards. In this example only the earned callback reveals the solution.

```jsx
'use client'
import { useEffect, useState } from 'react'
import despia from 'despia-native'

export default function Solution() {
  const [native, setNative] = useState(false)
  const [visible, setVisible] = useState(false)
  const [status, setStatus] = useState('idle')
  useEffect(() => {
    setNative(/despia/i.test(navigator.userAgent))
    function result(event) { setStatus(event.status) }
    function earned(value) {
      if (/despia/i.test(navigator.userAgent) && value === 'true') {
        setVisible(true)
      }
    }
    window.onAdMobRewardedResult = result
    window.updateRewardedStatus = earned
    return () => {
      if (window.onAdMobRewardedResult === result) delete window.onAdMobRewardedResult
      if (window.updateRewardedStatus === earned) delete window.updateRewardedStatus
    }
  }, [])
  return <section>
    <h2>What is 18 × 12?</h2>
    {native && !visible && <button type="button"
      disabled={status === 'waiting'} onClick={() => {
        setStatus('waiting')
        despia('displayrewardedad://')
      }}>Watch an ad for the worked solution</button>}
    <div role="status">
      {visible ? <p>18 × 10 + 18 × 2 = 180 + 36 = 216</p> : <>
        {status === 'dismissed' && 'Closed. Continue practicing.'}
        {['busy', 'failed', 'unavailable'].includes(status) && 'Try again later.'}
      </>}
    </div>
  </section>
}
```

Render one instance in a persistent part of your React app. Don't put this component inside a loop of questions. Every instance would assign the same global callbacks, and the most recent assignment would win.

Use a test ad. Close it before earning the benefit, then try a completed view. A dismissal alone should leave the solution hidden. If an earned signal arrives late, the solution should appear once. Trigger an unrelated parent render and verify that no new ad opens. A page reload clears the local state. For account credits, use [server verification](https://setup.despia.com/native-features/admob/rewarded-ads).

## How do I verify the React integration?

Open the site in a browser first. The user agent check should prevent a native request. Then install the Despia app with Google’s [iOS test ads](https://developers.google.com/admob/ios/test-ads) and [Android test ads](https://developers.google.com/admob/android/test-ads). Check that revisiting a page doesn’t request an interstitial and that closing a video early doesn’t grant the benefit.

If your React app stores credits on a server, have it refresh the balance after [server-side verification](https://setup.despia.com/native-features/admob/rewarded-ads#verify-rewards-on-your-server). For a simple local unlock, the earned callback is enough.

## Why does an interstitial open on the second render?

Check whether an effect watches a persistent success value. Reopening the page can make that condition true again. Trace the original action in the [React event handler](https://react.dev/learn/responding-to-events) and count the requests during a test. The first completion should request one ad. Rendering the confirmation again should request none.

## Add native ads to your React app

[See the Despia AdMob reference](https://setup.despia.com/native-features/admob/rewarded-ads) or [build your React web app for iOS and Android](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=react-admob-interstitial-rewarded-ads&utm_content=home_1).