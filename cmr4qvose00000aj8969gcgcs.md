---
title: "Despia Offline Not Working: Local Server vs PWA"
seoTitle: "Despia Offline Not Working: Local Server vs PWA"
seoDescription: "Diagnose offline loading in Despia. Test the Local Server manifest, service worker cache and network-dependent routes on an installed mobile app."
datePublished: 2026-07-03T09:42:26.402Z
cuid: cmr4qvose00000aj8969gcgcs
slug: despia-offline-not-working-local-server-vs-pwa
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/602c4465-0fa2-496c-a3f6-d4e59cffaa22.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/602c4465-0fa2-496c-a3f6-d4e59cffaa22.png
tags: webview, webapp, pwa

---

You watched the setup video, filled in every field, pushed a build, and now TestFlight opens to "Unable to connect to server. Please check your internet." Your internet is fine. The build is fine. What happened is that you turned on offline support, skipped the warning the dashboard showed you, and the app is now trying to serve itself from a place that has nothing in it.

For the JavaScript examples, check which document is active when the network fails. An offline page that opens successfully can still depend on a live API for its data. Show a clear unavailable state instead of displaying a stale record as current.

Start with the route you expect to work offline. Does the app shell load? Does the screen have any data? A successful launch and a successful request for fresh data are separate tests.

For a hosted PWA, [follow the store installation steps](https://blog.despia.com/publish-pwa-app-store-google-play-despia) and repeat the test on each phone with the network disabled.

## The two offline modes, and what each one really does

Under Despia > Settings > Offline Support, check which mode the installed build uses.

**Local Server (Native)** serves downloaded web assets from the device. After the assets are available locally, a compatible frontend can start without a network connection. Remote API calls still need a fallback.

**PWA** leaves your app hosted where it already is and relies on a service worker you wrote to cache assets in the browser and serve them when the network is gone. Despia does not write the service worker for you. Your web app owns that logic, exactly as it would in Safari or Chrome.

The difference that trips people up is not just what each mode needs, it is how each one behaves when it is set up wrong.

In PWA mode, online success can hide an empty cache. A worker can also return stale assets while online. Test a previously visited route and a new route separately.

Local Server fails closed. Once it is enabled, Despia always loads the app from the local cache built off the manifest, online or not. It does not fall back to your live https site when the manifest will not resolve, because in this mode the app is meant to run entirely from the device. So a Local Server that is not set up correctly does not load at all, even on a full network. That is why you can be sitting on Wi-Fi and still get "Unable to connect to server."

## Despia Local Server not working: the missing manifest

When you enable Local Server, Despia looks for a manifest at `/despia/local.json` on your origin. That file lists the assets to pull onto the device. If that URL does not return a real Despia manifest, there is nothing to bundle, and the local server has nothing to serve. Boot, empty, error.

First, open the manifest URL directly.

```plaintext
https://your-app.com/despia/local.json
```

If you get your app's client-side 404 page back instead of JSON, that is the whole problem. Your SPA router caught the request, saw a route it didn't recognise, and served the catch-all 404 view. Despia asked for a manifest and got an HTML error page. The dashboard warned you about exactly this before you enabled it, and it is easy to click past.

Here is the part people miss: you do not write that manifest by hand. It is generated at build time by the `@despia/local` plugin, which scans your output directory and writes `despia/local.json` with the list of assets. A 404 at that URL almost always means the plugin was never added to your build, so the file does not exist to serve.

Install it:

```shellscript
npm install --save-dev @despia/local
```

Then wire it into your build. Vite:

For the page that tests the native bridge, run `npm install despia-native` in the web project and import the SDK once at the top of the client module.

```javascript
import despia from 'despia-native'
```

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import { despiaLocalPlugin } from '@despia/local/vite';

export default defineConfig({
  plugins: [despiaLocalPlugin()]
});
```

There are official plugins for Webpack, Rollup, Nuxt, SvelteKit, Astro, Remix, and esbuild, plus a universal CLI you can drop into a `postbuild` script if your build tool is not in the list:

```json
{
  "scripts": {
    "build": "your-build-command",
    "postbuild": "despia-local"
  }
}
```

Rebuild and redeploy your web app, then confirm `/despia/local.json` returns JSON with an `entry`, a `deployed_at` timestamp, and an `assets` array. You do not need a new Despia build for this. Despia checks the manifest on launch, so once the correct file is live, close the app and open it again and it resolves. Keep the manifest at exactly `despia/local.json`. Despia looks for it at that path to detect and apply updates, so do not move or rename it. If the URL still returns your SPA shell after adding the plugin, your host is rewriting unknown paths to `index.html` before the static file is served, and you need to let that one path through untouched.

## Local Server runs over HTTP, and that has consequences

Despia’s Local Server uses a local HTTP origin. Check `window.location.origin` and `window.isSecureContext` in the installed WebView. A provider can require an approved HTTPS return URL even when the browser treats a loopback origin as trustworthy. Test the specific sign-in flow you depend on.

The trade you get for that limitation is the native file system, which comes with much larger storage limits than a browser cache. For a media-heavy app that wants to hold a lot of assets locally, that headroom matters.

So Local Server is a good fit when:

*   You built a client-rendered SPA (React with Vite is the common case).
    
*   You want true zero-network boot.
    
*   You are not depending on secure-context-only browser APIs.
    

If the app requires a hosted origin, compare the service worker approach and test its offline fallback.

## Local Server and SSR: it is the rendering mode, not the framework

People assume Local Server means React with Vite only. It does not. The `@despia/local` plugin supports Vite, Webpack (so Create React App, Vue CLI, Angular), Rollup, Nuxt, SvelteKit, Astro, Remix, and esbuild, plus the universal CLI. What actually matters is not the framework name, it is what your build produces.

Local Server serves static files off the device. So the rule is about rendering mode:

*   If your build outputs static assets to a directory (a client-rendered SPA, or a prerendered or statically exported site), the plugin scans that directory, writes the manifest, and Local Server works. This is true even for Nuxt, SvelteKit, Astro, and Remix when you build them to static output.
    
*   If your app renders every page on a server, per request, at runtime, there is nothing static to put on the device and no server on the phone to render it. That app cannot use Local Server.
    

A default Next.js app in full server mode is the clearest case that will not work. Prerender or statically export it, or switch to PWA. When you genuinely need runtime server rendering, PWA is the offline route that fits, because it keeps your app on its real origin and lets a service worker handle the offline shell.

## Despia PWA offline not working: the service worker is yours

Select PWA in Despia's offline settings and the offline behaviour becomes your service worker's job. A service worker is client-side code. Offline handling has to be client-side by nature: the whole point is that there is no connection to the server when it runs, so the logic that decides what to serve has to already be sitting on the device, in the browser, inside the app's own web logic.

Check these two service worker issues separately.

1.  **It was never set up correctly.** The worker registers but caches nothing useful, or scopes the cache wrong, so the first offline load has no shell to fall back to.
    
2.  **It never clears its cache when online.** The worker keeps serving an old cached version even when the device has a network. That is the failure that quietly wrecks your Despia OTA updates, covered below.
    

A service worker that looks plausible in code review can still fail both of these. The only way to know is to test it, and there is exactly one test that counts.

## Compare the browser and installed app

Use a standalone PWA as a baseline. The installed Despia build can have different storage, service worker support and configuration. Test each environment independently.

The procedure:

1.  Install your web app as a PWA on your phone. Not the Despia build. The web app, added to the home screen from the browser.
    
2.  Open it online. Confirm the worker has installed, controls the page and has cached the assets you need. Close the app.
    
3.  Turn Wi-Fi **and** cellular off. Both of them, manually.
    
4.  Open the PWA again.
    

If the page fails, check the worker scope, cached responses and whether the failing route makes a network request. A cached start screen can still lead to an unavailable detail page.

One trap in the test itself: do not use airplane mode. Airplane mode can leave Wi-Fi on, so the device is still online and you are testing nothing. Turn the two radios off by hand.

Repeat the same sequence in your installed Despia app. If only one environment fails, compare the origin, cached routes and service worker state before changing the code.

## The OTA trap: serving stale cache breaks your updates

When Despia loads a hosted app, a service worker can keep returning an old bundle after a deployment. Add a visible version label to a test build, reconnect the device and confirm that the new version eventually replaces the cached one.

Choose an update strategy that revalidates the entry page and makes the new assets available together. Test a return from offline mode with a previous version installed. Check that the app does not mix an old page with missing JavaScript files.

You want the worker to serve cache offline, and refresh cache online. Not one or the other.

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
| Storage headroom | Large, native file system | Browser cache limits |
| Who owns the offline logic | Despia manifest at `/despia/local.json` | Your service worker |
| Best fit | Locally available frontend assets | Existing service worker and cache strategy |

Whichever you pick, the environment check inside your app stays the same:

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('successhaptic://')
```

## Add offline support to your app

For [Local Server](https://setup.despia.com/local-server/introduction), validate the deployed manifest. For [service workers](https://setup.despia.com/native-features/service-workers), inspect the cached routes. Repeat the offline launch on an installed [Despia build](https://despia.com/) after a deployment.

[Read the full docs at setup.despia.com](https://setup.despia.com)
