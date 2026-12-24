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

## Call an interstitial from SvelteKit

Put this in `src/lib/ads.js`. In a plain Svelte project, any module you import from your component will do.

```javascript
import despia from 'despia-native'

export function showInterstitial() {
  const isDespia = navigator.userAgent.toLowerCase().includes('despia')
  if (isDespia) despia('admob://interstitial')
}
```

In SvelteKit, import it with `import { showInterstitial } from '$lib/ads.js'`. Call it from the browser after a completed activity, at a natural break. Avoid calling it in a reactive effect. Updating a value that the effect reads could display the ad again.

Notice that `navigator` is inside the function. SvelteKit can import the module while rendering a page on the server without trying to read the user agent at that point.

## Handle a rewarded ad in Svelte 5

AdMob tells the installed app when someone earns a reward. Despia passes the result to your web app through `window.onAdMobRewardedResult`. [Svelte’s onMount](https://svelte.dev/docs/svelte/lifecycle-hooks) gives you a convenient place to register that callback on the client.

```svelte
<script>
  import { onMount } from 'svelte'
  import despia from 'despia-native'

  let { offer, onEarned } = $props()
  let isDespia = $state(false)
  let pending = $state(false)
  let message = $state('')

  onMount(() => {
    function result({ status }) {
      pending = false
      if (status === 'rewarded') onEarned()
      if (['busy', 'unavailable', 'failed'].includes(status)) {
        message = 'No ad available right now.'
      }
    }

    window.onAdMobRewardedResult = result
    isDespia = navigator.userAgent.toLowerCase().includes('despia')
    return () => {
      if (window.onAdMobRewardedResult === result) {
        delete window.onAdMobRewardedResult
      }
    }
  })

  function watch() {
    if (isDespia && pending === false) {
      pending = true
      message = ''
      despia('displayrewardedad://')
    }
  }
</script>

{#if isDespia}
  <button type="button" disabled={pending} onclick={watch}>
    Watch an ad for {offer}
  </button>
  <p role="status">{message}</p>
{/if}
```

Supply the benefit as `offer` and pass a function as `onEarned`. The component hides the offer in a regular browser. A dismissed video clears the loading state, and an earned result calls your function.

## Should this go in +page.svelte or +layout.svelte?

If you only display ads on one page and it stays mounted, that page can own the callback. If several routes offer the same benefit, put a single instance in their shared layout. Otherwise, navigating away can remove the handler before a delayed result arrives.

For account credits, use [AdMob server-side verification](https://setup.despia.com/native-features/admob/rewarded-ads#verify-rewards-on-your-server). Your SvelteKit server can receive the signed callback even when the user has already left the page.

## Test the installed app

Check that the published site still renders in a browser, then install your Despia builds with Google’s [iOS](https://developers.google.com/admob/ios/test-ads) and [Android](https://developers.google.com/admob/android/test-ads) test ads. If you change an ad unit in Despia, rebuild before testing the new value.

## Get it on the stores

[See the native ad setup](https://setup.despia.com/native-features/admob/Iinterstitial) or [turn your Svelte app into an iOS and Android app with Despia](https://despia.com/).
