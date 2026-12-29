---
title: "Sign in With Apple in a Vue WebView App"
seoTitle: "Sign in With Apple in a Vue WebView App"
seoDescription: "Add Sign in with Apple to a Vue mobile app. Handle cached routes, cancellation and repeat visits without starting another sign-in on navigation."
datePublished: 2026-07-21T04:22:05.915Z
cuid: cmru5d26700000aji3lua4yfa
slug: vue-js-apple-login-native-sign-in
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dcb3562f-5b77-4163-a447-faec0c8585b1.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dcb3562f-5b77-4163-a447-faec0c8585b1.png
tags: vuejs, oauth, webview, webapp, pwa, vue-js

---

If Sign in with Apple succeeds on the first visit to your Vue login page but stops responding after navigation, check who owns the pending request.

In your [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=vue-js-apple-login-native-sign-in&utm_content=home_1) iOS build, cancel the sign-in sheet once, leave the Vue route and come back. A button that works only after a full reload points to state kept by the page or a listener it registered.

To check the Apple login sheet in an installed app, [take your Vue project through TestFlight](https://blog.despia.com/turn-a-vue-web-app-into-a-mobile-app) with Despia.

## Where does the Apple library belong in Vue?

Load Apple’s JS library once for the application. Initialize it when the library and your provider configuration are ready. Keep the button disabled until that initialization finishes. A route component can own the button without reinstalling the script every time the route becomes active.

If the component lives inside [KeepAlive](https://vuejs.org/guide/built-ins/keep-alive.html), navigating away can deactivate it without removing it. An earlier request can still complete. Keep the verified session in the application’s auth state and let the active route decide what to show.

## Diagnose the second visit

Open the sheet and cancel it. Navigate to another view and return. If the button stays disabled, check the pending flag on the cancellation path. If a successful login navigates twice, look for both a component listener and a router guard trying to redirect. Choose one owner for the navigation.

## Connect the existing Apple button

Follow the [Apple setup for the iOS build and web client](https://blog.despia.com/web-app-apple-login-native-sign-in). For the initialized Apple JS popup integration, call the following inside the existing async click handler.

```javascript
const response = await window.AppleID.auth.signIn()
```

Send the resulting credential through your provider’s verification flow. Always clear the pending state on cancellation. On Android, use the system browser return flow in the setup guide.

Check the sign-in result on a physical iPhone and in a normal browser with the same account.

See [Despia’s Apple integration options](https://setup.despia.com/native-features/oauth/apple). You can [build and test the mobile app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=vue-js-apple-login-native-sign-in&utm_content=home_2) using your published project.
