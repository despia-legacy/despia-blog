---
title: "How to Add Google AdMob to a Vue.js Mobile App for iOS and Android"
seoTitle: "How to Add Google AdMob to a Vue.js Mobile App"
seoDescription: "Add Google AdMob to a Vue.js mobile app using Despia. Install the NPM package, show native ads and handle rewarded video results directly in Vue 3."
datePublished: 2026-12-24T06:07:36.160Z
cuid: cmy15tmnk000308jn0hidhg6e
slug: vuejs-admob-interstitial-rewarded-ads
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/01da8c0b-2461-4ebc-a166-cb91fcffeea5.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/01da8c0b-2461-4ebc-a166-cb91fcffeea5.png
tags: admob, javascript, ios, android, vue

---

If you’re looking for an AdMob plugin for Vue.js, the first thing to work out is how you’re turning your Vue project into a mobile app. Vue can display the button and update your interface when someone earns a reward. The app running Vue needs to include Google’s native Mobile Ads SDK.

With Despia, you can add that SDK to your iOS and Android builds and call it from a regular Vue component. You can keep your existing router, components and backend.

## How do you get AdMob into a Vue app?

Deploy your Vue web app and connect the URL to Despia. Then open [Google AdMob](https://admob.google.com/) and register an app for each platform under **Apps → Add app**.

In each app, go to **Ad units**. Create an **Interstitial** unit for full-screen ads between activities and a **Rewarded** unit for ads the user chooses to watch.

Enable AdMob under **App → Integrations → AdMob** in Despia. Add both App IDs and the two unit IDs belonging to each platform. Configure **Privacy & messaging** in Google AdMob and [add the privacy options entry point](https://setup.despia.com/native-features/admob/privacy-choices) where required. Install a fresh Despia build on each phone.

## Install the NPM package

From the root of your Vue project, run the following command.

```bash
npm install despia-native
```


## Import Despia in your Vue component

Add one import to the existing `<script setup>` block.

```javascript
import despia from 'despia-native'
```

## How to display an interstitial ad in Vue.js

If your app already emits an event when an activity finishes, put this in the parent’s existing handler at a natural break.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('admob://interstitial')
```

That call asks the phone to display a full-screen ad. There’s no need to build a modal in Vue. Keep the request out of your router hooks so an ordinary page change never triggers it.

## How to display a rewarded ad

Register this callback once on the client, for example inside the existing `onMounted` block in your main layout.

```javascript
window.onAdMobRewardedResult = ({ status }) => {
  console.log(status)
}
```

In the method already connected to the offer’s `@click` event, call Despia directly.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('displayrewardedad://')
```

The result appears in the JavaScript console. Replace the log with the corresponding change to your Vue state once you’ve verified the integration. Use `rewarded` to unlock the local benefit. Clear the waiting state on every result and let the user choose whether to try again if the ad is unavailable.

For account balances, use [server-side verification](https://setup.despia.com/native-features/admob/rewarded-ads#verify-rewards-on-your-server) before recording the credit.

## Why does a different Vue page receive the reward?

Every component runs in the same window. Registering `window.onAdMobRewardedResult` in a second component replaces the first handler.

This is particularly easy to miss when you use [KeepAlive](https://vuejs.org/api/composition-api-lifecycle.html). A component can stay mounted even when its page disappears. Keep one callback in the shared layout and one pending offer at a time. That also lets you handle an earned result that arrives after dismissal.

Test with Google’s [iOS test ads](https://developers.google.com/admob/ios/test-ads) and [Android test ads](https://developers.google.com/admob/android/test-ads). Open a second route and come back. The page should still display your offer without launching another ad.

## Can Vue route changes grant an old reward twice?

Complete one test offer, switch views and come back. Check the reward history separately from the visible balance. If the balance changes again without a new offer, look for a watcher reacting to the previous result. Treat a displayed status as UI state and record each verified reward only once. If rewards are stored on your server, compare the [server verification workflow](https://blog.despia.com/replit-admob-interstitial-rewarded-ads) with your own endpoint.

## Add AdMob to your Vue mobile app

[Read the Despia AdMob documentation](https://setup.despia.com/native-features/admob/rewarded-ads) or [build your Vue.js app for iOS and Android](https://despia.com/).
