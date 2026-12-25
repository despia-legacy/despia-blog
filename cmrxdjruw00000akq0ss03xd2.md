---
title: "Turn a React Web App Into an iOS and Android App"
seoTitle: "Turn a React Web App Into an iOS and Android App"
seoDescription: "Use your existing React DOM components in a Despia mobile app. Install the SDK, call a native action on tap and test the interface after a render."
datePublished: 2026-07-23T10:34:34.590Z
cuid: cmrxdjruw00000akq0ss03xd2
slug: turn-a-react-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/8695d9f3-2fc1-4485-8188-34fd1d5141ee.png
tags: react-js, reactjs, webview, webapp, pwa

---

If you’ve already built your product with React DOM, can you put it on the App Store and Google Play without replacing your components? Despia can load your published React app in a mobile build.

## Which package do I install?

Use the NPM command `npm install despia-native` in the frontend workspace. Import the SDK at the top of the file that owns the interaction. In a server-rendered framework, keep the device action in client code.

```javascript
import despia from 'despia-native'
```

Publish the updated page and use that URL in Despia. Generate the native builds. Check the same account on your deployed website and on a phone with the signed app installed.

## Test the native connection

Put these lines inside the existing React `onClick` handler. Avoid triggering the action from render or an effect.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('lighthaptic://')
```

Test once before and once after a state update. A state change by itself should never trigger the haptic. For an example that needs an active connection across renders, see [Bluetooth in a React mobile app](https://blog.despia.com/react-web-bluetooth-gatt-reconnect).

If rendering the React component sends a second tap, move the [haptic request](https://setup.despia.com/native-features/haptic-feedback) to the event that accepted the selection. For the App Router, [check the first server render](https://blog.despia.com/nextjs-mobile-app-server-rendering). [Build the React app with Despia](https://despia.com/).
