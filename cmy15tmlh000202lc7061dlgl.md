---
title: "How to Add Google AdMob to a Svelte or SvelteKit Mobile App"
seoTitle: "How to Add Google AdMob to Svelte and SvelteKit"
seoDescription: "Add Google AdMob to Svelte and SvelteKit mobile apps with Despia. Show native ads on iOS and Android and handle rewarded videos in a Svelte 5 component."
datePublished: 2026-12-24T06:07:36.090Z
cuid: cmy15tmlh000202lc7061dlgl
slug: svelte-admob-interstitial-rewarded-ads
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5f9a3175-83f3-4761-b422-bb21b6c39ee8.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5f9a3175-83f3-4761-b422-bb21b6c39ee8.png
tags: admob, javascript, ios, android, svelte

---

If you’re trying to add Google AdMob to a SvelteKit app, you may be wondering whether you have to give up server-side rendering or rebuild the app in a mobile framework. You can keep SvelteKit running exactly where you host it today. Despia adds Google Mobile Ads to the installed iOS and Android apps, and your Svelte components decide when to display the ads.

## Where do you install AdMob?

There are two SDKs involved. Despia includes Google’s SDK in the native build. You install the Despia JavaScript SDK in your Svelte project so you can call it from your frontend.

Start by adding your deployed web URL to Despia. In [AdMob](https://admob.google.com/), open **Apps → Add app**, register iOS and Android separately and create an **Interstitial** and a **Rewarded** ad unit for each.

Copy the App IDs and unit IDs into **App → Integrations → AdMob** in the Despia Editor. Set up **Privacy & messaging** in Google AdMob and put [Privacy choices](https://setup.despia.com/native-features/admob/privacy-choices) in your app settings where required. Create fresh iOS and Android builds.

Now install the NPM package in your Svelte project.

```bash
npm install despia-native
```

## Where do I import Despia in SvelteKit?

Put this in the existing script block of the component that shows your ad.

```javascript
import despia from 'despia-native'
```

If you’re using SvelteKit, keep `window` and `navigator` inside browser events or [onMount](https://svelte.dev/docs/svelte/lifecycle-hooks). The server can render the rest of your page normally.

## Display an interstitial ad

Call Despia at a natural break after an activity finishes. The following goes directly in the event that runs at that point.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('admob://interstitial')
```

Don’t put the request inside a reactive effect. If one of the values the effect reads changes, Svelte could repeat the ad request. Use a single completion event instead.

## See the order of rewarded ad events in Svelte 5

During testing it’s easy to miss a delayed callback if the screen only displays the latest status. Add this temporary component to your persistent SvelteKit layout. It shows the last five events, newest first, and reveals an optional practice question after an earned signal.

The result callback receives an object. This example represents a closed ad.

```json
{ "status": "dismissed" }
```

The separate earned callback receives `'true'` as a string. A mediation adapter may report it after dismissal. Keep the listener available even after you clear the waiting state.

```svelte
<script>
  import { onMount } from 'svelte'
  import despia from 'despia-native'
  let native = $state(false)
  let waiting = $state(false)
  let unlocked = $state(false)
  let events = $state([])

  onMount(() => {
    native = /despia/i.test(navigator.userAgent)
    function result(event) {
      waiting = false
      events = ['Result: ' + event.status, ...events].slice(0, 5)
    }
    function earned(value) {
      if (!native || value !== 'true') return
      waiting = false
      unlocked = true
      events = ['Earned', ...events].slice(0, 5)
    }
    window.onAdMobRewardedResult = result
    window.updateRewardedStatus = earned
    return () => {
      if (window.onAdMobRewardedResult === result) delete window.onAdMobRewardedResult
      if (window.updateRewardedStatus === earned) delete window.updateRewardedStatus
    }
  })
</script>

{#if native}
  {#if unlocked}
    <p>Bonus practice: What is 15% of 80?</p>
  {:else}
    <button disabled={waiting} onclick={() => {
      waiting = true
      despia('displayrewardedad://')
    }}>Watch an ad for one bonus practice question</button>
  {/if}
  <ol aria-live="polite">
    {#each events as entry}<li>{entry}</li>{/each}
  </ol>
{/if}
```

`event.status` reads the current result. `events[0]` is the latest row in your own history. If you see “Earned” above “Result: dismissed”, the UI should show one question. If you only see `busy`, `failed` or `unavailable`, keep the normal practice session available and let the learner retry voluntarily.

Use official test units. Remove the temporary event list from the customer screen after testing. For persistent account rewards use [verified server callbacks](https://setup.despia.com/native-features/admob/rewarded-ads) instead of treating local state as an account ledger.

## Should the callback go in +page.svelte or +layout.svelte?

If the page stays mounted while the video plays, it can own the callback. When several pages use rewarded ads, keep one handler in the shared layout. Otherwise a page change can replace the handler right before a delayed result arrives.

If the reward belongs to a signed-in account, your SvelteKit backend can receive a [verified callback from Google](https://setup.despia.com/native-features/admob/rewarded-ads#verify-rewards-on-your-server) even when the user has left the page.

## Test both versions of your Svelte app

Open the deployed URL in the browser to confirm the page still renders. Then use the installed builds with Google’s [iOS test ads](https://developers.google.com/admob/ios/test-ads) and [Android test ads](https://developers.google.com/admob/android/test-ads). Changes to your Svelte interface can ship over the air. Changes to the AdMob unit IDs require a new native build.

## Should an ad run when a Svelte store changes?

A store can be read again when a component mounts. If a stored completion flag triggers the ad, opening the page again can repeat it. Keep the request with the original completion action and use the store to display what happened. Test a back navigation after closing an interstitial. The [WebView ad setup](https://blog.despia.com/webview-admob-interstitial-rewarded-ads) covers privacy controls that can live outside the component.

## Get it on the stores

[See how to configure interstitials](https://setup.despia.com/native-features/admob/Iinterstitial) or [build your Svelte mobile app with Despia](https://despia.com/).