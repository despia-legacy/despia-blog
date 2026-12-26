---
title: "Claude Code Mobile App Loads but Shows No Data in Vite"
seoTitle: "Claude Code Mobile App Loads but Shows No Data in Vite"
seoDescription: "Fix a Claude Code mobile app that loads but shows no data. Check which API URL Vite shipped, rebuild the web app and verify the result inside Despia."
datePublished: 2026-12-26T17:37:29.959Z
cuid: cmy4pcjn5000002msh7ls057y
slug: claude-code-mobile-app-vite-api-url
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f6bf475d-868d-4925-8277-0d0d522c64c1.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f6bf475d-868d-4925-8277-0d0d522c64c1.png
tags: javascript, vite, claude-code

---

If you’ve built a web app with Claude Code and the first screen opens on your phone but the list never loads, check where the app is asking for data. Your laptop can reach a development server at `localhost`. On a physical phone that address normally points back to the phone itself.

You can keep your Vite frontend and your existing backend when you [turn the project into an iOS and Android app with Despia](https://despia.com/). Both addresses need to work away from your development machine.

## Is the page missing or just the data?

Open the deployed site in a browser, open the Network panel and reload. Filter for Fetch/XHR. Select the request that should populate the screen and check the request URL, status and response type. Avoid sharing cookies or authorization headers.

| What you see | Where to look first |
| --- | --- |
| The page never renders and a JavaScript file returns HTML | [Check the Vite asset path](https://blog.despia.com/vite-mobile-app-blank-screen-claude-code) |
| The interface opens and calls localhost | Check the API origin used when Vite built the site |
| The correct server returns 401 | Check whether the current session is authenticated |
| The API returns the homepage as HTML | Check whether a frontend rewrite swallowed the API route |

## What should I ask Claude Code to check?

> Trace the first failing request from the visible screen to the line that constructs its URL. Identify the Vite mode, the variable name and any fallback to localhost. Show only the public origin. Keep private values out of the report. Check whether a development proxy handles this route locally before proposing a change.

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
| Build with VITE_API_ORIGIN set to localhost in the build process | http://localhost:3000 |
| Build again with that override absent | https://api.example.com |
| Serve the original files again | http://localhost:3000 |

The environment variable already present in the build process took precedence over the file. Vite replaces these client values during the build. Changing the environment later leaves the existing JavaScript untouched. The [Vite environment guide](https://vite.dev/guide/env-and-mode) also explains why private keys must stay out of variables exposed to the frontend.

## Do I need another native build?

For a hosted app where only the web API address changed, correct the hosting provider’s build environment, rebuild the website and deploy the new output to the address your app loads. Check the actual request again. If the old address persists, check which deployment is live and whether a service worker is serving an earlier bundle.

Follow the [Despia setup for Claude Code](https://setup.despia.com/platform-support/claude-code) to test the installed app. Open it on cellular data, sign in with a test account and load a record you can identify. This last check matters because our local test measured request destinations. It didn’t verify authentication, a real backend response or a phone’s network access.
