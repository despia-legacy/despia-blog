---
title: "PWABuilder App Rejected? Make a Useful Screen Work Offline"
seoTitle: "PWABuilder App Rejected? Make a Useful Screen Work Offline"
seoDescription: "Build a cached visitor guide, test an offline iPhone relaunch and configure service workers in Despia after a PWABuilder minimum functionality rejection."
datePublished: 2026-12-28T04:19:49.713Z
cuid: cmy6rqfsg000002p4dvrkgnr5
slug: pwabuilder-ios-offline-screen-app-review
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6fabee24-755a-4c8a-a018-197d75f04088.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6fabee24-755a-4c8a-a018-197d75f04088.png
tags: javascript, ios, pwa

---

If your PWABuilder iPhone app was rejected for minimum functionality, try one test before changing wrappers. Open the app online, visit the screen a customer relies on, close the app and reopen it in airplane mode. Can they still do something useful?

You can keep your PWA’s hosted URL and use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=pwabuilder-ios-offline-screen-app-review&utm_content=home_1) to make a useful part of the app available without a connection. Here we’ll save public directions that a visitor can reopen at the venue. If the page needs a current ticket or personal details, keep those out of this public cache.

Follow the [PWA publishing steps for iOS and Android](https://blog.despia.com/publish-pwa-app-store-google-play-despia) and test the first offline launch on the installed app.

## Did Apple actually ask for offline support?

Read the rejection first. [Apple's Guideline 4.2](https://developer.apple.com/app-store/review/guidelines/#minimum-functionality) asks whether the app provides enough utility beyond a repackaged website. It doesn't prescribe offline mode. If your customers always need a live connection to do their work, choose a different improvement. A cached error screen alone does little for them.

[PWABuilder documents its iOS packaging approach](https://github.com/pwa-builder/PWABuilder/blob/main/docs/builder/faq.md). Start by testing the package you already have. If you want to keep your hosted web interface and manage the native build in [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=pwabuilder-ios-offline-screen-app-review&utm_content=home_2), the same web code below can be used there. You don't install a second wrapper inside the first one.

## Which part of the app should work offline?

Use a public guide with no personal data, ticket numbers or live availability. Create a folder called `visit` on a test HTTPS site. Serve the following two files directly from that folder. The page has no external fonts, scripts or images, so one cached HTML response can render the entire guide.

Save this as `/visit/index.html`.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Visitor guide</title>
<h1>Visitor guide</h1>
<p>West entrance · Level 1</p>
<ol>
  <li>Enter through the glass doors on Oak Street.</li>
  <li>Follow the blue floor line to the lift.</li>
  <li>Take the lift to Level 2 for the exhibition.</li>
</ol>
<p id="status" role="status">Checking offline access…</p>
<script type="module">
const status = document.querySelector('#status')
try {
  if (!('serviceWorker' in navigator)) throw Error('Unavailable')
  await navigator.serviceWorker.register('/visit/sw.js')
  await navigator.serviceWorker.ready
  const cache = await caches.open('visitor-guide-v1')
  const page = await cache.match('/visit/index.html')
  status.textContent = page ? 'Guide saved on this device' : 'Guide not saved'
} catch {
  status.textContent = 'Offline access unavailable. Keep this page open.'
}
</script>
</html>
```

Save the worker as `/visit/sw.js`. Serve it with a JavaScript content type. Check that your hosting provider doesn't return your website's HTML fallback for this filename.

```javascript
const guide = '/visit/index.html'
const cacheName = 'visitor-guide-v1'

self.addEventListener('install', event => {
  event.waitUntil(caches.open(cacheName).then(cache => cache.add(guide)))
})

self.addEventListener('fetch', event => {
  const url = new URL(event.request.url)
  if (url.origin !== self.location.origin ||
      event.request.method !== 'GET' ||
      url.pathname !== guide || url.search) return

  event.respondWith((async () => {
    const cache = await caches.open(cacheName)
    const saved = await cache.match(guide)
    return saved || fetch(event.request)
  })())
})
```

## Why does the exact launch URL matter?

This worker deliberately handles only `/visit/index.html`. Opening the root URL, `/visit/` or a link with tracking parameters won't use that cached response. Set the test app's launch URL to the full HTTPS address ending in `/visit/index.html`. If your production app already has a worker, integrate the route into its existing caching strategy before deployment.

The demo is cache-first. Change the cache name in both files when you revise the guide and verify activation after closing old clients. A production app needs an update policy. Never cache live admission rights or present old availability as current.

## How do I enable it in Despia?

In the Despia Editor, open **App → Settings → Offline Support**, select **PWA**, increase the version code and install a fresh native build. [Despia's service worker documentation](https://setup.despia.com/native-features/service-workers) explains why the previous binary can ignore registration. Enabling the switch doesn't generate the worker.

Open the installed app online until you see “Guide saved on this device.” Close it, disconnect and relaunch. Confirm the directions remain readable. Run the test again on a fresh install that has never connected. The cache cannot be populated on that first offline launch. For a first-run offline requirement, investigate [bundling the web build locally](https://setup.despia.com/local-server/introduction).

Give App Review the actual navigation path, the initial online step and what remains available without reception. Only describe behavior you've reproduced on the submitted build.
