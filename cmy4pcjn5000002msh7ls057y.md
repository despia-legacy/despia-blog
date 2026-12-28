---
title: "Claude Code Mobile App Loads but Shows No Data in Vite"
seoTitle: "Claude Code Mobile App Loads but Shows No Data in Vite"
seoDescription: "Fix a Claude Code mobile app that loads but shows no data. Check which API URL Vite shipped, rebuild the web app and verify the result inside Despia."
datePublished: 2026-12-26T17:37:29.959Z
cuid: cmy4pcjn5000002msh7ls057y
slug: claude-code-mobile-app-vite-api-url
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a1bb1418-8a9c-498d-ae5a-871c0324af56.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a1bb1418-8a9c-498d-ae5a-871c0324af56.png
tags: javascript, vite, claude-code

---

If you’ve built a web app with Claude Code and the first screen opens on your phone but the list never loads, check where the app is asking for data. Your laptop can reach a development server at `localhost`. On a physical phone that address normally points back to the phone itself.

You can keep your Vite frontend and your existing backend when you [turn the project into an iOS and Android app with Despia](https://despia.com/). Both addresses need to work away from your development machine.

Use the [Vite deployment guide](https://blog.despia.com/vite-web-app-ios-android) to check the API address in the production build, then [publish your Claude Code app for iPhone and Android](https://blog.despia.com/publish-claude-code-web-app-ios-android).

## Is the page missing or just the data?

Open the deployed site in a browser, open the Network panel and reload. Filter for Fetch/XHR. Select the request that should populate the screen and check the request URL, status and response type. Avoid sharing cookies or authorization headers.

| What you see | Where to look first |
| --- | --- |
| The page never renders and a JavaScript file returns HTML | [Check the Vite asset path](https://blog.despia.com/vite-mobile-app-blank-screen-claude-code) |
| The interface opens and calls localhost | Check the API origin used when Vite built the site |
| The correct server returns 401 | Check whether the current session is authenticated |
| The API returns the homepage as HTML | Check whether a frontend rewrite swallowed the API route |

## What should I ask Claude Code to check?

> Read https://setup.despia.com/platform-support/claude-code first. Distinguish an HTTP error from a successful HTML response returned in place of a script. Trace the first failing request from the visible screen to the line that constructs its URL. Identify the Vite mode, the variable name and any fallback to localhost. Show only the public origin. Keep private values out of the report. Check whether a development proxy handles this route locally before proposing a change.

If your app deliberately uses a same-origin path such as `/api/catalog`, check that your production host actually routes it to the backend. A local proxy can hide a missing production route.

## Which URL did Vite put in the build?

We built a small project with Vite 8.4.6. Its `.env.production` contained a public example address.

```text
VITE_API_ORIGIN=https://api.example.com
```

The client used this code to show the destination and request the catalog. Replace the example origin with your own HTTPS API origin. The leading slash starts the path at the domain root.

```text
const endpoint = new URL('/api/catalog', import.meta.env.VITE_API_ORIGIN)
document.querySelector('p').textContent = endpoint.href
fetch(endpoint).catch(console.error)
```

We provided a paragraph for the diagnostic text and intercepted requests in local Chromium. Here’s what the browser tried to reach.

| Test | Requested origin |
| --- | --- |
| Build with VITE_API_ORIGIN set to localhost in the build process | <http://localhost:3000> |
| Build again with that override absent | <https://api.example.com> |
| Serve the original files again | <http://localhost:3000> |

The environment variable already present in the build process took precedence over the file. Vite replaces these client values during the build. Changing the environment later leaves the existing JavaScript untouched. The [Vite environment guide](https://vite.dev/guide/env-and-mode) also explains why private keys must stay out of variables exposed to the frontend.

## Show the actual response on the phone

If you’ve confirmed the origin, the next question is whether the frontend expects the same JSON shape the deployed API sends. Here’s a sample public catalog with two products nested under `data`.

```json
{
  "data": {
    "items": [
      { "id": 42, "title": "Coffee beans", "inStock": true },
      { "id": 43, "title": "Paper filters", "inStock": false }
    ]
  }
}
```

`payload.items` is undefined here. `payload.data.items` is the list. The first title is `payload.data.items[0].title`. If Claude Code replaced an unexpected response with an empty array, a contract mismatch can look exactly like an empty store.

Add this to your Vite page instead of the earlier minimal request. For a protected API, adapt your existing authenticated request code rather than exposing a server key. Use a public staging catalog for this test.

```html
<button type="button" id="load">Load catalog</button>
<p id="origin"></p>
<p id="state" role="status"></p>
<ul id="items"></ul>
<script type="module" src="/src/catalog.js"></script>
```

Create `src/catalog.js`. The code checks the response before rendering. The visible URL contains just the public origin.

```javascript
const button = document.querySelector('#load')
const state = document.querySelector('#state')
const list = document.querySelector('#items')
button.onclick = async () => {
  list.replaceChildren()
  button.disabled = true
  state.textContent = 'Loading…'
  try {
    const origin = import.meta.env.VITE_API_ORIGIN
    if (!origin) {
      state.textContent = 'Missing API origin in this build.'
      return
    }
    const endpoint = new URL('/api/catalog', origin)
    document.querySelector('#origin').textContent = endpoint.origin
    const response = await fetch(endpoint, { cache: 'no-store' })
    if (!response.ok) {
      state.textContent = 'Catalog request returned HTTP ' + response.status
      return
    }
    if (!response.headers.get('content-type')?.includes('application/json')) {
      state.textContent = 'Expected JSON. Check the route or sign-in redirect.'
      return
    }
    const payload = await response.json()
    const items = payload?.data?.items
    if (!Array.isArray(items)) {
      state.textContent = 'Missing data.items array.'
      return
    }
    for (const item of items) {
      const row = document.createElement('li')
      row.textContent = item.title + (item.inStock ? ' · In stock' : ' · Sold out')
      list.append(row)
    }
    state.textContent = items.length ? 'Catalog ready' : 'No products listed'
  } catch {
    state.textContent = 'Check origin, connectivity, browser access and JSON syntax.'
  } finally {
    button.disabled = false
  }
}
```

Expect **Coffee beans · In stock** and **Paper filters · Sold out**. Try `{"data":{"items":[]}}` next. It should show **No products listed**. Return `{"items":[]}` instead. That should trigger **Missing data.items array**. Send these two cases to Claude Code when asking it to fix the API adapter. They prevent an accidental change in nesting from being reported as a real empty catalog.

## Do I need another native build?

For a hosted app where only the web API address changed, correct the hosting provider’s build environment, rebuild the website and deploy the new output to the address your app loads. Check the actual request again. If the old address persists, check which deployment is live and whether a service worker is serving an earlier bundle.

Follow the [Despia setup for Claude Code](https://setup.despia.com/platform-support/claude-code) to test the installed app. Open it on cellular data, sign in with a test account and load a record you can identify. This last check matters because our local test measured request destinations. It didn’t verify authentication, a real backend response or a phone’s network access.
