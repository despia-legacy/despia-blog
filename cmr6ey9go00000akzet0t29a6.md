---
title: "App Splash Screen Setup (and the White Screen Fix)"
seoTitle: "App Splash Screen Setup (and the White Screen Fix)"
seoDescription: "Fix a white screen at launch in a Despia mobile app. Match the first page background, hide the V3 splash when ready and diagnose missing scripts."
datePublished: 2026-07-04T13:44:03.452Z
cuid: cmr6ey9go00000akzet0t29a6
slug: app-splash-screen-setup-and-the-white-screen-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/348c2c70-3c34-4cbc-a056-e3bd01ad60fd.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/348c2c70-3c34-4cbc-a056-e3bd01ad60fd.png
tags: webview, pwa

---

If you see a white screen when your app opens, watch what happens next. A brief flash between the logo and your first screen calls for a different fix from an app that never loads.

To isolate a slow first render, compare an initial launch with a second visit after the site has loaded. Try the same screen offline. If the splash closes and a blank page stays visible, leave an error message and a retry action in the web interface.

Set your launch artwork before you [build the iPhone and Android apps from your web project](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) with Despia.

## Which screen is white?

Fully close the app and launch it from the icon. Record the first few seconds, then watch the transition one frame at a time. The operating system controls its launch screen. The Despia splash covers startup before your website takes over.

* **The logo appears and a white frame follows it.** Check the first background painted by the website. Give the page a background before JavaScript runs.
* **The loader appears but never finishes.** Open the same deployed URL in a browser and inspect its network requests. For a site hosted under a subfolder, see the [Vite asset path test with Claude Code](https://blog.despia.com/vite-mobile-app-blank-screen-claude-code).
* **Only the installed build stays blank.** Compare the configured site with the deployed URL and follow [Despia’s empty page checks](https://setup.despia.com/roadblocks/runtime/empty-pages).

## How do I match the splash and website backgrounds?

Set your native splash background in Despia and install a new build on each platform. Give the first page the same color in its document head. Replace the example color with your own.

```html
<style>
  html, body { background-color: #2a2a2a; }
</style>
```

Check the element that covers the page as well. A full-screen loading component with a white background will hide the color on the body.

## How do I hide the Despia splash when my loader is ready?

Install a fresh Despia V3 build with the native splash enabled. In a project using NPM, install the SDK with `npm install despia-native`. Import it in your main page’s client module.

```javascript
import despia from 'despia-native'
```

Once your loader and its styles are visible, run this on your configured HTTPS page. For React, put the check in the first screen’s mount effect.

```javascript
if (despia.splashAvailable === true) {
  despia('splash://hide')
}
```

This lets the app skip the remaining minimum splash time. If the flag is absent, leave the automatic timing alone. The command can’t bring the splash back or set its duration.

## How do I test the transition?

Compare a cold launch with and without the call. Repeat on a slow connection and in both light and dark mode. If only the early handoff shows a gap, move the call until after the first usable screen renders. Despia V3 uses one native splash design for both themes.

See the [Despia splash screen reference](https://setup.despia.com/native-features/splash-screen) and [build your iOS and Android app](https://despia.com/).
