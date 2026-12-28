---
title: "Turn a Vite Web App Into an iOS and Android App"
seoTitle: "Turn a Vite Web App Into an iOS and Android App"
seoDescription: "Publish a Vite web app to the App Store and Google Play with Despia. Set the right base path, keep the API reachable and test a launch on both devices."
datePublished: 2026-12-28T15:47:18.689Z
cuid: cmy7gajpe000002nscxrhc0dy
slug: vite-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/af80f4cb-f070-442d-aeea-b0853a3a8c01.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/af80f4cb-f070-442d-aeea-b0853a3a8c01.png
tags: javascript, mobile-development, vite

---

If your web app runs with `npm run dev`, how do you get it onto a customer’s phone without keeping your laptop running? Publish your Vite app on an HTTPS host. [Despia](https://despia.com/) uses that live address to create your iOS and Android builds.

## What goes in Despia and what goes on the host?

[Open Studio](https://v3.despia.com/) and create an app. If your site is already online, paste its published URL into **Dynamic App Store Source**. For an installation at `https://example.com/client/`, keep the trailing slash. Set the app name and icon.

If you still have only the development server, [build your Vite frontend](https://vite.dev/guide/static-deploy.html) first. These commands assume the standard scripts in a client-only Vite project.

```bash
npm run build
npm run preview
```

Preview lets you inspect the production output locally. Publish the output directory, usually `dist`, to your host. If your framework uses server rendering, follow its server deployment path instead. For instance, [SvelteKit can keep form actions on the server](https://blog.despia.com/sveltekit-web-app-ios-android).

## How to deploy under a subdirectory

Imagine a dashboard hosted under `/client/`. The browser requests `/assets/app.js`, but your host serves the file under `/client/assets/`. The first page can return HTTP 200 while the user sees nothing.

Merge this [base setting](https://vite.dev/guide/build.html#public-base-path) into your existing Vite configuration and preserve your plugins.

```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  base: '/client/'
})
```

Rebuild and deploy. In the deployed page source, check that the generated module URL begins with `/client/`. For a history router, also set the router’s base and configure the host to handle direct page requests. Keep API routes outside the HTML fallback.

| Request | Expected response |
| --- | --- |
| `/client/` | Your application HTML |
| `/client/assets/…js` | JavaScript, using the real filename from the HTML |
| `/client/orders/42` | The frontend entry page for a client-rendered route |
| `/api/orders/42` | Your API response or a suitable authorization error |

A development proxy won’t run on a static host. Configure the production API and check [Vite’s environment variable rules](https://vite.dev/guide/env-and-mode.html). Treat values exposed to client code as public. Keep service credentials on the server.

## Test the Vite build through both stores

**Android**. Copy the package name under **Project → Android → Bundle ID** in Despia. Register it in Play Console and create your app. In **Publish App → Google Android**, use APK for a direct install. For Play [download the signed AAB](https://setup.despia.com/deployment/google-android/automatic), upload it to Internal testing, configure signing, roll out and share the opt-in link.

**iPhone**. [Set up your Apple bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and create the iOS entry in App Store Connect. In Despia select **Publish → iOS → Build Settings → Add Development Team**. [Upload the App Manager key file and specify its IDs](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Choose **Publish App**. Add the processed build to an internal TestFlight group and invite an eligible tester.

Open a protected route on each installation, sign in and refresh. A missing page only after refresh points to the route fallback. A screen with no orders calls for an API check. See [how to trace a blank Vite screen](https://blog.despia.com/vite-mobile-app-blank-screen-claude-code) if the page never renders.

## Submit the installed product

Capture the screens from the working app. Supply review access and complete the privacy declarations. Attach the tested iPhone build to the App Store listing and click **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

For Play complete Data safety, App access and [any account-specific testing](https://support.google.com/googleplay/android-developer/answer/14151465). Select the tested AAB from your library when you [prepare a production release](https://support.google.com/googleplay/android-developer/answer/9859348). Check Publishing overview and send the outstanding changes for review.

## Optional — add a native action to a Vite entry point

Run `npm install despia-native` in the frontend package. If your site already has a public catalog link, add a button beside it.

```html
<button id="share-catalog" hidden type="button">Share catalog</button>
```

In a vanilla Vite entry module, use the [native share sheet](https://setup.despia.com/native-features/share-dialog) and build the URL relative to the deployed base.

```javascript
import despia from 'despia-native'

const share = document.querySelector('#share-catalog')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (share && isDespia) {
  share.hidden = false
  share.onclick = () => {
    const base = new URL(import.meta.env.BASE_URL, location.origin)
    const url = new URL('catalog', base)
    despia('shareapp://message?=' + encodeURIComponent('Catalog') + '&url=' + encodeURIComponent(url.href))
  }
}
```

With the configuration above, the destination is `https://example.com/client/catalog`. Replace catalog with a public route that actually exists. Test it in a signed-out tab before sending the app to review.

Need to send the actual catalog instead of a link? [Share a PDF attachment from Vite](https://blog.despia.com/vite-mobile-app-native-share-pdf) and check the file in a mail draft. The guide also covers signed downloads for private invoices.

## Open a catalog item with a physical tag

Use the [JavaScript NFC example](https://blog.despia.com/web-app-nfc-javascript-ios-android) in your Vite client. Start with a tag containing a public item ID. Look up that ID in your catalog and show an explicit result for an unknown item. If the scan succeeds but the list is empty on a phone, [check the production API address in Vite](https://blog.despia.com/claude-code-mobile-app-vite-api-url).

[Build the iOS and Android apps from your Vite deployment](https://despia.com/).
