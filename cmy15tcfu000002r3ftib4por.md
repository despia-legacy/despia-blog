---
title: "How to Add Google AdMob to Your Lovable Mobile App"
seoTitle: "How to Add Google AdMob to a Lovable Mobile App"
seoDescription: "Add Google AdMob to a Lovable mobile app with Despia. Use these Lovable prompts to show native rewarded ads and interstitials on iOS and Android."
datePublished: 2026-12-24T06:07:22.931Z
cuid: cmy15tcfu000002r3ftib4por
slug: lovable-admob-interstitial-rewarded-ads
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b5a9227c-6536-4cd4-a6e0-84e7b15f76d2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b5a9227c-6536-4cd4-a6e0-84e7b15f76d2.png
tags: admob, javascript, ios, android, lovable

---

If you’ve asked Lovable to integrate Google AdMob into your web app, you might have ended up with a button that says “Watch an ad” and no actual ad when you click it. Lovable can build the entire interface for you. To display a native ad, the iOS and Android apps running that interface also need Google’s Mobile Ads SDK.

You can do both without moving your project out of Lovable. We’ll use Despia to build the mobile apps and give Lovable the two JavaScript calls it needs to show an interstitial or a rewarded ad.

To check what happens when someone closes the ad, [create a mobile build from your Lovable app](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) and use a test unit.

## What do you need to change in Lovable?

Very little. Your existing authentication, database and pages can stay where they are. [Publish your Lovable project](https://docs.lovable.dev/features/publish), copy the published URL and use it to [create a Despia project](https://setup.despia.com/platform-support/lovable).

The distinction matters if you’ve already generated a mobile build somewhere else. Adding an NPM dependency in Lovable changes your web project. The build that includes Google Mobile Ads comes from Despia.

## Set up the ads before you prompt Lovable

[Create an app in AdMob](https://support.google.com/admob/answer/9989980) for each platform you’re shipping. Inside each app, open **Ad units** and create an **Interstitial** unit and a **Rewarded** unit. For the latter, choose the amount and name of the item the user gets for watching.

In Despia, open **App → Integrations → AdMob**. Turn it on, add the iOS and Android App IDs and fill in the corresponding interstitial and rewarded unit IDs. App IDs contain a tilde. Ad unit IDs contain a slash. You can leave all of those values out of the Lovable prompt.

Publish your consent messages in AdMob under **Privacy & messaging**. Add [Privacy choices](https://setup.despia.com/native-features/admob/privacy-choices) to the settings screen so users can reopen Google’s form where required. Generate fresh builds and install them on your test phones.

## What do I paste into Lovable?

Start with the package. Lovable can install it directly from the chat.

```plaintext
Read https://setup.despia.com/native-features/admob/rewarded-ads
and https://setup.despia.com/native-features/admob/Iinterstitial
plus https://setup.despia.com/native-features/admob/privacy-choices before making changes.
Install the NPM package despia-native and import the default
export as despia. Keep all native ad calls on the client.
Show the ad controls only inside the installed Despia app.
```

If you’ve connected your GitHub repository, you can also run `npm install despia-native` yourself. This is what the import should look like.

```javascript
import despia from 'despia-native'
```

## Add an interstitial in Lovable

Paste the following into the chat along with the point in your app where the ad belongs.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('admob://interstitial')
```

There’s a reason to be specific here. If you tell Lovable to display an ad on a particular page, it might add it every time that page loads. Instead, ask it to run those two lines once at a natural pause after an activity finishes. Returning to the page shouldn’t request another ad.

## How to integrate rewarded ads with Lovable

Ask Lovable to build the offer as two parts. A parent listens for the native event. The child renders a preview that you can exercise in Lovable without pretending an ad has played.

Start with this result object. It is an example of the value passed to `window.onAdMobRewardedResult`.

```json
{ "status": "busy" }
```

Read `event.status` for display. For an earned local benefit, this example uses `window.updateRewardedStatus('true')`. Do not award anything simply because the user pressed Watch. Account credits require [server verification](https://setup.despia.com/native-features/admob/rewarded-ads).

Save this in `Offer.jsx`. Both components live in the same file.

```jsx
'use client'
import { useEffect, useState } from 'react'
import despia from 'despia-native'

export function OfferView({ status, unlocked, onWatch }) {
  const help = {
    idle: 'You can continue with the free layout.',
    busy: 'An ad request is already in progress.',
    unavailable: 'No ad ready. Try again later.',
    failed: 'The offer could not load.',
    dismissed: 'Your free layout is still available.',
    waiting: 'Requesting ad…',
    rewarded: 'Reward reported.'
  }
  if (unlocked) return <article style={{ border: '3px double teal', padding: 20 }}>
    Botanical card preview
  </article>
  return <aside>
    <button disabled={!onWatch || status === 'waiting'} onClick={onWatch}>
      Watch an ad to preview the Botanical card
    </button>
    <p role="status">{help[status]}</p>
  </aside>
}

export default function Offer() {
  const [native, setNative] = useState(false)
  const [status, setStatus] = useState('idle')
  const [open, setOpen] = useState(false)
  useEffect(() => {
    setNative(/despia/i.test(navigator.userAgent))
    function result(event) { setStatus(event.status) }
    function earned(value) {
      if (value === 'true' && /despia/i.test(navigator.userAgent)) setOpen(true)
    }
    window.onAdMobRewardedResult = result
    window.updateRewardedStatus = earned
    return () => {
      if (window.onAdMobRewardedResult === result) delete window.onAdMobRewardedResult
      if (window.updateRewardedStatus === earned) delete window.updateRewardedStatus
    }
  }, [])
  if (!native) return null
  return <OfferView status={status} unlocked={open} onWatch={() => {
    setStatus('waiting')
    despia('displayrewardedad://')
  }} />
}
```

In a development-only preview, import `{ OfferView }` and render `<OfferView status="busy" unlocked={false} />`. The button should be disabled because the preview has no `onWatch` handler. `help[status]` resolves to the busy message. Set `unlocked={true}` to inspect the border and text. That only tests the design.

In the real app, mount the default `Offer` once in a stable parent. Keep the normal screen available. Check dismissal, an unavailable ad and a completed test ad separately. A delayed earned event should still reveal the card while the parent is mounted.

## Why does the button work on my phone but disappear on the web?

The same Lovable URL runs in both places. The user agent check keeps the native calls inside Despia. If your project uses server rendering, keep the checks inside client events and register the callback after the app mounts.

Try Google’s [iOS test ads](https://developers.google.com/admob/ios/test-ads) and [Android test ads](https://developers.google.com/admob/android/test-ads) in the installed builds. You can change the button in Lovable and publish it over the air. Rebuild in Despia when you change the native unit IDs.

## Can I change the reward in Lovable after release?

You can change the wording in the web project. Before changing the amount promised, compare it with the ad unit configuration and the value your backend actually credits. Check an older installed build as well. The [Lovable update guide](https://blog.despia.com/lovable-ota-updates) explains which changes need another native build.

## Get it on the stores

[Read the native AdMob reference](https://setup.despia.com/native-features/admob/rewarded-ads) or [build your Lovable app for iOS and Android](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=lovable-admob-interstitial-rewarded-ads&utm_content=home_1).
