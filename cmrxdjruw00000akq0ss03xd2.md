---
title: "Turn a React Web App Into an iOS and Android App"
seoTitle: "Turn a React Web App Into an iOS and Android App"
seoDescription: "Use your existing React DOM components in a Despia mobile app. Install the SDK, call a native action on tap and test the interface after a render."
datePublished: 2026-07-23T10:34:34.590Z
cuid: cmrxdjruw00000akq0ss03xd2
slug: turn-a-react-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e22d7c34-4639-4ddd-84b8-b777b6e588c6.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e22d7c34-4639-4ddd-84b8-b777b6e588c6.png
tags: react-js, reactjs, webview, webapp, pwa

---

Can you publish a React web app on the App Store and Google Play without rewriting it in React Native? Yes. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-react-web-app-into-a-mobile-app&utm_content=home_1) uses your deployed React app, so you can keep your components, router and API. You can install a build on your phone before adding any SDK calls.

## Connect React to Despia

[Create an app in Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-react-web-app-into-a-mobile-app&utm_content=studio_1). Paste your production HTTPS address into **Dynamic App Store Source**. If React Router sends customers to `/account` after login, try opening that URL directly on a phone. A fresh launch can be the first request your host gets for that path.

For example, suppose tapping Orders works but opening `https://example.com/orders` returns a 404. With a client-rendered single-page app, configure your host to serve the React entry page on that route. Exclude API requests and real files. For [Next.js](https://blog.despia.com/nextjs-mobile-app-server-rendering), leave the server responsible for rendering its routes.

Add your app name and artwork. Choose the iOS bundle ID and Android package name. These are mobile identifiers. You won’t need to rename the package in package.json.

## Publish the Android app from your React deployment

1. Copy the package name from **Project → Android → Bundle ID**. Register it in Play Console and create the app listing.
2. Under **Publish App → Google Android** in Despia, select [AAB for Google Play](https://setup.despia.com/deployment/google-android/automatic). Download the signed bundle. If you’re testing without Play, build an APK for direct installation instead.
3. In Play Console choose **Testing → Internal testing** and create a release. Upload the AAB, complete signing, select testers and roll it out. Install via the opt-in link.
4. Sign in, open an order and press Android Back. Verify you can return to the orders list and that the last row clears the bottom navigation. Finish the listing, Data safety and App access. After [required testing](https://support.google.com/googleplay/android-developer/answer/14151465), [prepare the production release](https://support.google.com/googleplay/android-developer/answer/9859348) with the tested bundle and send changes for review.

## Submit the iPhone app to Apple

[Register the IDs for your app](https://setup.despia.com/deployment/apple-ios/automatic) in your Apple Developer account. Create the App Store Connect record with the main bundle ID. In Despia select **Publish → iOS → Build Settings → Add Development Team**. Use an [App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) and enter the .p8 file, Key ID and Issuer ID there. Never put that file in your React assets.

Select **Publish App** for iOS. In App Store Connect, wait for processing, assign the build to a TestFlight internal group and invite an eligible tester. Install it and try the same order flow. Open the keyboard and check you can still tap the confirmation button.

Attach the tested build to the iOS listing, supply screenshots and privacy details and give reviewers a working account with a sample order. Choose **Add for Review** and then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

## Optional — make a selection feel native in React

To include haptics in the first submission, add and test this before you send the app to review. Run `npm install despia-native` in your React frontend. Add this import to the component that owns the button.

```javascript
import despia from 'despia-native'
```

## Test the native connection

Put these lines inside the existing React `onClick` handler. Avoid triggering the action from render or an effect.

```javascript
const isNativeApp = navigator.userAgent.toLowerCase().includes('despia')
if (isNativeApp) despia('lighthaptic://')
```

Test once before and once after a state update. A state change by itself should never trigger the haptic. For an example that needs an active connection across renders, see [Bluetooth in a React mobile app](https://blog.despia.com/react-web-bluetooth-gatt-reconnect).

If a physical tap seems to trigger two responses, count the commands before changing the SDK. Our [Playwright test for React mobile apps](https://blog.despia.com/react-mobile-app-haptics-cursor-codex) counts success feedback on Save. To test this selection example, change the command filter and expected result to `lighthaptic://` and use your selection button’s accessible labels.

If rendering the React component sends a second tap, move the [haptic request](https://setup.despia.com/native-features/haptic-feedback) to the event that accepted the selection. For the App Router, [check the first server render](https://blog.despia.com/nextjs-mobile-app-server-rendering). [Build the React app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-react-web-app-into-a-mobile-app&utm_content=home_2).

## Can you tap the last control on a phone?

Open your longest screen in the installed build. Scroll to the last control and try its lower edge. If a fixed navigation bar blocks it, use the [WebView safe area test for Cursor or Codex](https://blog.despia.com/webview-safe-area-bottom-bar-cursor-codex) to compare the rendered bar height with the space your React layout leaves below the content.

If the button disappears only when a customer starts typing, [fix Android WebView keyboard overlap in React](https://blog.despia.com/android-webview-keyboard-overlap-react). The guide shows when to let Android resize checkout, when to move a fixed footer and how to check for a double offset.

Try changing the system appearance while that screen stays open. If a header loses contrast, [check the status bar colors and theme CSS](https://blog.despia.com/react-mobile-app-dark-mode-status-bar). Then put the app in the background and return. If the layout looks right but its data is stale, [connect the foreground callback to your React refresh logic](https://blog.despia.com/react-mobile-app-refresh-foreground).

## What happens when a customer returns to your React app?

A useful test starts on another phone. [Send a push notification with OneSignal](https://blog.despia.com/react-push-notifications-with-onesignal-native), then refresh the affected React view when the app resumes. Check that the new data appears once and that an unfinished form stays intact.

If the screen sells a digital upgrade, [add native purchases to React](https://blog.despia.com/how-to-get-react-in-app-purchases-approved) and test access after reopening the app. For a physical check-in instead, [connect a React button to the NFC reader](https://blog.despia.com/react-web-app-nfc).
