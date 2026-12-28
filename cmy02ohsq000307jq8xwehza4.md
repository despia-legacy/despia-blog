---
title: "How to Add Deep Links to Your Lovable Mobile App on iOS and Android"
seoTitle: "How to Set Up Lovable Deep Links on iOS and Android"
seoDescription: "Set up Lovable deep links with Despia. Configure iOS Universal Links and Android App Links so your website URLs open the right screen in your mobile app."
datePublished: 2026-12-23T11:51:51.560Z
cuid: cmy02ohsq000307jq8xwehza4
slug: lovable-deep-links
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7dbcaae6-4adb-42ab-a603-4e9b0aa29f22.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7dbcaae6-4adb-42ab-a603-4e9b0aa29f22.png
tags: ios, android, ios-app-development, deep-linking, lovable

---

If you’ve turned your Lovable website into a mobile app, you probably want the links you already share to open the app when someone has it installed. And if they don’t have it installed, you want the very same link to open your website.

You can do that with your existing HTTPS URLs. Apple calls them Universal Links and Google calls them App Links. Here’s how to connect both to your Lovable project with Despia.

Set up the identifiers in the [Lovable publishing guide for iPhone and Android](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) before associating your domain.

## Why does my Lovable link still open in the browser?

Before your JavaScript can do anything, the phone has to know that your app is allowed to open links for that domain. The signed mobile app declares the domain, and a file on your website identifies the app. Both sides have to match.

Start with your production hostname. If the installed app loads `https://app.example.com`, set up the association on `app.example.com`. Publishing the file on `www.example.com` won’t verify that first host.

## Step 1. Set up iOS Universal Links

In Despia, configure your production host for incoming links. Use the associated domain on the signed iOS app and publish the Apple App Site Association file at the following location on your web host.

```text
https://app.example.com/.well-known/apple-app-site-association
```

Replace the sample host with your own. The file has no extension. Use the [iOS association template](https://setup.despia.com/native-features/deeplinking#ios-configuration) with your Apple Team ID and the bundle ID of the installed app. Limit the matching paths to the pages you actually want the app to open.

## Step 2. Set up Android App Links

Android looks for a different file on the same host.

```text
https://app.example.com/.well-known/assetlinks.json
```

Use the [Android configuration example](https://setup.despia.com/native-features/deeplinking#android-configuration). Enter your Android package name and the SHA-256 fingerprint of the certificate that signs the app on the phone. For builds distributed through Play App Signing, check the app signing certificate in Play Console.

Open both URLs yourself after publishing. Each should serve JSON over HTTPS without a redirect. If you see your Lovable homepage instead, the host is returning the web app for a path that needs to serve a file.

## Step 3. Open the right page inside Lovable

Build and install the apps after configuring their domains. If the link now opens the app but always lands on the home screen, the next thing to check is routing.

If the default navigation already opens the right page, leave `window.onUniversalLink` unset. Registering your own handler takes over routing. That matters when a Lovable project has a callback that only logs the path. It can receive the link and still leave the user at home.

Here is a sample in the [documented callback format](https://setup.despia.com/native-features/deeplinking).

```json
{
  "href": "https://app.example.com/places/42?tab=map&tag=cafe&tag=park#photos",
  "path": "/places/42",
  "query": { "tab": "map", "tag": ["cafe", "park"] },
  "fragment": "photos"
}
```

`link.path` only contains `/places/42`. It cannot tell you which domain sent the link. `link.query.tag[1]` is `park` in this example because the key appears twice. `link.fragment` excludes the hash. Use `link.href` to preserve the original address, including repeated keys.

## Route a public place link in a Lovable React app

If the project already uses a React Router data router with `createBrowserRouter`, put this after creating the `router` instance in the client entry file, before rendering the app. Replace the hostname and permitted route with yours. Keep your existing route definitions.

```js
window.onUniversalLink = link => {
  let url
  try { url = new URL(link.href) } catch { return }
  if (url.origin !== 'https://app.example.com') return
  if (!/^\/places\/[0-9]+$/.test(url.pathname)) return
  router.navigate(url.pathname + url.search + url.hash)
}
```

In your existing place view, render the tags from the address. This version uses `react-router-dom`.

```jsx
import { useSearchParams } from 'react-router-dom'

export default function PlaceTags() {
  const [params] = useSearchParams()
  const tags = params.getAll('tag')
  return <ul>{tags.map((tag, index) => (
    <li key={index}>{tag}</li>
  ))}</ul>
}
```

The screen should list cafe and park in order. Try a single tag as well. `getAll` still returns an array. Test an unsupported path and confirm it does not navigate. Because the custom callback owns routing, include every legitimate destination you support. Keep private records behind your usual sign-in and server checks.

If your project uses a different router, give Lovable this prompt.

```plaintext
Use the documented Despia window.onUniversalLink callback.
Register it once at startup. Accept only our production
origin and supported routes. Preserve the query and fragment.
If sign-in is required, remember the validated internal route
and open it after sign-in and the normal access checks.
```

If you use Despia Local Server and want automatic navigation, leave the custom handler unset. Despia can then open the corresponding local path without sending the user back to the remote website.

## How to test a deep link before release

Send yourself a link in Messages. Try it with the app closed, then try a different path with the app already open. Sign out and check that you return to the intended page after signing in. Finally, try the link on a phone without the app and verify the website works on its own.

If a browser shows a successful request, inspect the response body. A hosting fallback can return the Lovable homepage with a 200 status instead of either association file. Use the [six local delivery checks](https://blog.despia.com/universal-links-android-app-links-hosting-migration) to distinguish a redirect, an HTML response and valid JSON.

## Why does only one domain work?

Compare the exact host in the shared URL with the host serving your association files. A working link on the main domain doesn’t establish that a second subdomain is configured. If this started after a hosting change, use the [Lovable migration checklist](https://blog.despia.com/move-off-lovable) to separate the app’s start URL from the domain used for incoming links.

## Connect your Lovable domain

[See the full deep link setup](https://setup.despia.com/native-features/deeplinking) or [build your Lovable mobile app with Despia](https://despia.com/).