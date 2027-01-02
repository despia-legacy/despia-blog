---
title: "Despia Offline Not Working: Local Server vs PWA"
seoTitle: "Despia Offline Not Working: Local Server vs PWA"
seoDescription: "Diagnose offline loading in Despia. Test the Local Server manifest, service worker cache and network-dependent routes on an installed mobile app."
datePublished: 2026-07-03T09:42:26.402Z
cuid: cmr4qvose00000aj8969gcgcs
slug: despia-offline-not-working-local-server-vs-pwa
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5b6e47b8-859e-4c98-bb35-6f5be8592bfc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5b6e47b8-859e-4c98-bb35-6f5be8592bfc.png
tags: webview, webapp, pwa

---

If your Despia app opens online but shows **Unable to connect to server** in airplane mode, start with the offline mode you selected. A Local Server build needs a downloadable set of web files. A PWA build needs a service worker that can answer the very first request after the app closes.

**Can you open the app from its icon with Wi-Fi and cellular data off?** That’s a different test from opening a page online and then losing the connection. An already open screen can keep working from memory even when the phone has nothing saved for the next launch.

First get the screen to open. Then check the data. A cached account page may still need a live API to show the latest balance or order status.

For a hosted PWA, [follow the store installation steps](https://blog.despia.com/publish-pwa-app-store-google-play-despia) and repeat the test on each phone with the network disabled.

## Which offline mode is your installed app using?

Open **App → Settings → Offline Support** in Despia. If you change the native mode, raise the version code, create a new build and install it before testing.

**Local Server** downloads your frontend files to the device on first launch and serves them at `http://localhost`. The first download needs a connection. Check the manifest on your hosting domain if a new installation fails even on Wi-Fi.

**PWA** keeps your hosted origin. Your service worker chooses what to cache and what to serve when a request fails. A successful visit while online doesn’t prove the worker cached the start page. If this is your setup, skip to the Android restart test below.

## Where should I look for the Local Server manifest?

Open the following path on the domain where you deployed your frontend. Substitute your real domain.

```bash
curl -i https://your-app.com/despia/local.json
```

Look at the body as well as the status code. A host can return **200 OK** and still send your HTML homepage for every unknown path. If you see `<!doctype html>`, check that the deployed files include `despia/local.json` and that your host serves the file before applying an SPA fallback. A 404 can also mean you published the wrong output directory.

## Generate and check a real manifest

In the frontend package, install the [Despia build plugin](https://setup.despia.com/local-server/reference).

```bash
npm install --save-dev @despia/local
```

For Vite, add `despiaLocalPlugin()` to the plugins you already have. Here’s a minimal `vite.config.js`. Keep your React or Vue plugin and any existing build settings.

```javascript
import { defineConfig } from 'vite'
import { despiaLocalPlugin } from '@despia/local/vite'

export default defineConfig({
  plugins: [despiaLocalPlugin()]
})
```

If you already have a static build and want to inspect the output before changing your configuration, use the CLI instead. Run this from the project root after your normal build. Replace `dist` with the actual output directory if it differs.

```bash
npx despia-local dist
node -e "const m = require('./dist/despia/local.json'); console.log(m.entry, m.assets.length, m.assets.includes(m.entry))"
```

We ran the CLI from `@despia/local` 1.0.9 against a directory containing one HTML file, one stylesheet and one JavaScript file. The tool printed `Included undefined assets` on that run. The second command returned **/index.html 3 true**. Here’s the generated file.

```json
{
  "entry": "/index.html",
  "deployed_at": "1798892795839",
  "assets": [
    "/assets/app.css",
    "/assets/main.js",
    "/index.html"
  ]
}
```

The check counts the actual entries and confirms the starting file is listed. It can’t tell you whether your host has deployed those files. Publish the output directory, then open the manifest URL again and verify that each listed URL returns its real file. Check the content type of the JavaScript and stylesheet too.

To run the CLI automatically on a project that writes to `dist`, merge this setting into the existing `scripts` in `package.json`. Keep your original build command and any other postbuild work. Choose the plugin or the CLI so you generate the file once.

```json
{
  "scripts": {
    "postbuild": "despia-local dist"
  }
}
```

A corrected manifest is a web deployment for a build that already has Local Server enabled. Open it online so Despia can check `deployed_at` and download the assets. Changing the offline mode or adding a native runtime fix requires an updated app binary.

## Will sign-in still work from localhost?

Despia’s Local Server uses a local HTTP origin. Check `window.location.origin` and `window.isSecureContext` in the installed WebView. A provider can require an approved HTTPS return URL even when the browser treats a loopback origin as trustworthy. Test the specific sign-in flow you depend on.

For a file-heavy app, check the actual amount downloaded on first launch. Store only the assets you need, then test the app on a phone with limited storage. For a product that needs a specific hosted origin for sign-in, test the callback before choosing a mode.

## Can Next.js, Nuxt or SvelteKit work offline?

Look at your build output. A statically exported project with a working entry document and all its assets is a candidate for Local Server. The [framework reference](https://setup.despia.com/local-server/reference) covers Vite, Webpack, Rollup, Nuxt, SvelteKit, Astro, Remix, esbuild and the standalone CLI.

A server-rendered page that needs a new database query on each request still needs its server. For a hosted Next.js app, keep that server online and design a response for the moments when the phone can’t reach it. This [v0 and Next.js service worker example](https://blog.despia.com/v0-mobile-app-offline-nextjs-service-worker) shows how to offer a reconnect screen without caching private pages.

## Why does my Android PWA fail after I close the app?

In Despia, set **App → Settings → Offline Support** to **PWA**. Use a fresh Android build that includes the [January 2 offline startup change](https://setup.despia.com/changelog). If the first offline request fails or the worker returns a browser error, the updated runtime will **retry once**. If the retry fails too, you’ll see the offline screen.

The retry gives an existing cache a second chance. It can’t download a missing start page while the phone is offline. Here’s how to test it.

1. Install the new build and open it online. Give your [service worker](https://setup.despia.com/native-features/service-workers) time to install, activate and cache the route configured as your start page.
2. Check that the page is controlled. In the test WebView’s JavaScript console, run the snippet below. If the first visit has no controller yet, reload online and check again.
3. Completely close the app. Turn off Wi-Fi and mobile data, then open it from the app icon. Test the start screen before navigating anywhere else.
4. Repeat with an account that lands on a different route after sign-in. Check that signed-out visitors cannot see content from the previous session.

```javascript
console.table({
  origin: location.origin,
  path: location.pathname,
  workerSupported: 'serviceWorker' in navigator,
  controlled: Boolean(navigator.serviceWorker?.controller)
})
```

If `controlled` is false after the online reload, check that your worker’s scope includes the start page. If it’s true but the app won’t restart, inspect the worker’s navigation handler. For example, caching `/home` won’t help if the first request is for `/` and your handler only looks for an exact match. A controller proves the page has a worker. It doesn’t prove the worker can serve that URL offline.

## Compare the browser and installed app

Use a standalone PWA as a baseline. The installed Despia build can have different storage, service worker support and configuration. Test each environment independently.

1. Install or open your hosted PWA on the same phone. Let the worker take control and populate the cache in that browser.
2. Close the PWA, disable Wi-Fi and cellular data and reopen it. Airplane mode can leave Wi-Fi enabled, so verify both connections.
3. Compare the origin, starting path and controller status with the installed build. If the browser works but the installed app fails, verify that the app contains the PWA setting and has completed its own online visit.

A successful offline home screen can still lead to an unavailable detail page. Try a page you visited online and another one you never opened. Show a clear message when a route or its data is unavailable.

## How do I keep offline pages up to date?

When Despia loads a hosted app, a service worker can keep returning an old bundle after a deployment. Add a visible version label to a test build, reconnect the device and confirm that the new version eventually replaces the cached one.

Choose an update strategy that revalidates the entry page and makes the new assets available together. Test a return from offline mode with a previous version installed. Check that the app does not mix an old page with missing JavaScript files.

For account changes, check cached responses before and after signing out. A previously opened screen must never expose another customer’s data.

With Local Server, inspect the deployed manifest and its `deployed_at` timestamp after a new web build. Verify which version opens after reconnecting. A manifest update cannot add a missing native SDK to an existing binary.

## Which one to pick

Choose PWA mode when your hosted app already has a service worker and you can specify what should remain available offline. A server-rendered Next.js route still needs a cached response or an offline fallback when the server is unreachable.

Choose Local Server when you can produce a client-side build with a complete asset manifest. Try launching after the first successful download with networking disabled. Record which screens can render from saved data and which need a connection.

|  | Local Server | PWA |
| --- | --- | --- |
| How it serves | From device file system | From your origin, cached by your service worker |
| Protocol | HTTP | HTTPS |
| Rendering mode | Static assets or a client-rendered build | Hosted routes with a deliberate offline response |
| Authentication | Verify local origin and redirect support | Verify hosted origin and offline session behavior |
| Where files live | On the device’s file system | WebView cache storage |
| Who owns the offline logic | Despia manifest at `/despia/local.json` | Your service worker |
| Best fit | Locally available frontend assets | Existing service worker and cache strategy |

For a repeatable check, record the installed version, start path and what you see before the phone reconnects. Compare the same three details after your next deployment.

## Add offline support to your app

For [Local Server](https://setup.despia.com/local-server/introduction), validate the deployed manifest. For [service workers](https://setup.despia.com/native-features/service-workers), inspect the cached routes. Repeat the offline launch on an installed [Despia build](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=despia-offline-not-working-local-server-vs-pwa&utm_content=home_1) after a deployment.

[Open your project in Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=despia-offline-not-working-local-server-vs-pwa&utm_content=studio_1) and check which offline mode is in your installed build.
