---
title: "How to Turn a Meta Muse Code Web App Into a Mobile App"
seoTitle: "How to Turn a Meta Muse Code Web App Into a Mobile App"
seoDescription: "Turn a Meta Muse Code web app into a mobile app with Despia. Install it on iPhone and Android, then remember a pickup location with Storage Vault."
datePublished: 2026-12-28T05:00:00.000Z
cuid: cmy6t6xaz000002mnev1h6i80
slug: meta-muse-code-web-app-to-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2dec7f2b-df4f-4545-96cd-0e06129820c8.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2dec7f2b-df4f-4545-96cd-0e06129820c8.png
tags: javascript, mobile-development, meta

---

If you built your web app with [Meta Muse Code](https://dev.meta.ai/docs/muse-code), how do you get it onto the App Store and Google Play without building your screens a second time? [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=meta-muse-code-web-app-to-ios-android&utm_content=home_1) can load your hosted app inside an iOS and Android app. Your customers can sign in with their existing accounts.

## Connect the web app you built with Muse Code

[Create a Despia project](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=meta-muse-code-web-app-to-ios-android&utm_content=studio_1) and paste your app’s published HTTPS address into **Dynamic App Store Source**. For a pickup app, that might be `https://example.com/order`. Start at the page where customers choose a location so they can place an order as soon as they open the app.

If you’ve only run the app locally, give Muse Code this prompt first.

> Read <https://setup.despia.com/introduction>. Help me publish this web app on my host. Find the customer entry page and show me how to make its HTTPS address open directly on a phone, including after sign-in. Keep my existing backend and accounts.

Add your app name and icon in Despia. Set a unique Android package name and an iOS bundle ID for your app. You can install your first build before adding any SDK code.

## Open your first mobile order on a phone

**Android**. In **Publish App → Google Android**, select **APK**, start the build and download it to your test phone. Install it and open the app from its icon. Follow [Android build setup](https://setup.despia.com/deployment/google-android/automatic) for signing.

**iPhone**. [Register the bundle ID and create the matching App Store Connect record](https://setup.despia.com/deployment/apple-ios/automatic). In Despia, open **Publish → iOS → Build Settings → Add Development Team**. Connect your Apple team and publish the iOS build. Once Apple processes it, add it to an internal TestFlight group. Invite an eligible tester and install through TestFlight.

Try selecting a pickup location and placing a test order. Open the same account on your website to check that the order arrived.

## List your Muse Code app on the App Store and Google Play

Use screenshots of the pickup flow. Give reviewers a test account, a sample location and a way to try checkout without placing a real order. If you want to remember a customer’s pickup location, try the example below before your final test.

**App Store**. Select your tested build in App Store Connect, finish the listing and privacy details, then choose **Add for Review** followed by [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

**Google Play**. Build a signed Android App Bundle (AAB) in Despia. Upload it to Play Console and test it through Google Play. Complete the store listing, Data safety form and any [required closed testing](https://support.google.com/googleplay/android-developer/answer/14151465). Once you have production access, [prepare the production release](https://support.google.com/googleplay/android-developer/answer/9859348) and send the changes for review.

[Build your Muse Code app in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=meta-muse-code-web-app-to-ios-android&utm_content=home_2).

## Optional before submission — remember a customer’s preferred pickup branch

Here’s a concrete first feature for the installed app. A customer can select a pickup location, see the address and save a favorite branch for their next visit. The browser and both installed apps use the same list. Only the installed app sends the [native haptic command](https://setup.despia.com/native-features/haptic-feedback).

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
  <button type="button" id="favorite" hidden>Remember this branch</button>
  <p id="suggestion" role="status"></p>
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

if (native) {
  const favorite = document.querySelector('#favorite')
  const suggestion = document.querySelector('#suggestion')
  favorite.hidden = false
  favorite.disabled = true
  try {
    const saved = await despia('readvault://?key=pickupBranch', ['pickupBranch'])
    const place = data.locations.find(item => item.id === saved?.pickupBranch)
    if (place) suggestion.textContent = 'Last favorite: ' + place.name
  } catch {
    suggestion.textContent = 'Choose a branch to save a favorite.'
  } finally {
    favorite.disabled = false
  }
  favorite.onclick = () => {
    const place = data.locations.find(item => item.id === selectedId)
    if (!place) {
      suggestion.textContent = 'Choose a branch first.'
      return
    }
    despia('setvault://?key=pickupBranch&value=' +
      encodeURIComponent(place.id) + '&locked=false')
    suggestion.textContent = 'Favorite selected: ' + place.name
  }
}
```

Tap West Pier. You should see one highlighted row and **West Pier · 8 Dock St** underneath. The click handler already has the record in `place`, so it can read `place.address` directly. A second tap on the same row exits before the native call. The command doesn’t provide the selected ID or confirm a booking. Your application owns both decisions.

## How does the app remember West Pier?

[Storage Vault](https://setup.despia.com/native-features/storage-vault) stores the branch ID. On iOS it uses iCloud Key Value Store. Android uses Key/Value Backup. The example assumes a device preference that can be visible to someone else using that device. Treat it as a suggestion. Keep private addresses and order details out of this key.

The example uses top-level await in a browser module. If your build target doesn’t support it, move the vault read into the existing asynchronous page initialization. The ordinary pickup list stays available while the app looks up the preference.

Choose West Pier, tap **Remember this branch** and reopen the installed app. The write command alone doesn’t confirm persistence. Check whether the branch name returns after the read. Remove that branch from the test catalog and open the page again. You should get the remaining choices without a stale favorite or an automatic order.

## Take the example into your production build

If your scripts include `"build": "vite build"`, run `npm run build` and deploy the resulting output through your host. For a project that renders pages on a server, deploy the server with its routes and environment configuration. Uploading only the client assets can leave the list visible while checkout fails.

Ask Muse Code to adapt the example to your existing screen.

Optionally connect [Despia Docs](https://setup.despia.com/mcp-server) as a remote MCP server at `https://setup.despia.com/mcp` in [Muse Code’s extension settings](https://dev.meta.ai/docs/muse-code/extending). The links below also work without MCP.

> Read <https://setup.despia.com/native-features/storage-vault> and <https://setup.despia.com/native-features/haptic-feedback>. Save only a public branch ID when the customer chooses Remember. Restore it as a suggestion on the next visit. Locate the pickup selector and show me where a selection is accepted. Keep the existing API request, accessible labels and error handling. Send one light haptic in Despia after a changed selection is accepted. Show me the diff and point out what happens on a rejected change, initial load and repeat tap.

If customers need the choice after a restart, save the stable ID with the order. When the order loads, find the record with `data.locations.find(place => place.id === order.pickupId)`. If it’s missing, ask for a new selection. Silently selecting the first row could send the order to the wrong branch.

## What can you add to the pickup screen?

Let customers [set a short reminder on their phone](https://blog.despia.com/muse-code-local-reminders-without-server) while they wait. If staff scan a collection code, [make the QR ticket easier to scan](https://blog.despia.com/muse-code-qr-ticket-screen-brightness) and check that brightness returns to normal when the customer leaves the screen.

For the order history, [open a PDF receipt inside the app](https://blog.despia.com/muse-code-open-native-pdf-preview). Try returning from the receipt and check that the same order is still selected.

Before asking Muse Code to change your integration, [connect the Despia documentation server](https://blog.despia.com/meta-muse-code-despia-mcp-settings). Ask it to show which native settings the feature needs before it edits your page.

If you’re implementing the price display in Muse Code, [match the localized store price to the selected product](https://blog.despia.com/muse-code-revenuecat-localized-prices) before enabling the purchase button.