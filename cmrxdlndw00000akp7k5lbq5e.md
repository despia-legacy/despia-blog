---
title: "Turn a Vue Web App Into an iOS and Android App"
seoTitle: "Turn a Vue Web App Into an iOS and Android App"
seoDescription: "Turn a Vue web app into an iOS and Android app with Despia. Check nested routes, install the NPM package and call a native feature from a Vue button."
datePublished: 2026-07-23T10:36:02.099Z
cuid: cmrxdlndw00000akp7k5lbq5e
slug: turn-a-vue-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/c5f852f8-1153-47f9-b3fb-d95cbd7bbd02.png
tags: vuejs, webview, vue, webapp, pwa, vue3

---

A Vue project can keep its components and router when you turn it into a mobile app with Despia. The first decision is where the browser code lives.

## Start with the production route

Publish the Vue app, connect its HTTPS URL to Despia and generate a mobile build. Open a nested route directly in a new browser tab. If your host returns a 404 there, resolve the hosting fallback before debugging the installed app.

## Where does the SDK go?

Run `npm install despia-native` in the Vue frontend package. Import the SDK in the component script that owns the button.

```javascript
import despia from 'despia-native'
```

## Test the native connection

Use the existing `@click` action. Keep browser-only setup in the mounted lifecycle if the app also renders on a server.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('lighthaptic://')
```

If your page uses [KeepAlive](https://vuejs.org/guide/built-ins/keep-alive.html), navigate away and return before testing again. Check that one tap still produces one request. For actions that return a result, the [Vue NFC example](https://blog.despia.com/vue-js-nfc-mobile-app) shows how to decide which view should receive the callback.

Reopen the Vue route after a selection. If feedback repeats when the cached component becomes active, trace the event that sent the command. Check the [haptic patterns](https://setup.despia.com/native-features/haptic-feedback) and [test your Vue project in Despia](https://despia.com/).
