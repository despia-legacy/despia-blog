---
title: "How to Turn a Meta Muse Code Web App Into a Mobile App"
seoTitle: "How to Turn a Meta Muse Code Web App Into a Mobile App"
seoDescription: "Turn a Meta Muse Code web app into an iOS and Android app with Despia. Check your production build, connect the right URL and test a native feature."
datePublished: 2026-12-28T05:00:00.000Z
cuid: cmy6t6xaz000002mnev1h6i80
slug: meta-muse-code-web-app-to-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6b9b94b6-5f76-4639-abec-162795d2882c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6b9b94b6-5f76-4639-abec-162795d2882c.png
tags: javascript, mobile-development, meta

---

If you’ve built a web app with Meta’s Muse Code, how do you put it on the App Store and Google Play? You can keep the web project you already have. Deploy it to an HTTPS address you control, connect that address to [Despia](https://despia.com/) and build the iOS and Android versions there.

First, check which Muse product you used. [Muse Code](https://dev.meta.ai/docs/muse-code) works in a project directory. [Muse Spaces](https://www.meta.com/help/superintelligence/2074655449783957/) creates personal mini-apps inside Muse. This guide assumes you have the web project and can deploy it independently. A link to a Space alone won’t establish that.

## Find the app inside your repository

Open a terminal in the project folder. If you’ve installed Muse Code, check the version and start a session.

```bash
muse --version
muse
```

Ask for a read-only inventory before changing the project.

> Find the web package and identify its package manager, build script, output folder and any routes that need a running server. Explain what I can deploy as static files and what must stay on the server. Point to the files supporting your answer. Leave the project unchanged.

In an NPM project you can check the scripts yourself.

```bash
npm pkg get scripts
```

If that output only shows workspace tasks, run the same command inside the web package. Look for the script that produces the release build. A development preview on your laptop won’t be reachable by customers after you close it.

## Test the address you’ll put in Despia

Deploy the release through your existing host. Open the production URL on a phone that isn’t signed in to your developer account. Sign in as a test customer, open a record and reload its address directly.

If the homepage works but the record returns a 404, fix that route before building. If the interface loads without data, [check which API address the frontend received](https://blog.despia.com/claude-code-mobile-app-vite-api-url). A working homepage can hide both problems.

Create a Despia project, enter that production address and configure your icons and app identifiers. For an existing listing, match the current identifiers and confirm the signing arrangement before uploading anything.

## Build a tappable list in the web project

Here’s a concrete first feature for the installed app. A customer can select a pickup location, see the address and feel a light tap when the selection changes. The browser and both installed apps use the same list. Only the installed app sends the [native haptic command](https://setup.despia.com/native-features/haptic-feedback).

This example uses a Vite project with plain JavaScript. Keep your existing framework if you already have one. In the package containing the browser code, install the SDK with NPM.

```bash
npm install despia-native
```

Create `src/locations.json`. These are example records you control. Despia doesn’t supply the locations.

```json
{
  "locations": [
    { "id": "east", "name": "East Market", "address": "12 Green St" },
    { "id": "west", "name": "West Pier", "address": "8 Dock St" }
  ]
}
```

`data.locations` returns the list. `data.locations[0].name` reads “East Market”. If the customer chooses West Pier, look up `west` by ID. Position `1` could refer to another branch after a sort.

In a plain Vite project, add this markup to `index.html`. Use one module script for this example. If you already have a browser entry point, import the module there instead of loading it twice.

```html
<main>
  <h1>Choose a pickup location</h1>
  <ul id="locations"></ul>
  <p id="selection" role="status">No location selected</p>
</main>
<script type="module" src="/src/pickup.js"></script>
<style>
  #locations { padding: 0; list-style: none; }
  #locations button { width: 100%; padding: 16px; margin-bottom: 8px;
    background: white; color: #172033; border: 2px solid #ccd2df;
    border-radius: 14px; text-align: left; font: inherit; }
  #locations button[aria-pressed="true"] { border-color: #512da8;
    background: #f2edff; }
</style>
```

Create `src/pickup.js` next to the JSON file.

```javascript
import despia from 'despia-native'
import data from './locations.json'

const list = document.querySelector('#locations')
const status = document.querySelector('#selection')
const native = navigator.userAgent.toLowerCase().includes('despia')
let selectedId = null

if (!data.locations.length) status.textContent = 'No pickup locations available'

for (const place of data.locations) {
  const row = document.createElement('li')
  const button = document.createElement('button')
  button.type = 'button'
  button.textContent = place.name
  button.setAttribute('aria-pressed', 'false')
  button.addEventListener('click', () => {
    if (selectedId === place.id) return
    selectedId = place.id
    for (const item of list.querySelectorAll('button')) {
      item.setAttribute('aria-pressed', String(item === button))
    }
    status.textContent = place.name + ' · ' + place.address
    if (native) despia('lighthaptic://')
  })
  row.append(button)
  list.append(row)
}
```

Tap West Pier. You should see one highlighted row and **West Pier · 8 Dock St** underneath. The click handler already has the record in `place`, so it can read `place.address` directly. A second tap on the same row exits before the native call. The command doesn’t provide the selected ID or confirm a booking. Your application owns both decisions.

## Take the example into your production build

If your scripts include `"build": "vite build"`, run `npm run build` and deploy the resulting output through your host. For a project that renders pages on a server, deploy the server with its routes and environment configuration. Uploading only the client assets can leave the list visible while checkout fails.

Ask Muse Code to adapt the example to your existing screen.

> Locate the pickup selector and show me where a selection is accepted. Keep the existing API request, accessible labels and error handling. Send one light haptic in Despia after a changed selection is accepted. Show me the diff and point out what happens on a rejected change, initial load and repeat tap.

If customers need the choice after a restart, save the stable ID with the order. When the order loads, find the record with `data.locations.find(place => place.id === order.pickupId)`. If it’s missing, ask for a new selection. Silently selecting the first row could send the order to the wrong branch.

## What do I submit to each store?

Use [Despia’s iOS workflow](https://setup.despia.com/deployment/apple-ios/automatic) to prepare the Apple build and test in TestFlight. For [Google Play](https://setup.despia.com/deployment/google-android/automatic), generate the signed Android App Bundle and install through a test track.

Repeat the login and record checks in both installed apps. Confirm the selection still works if the phone doesn’t provide tactile feedback. Store review considers the complete experience. One native interaction alone won’t establish that the app is ready.