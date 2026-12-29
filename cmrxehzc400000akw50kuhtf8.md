---
title: "Turn a Web App Into a Mobile App With JavaScript"
seoTitle: "Turn a Web App Into a Mobile App With JavaScript"
seoDescription: "Turn a web app into a mobile app using JavaScript and Despia. Load the SDK from a CDN and test a native haptic from an existing button on your phone."
datePublished: 2026-07-23T11:01:10.584Z
cuid: cmrxehzc400000akw50kuhtf8
slug: turn-a-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f5e6d235-f801-4b71-9a7e-12e1caf9e163.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f5e6d235-f801-4b71-9a7e-12e1caf9e163.png
tags: cdn, npm, webview, webapp, pwa

---

Can you take a plain HTML, CSS and JavaScript web app to the App Store and Google Play without moving to React? Yes. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-web-app-into-a-mobile-app&utm_content=home_1) loads the site you already host. You can use a browser module for native actions later, even if your project has no build command.

## Start with the page your customers use

Publish your files on an HTTPS host. [Create a project in Despia](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-web-app-into-a-mobile-app&utm_content=studio_1). Paste the published URL into **Dynamic App Store Source**. If `index.html` is a brochure and `planner.html` holds the interactive planner, use `https://example.com/planner.html`.

Try entering a task, saving it and opening it again. If the planner relies on browser storage, don’t promise users that installing the app will import their browser’s saved tasks. For cross-device access, connect saved records to the customer account on your server.

Choose the name under the icon, upload artwork and set the iOS bundle ID and Android package name. Keep the HTML on your host.

## Try a direct Android install

In **Publish App → Google Android**, [build an APK](https://setup.despia.com/deployment/google-android/automatic). Download it to your own phone and install it. Add a task and reopen the app. Confirm your scripts load, the Save button works and the task survives the restart.

## Send the app to Google Play

Copy the Android Bundle ID from the Despia project and register it as the package name in Play Console. Create the listing. Return to Despia and choose **AAB** for the store build. Upload the signed Android App Bundle to **Internal testing**, configure signing, add testers and roll out the test. Have someone install through the Play opt-in link.

Complete the listing, Data safety, access details and any [testing required for production](https://support.google.com/googleplay/android-developer/answer/14151465). Use the tested bundle in a [production release](https://support.google.com/googleplay/android-developer/answer/9859348). Check Publishing overview for changes waiting to be sent for review.

## Get the same HTML app onto the App Store

1. [Set up the Apple identifiers](https://setup.despia.com/deployment/apple-ios/automatic). Choose your main bundle ID when creating the iOS app in App Store Connect.
2. In Despia go to **Publish → iOS → Build Settings → Add Development Team**. Supply the [App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials), Key ID and Issuer ID. Keep the .p8 file outside your web directory.
3. Publish the iOS build. Once processed, assign it to an internal TestFlight group. Invite an eligible tester to try the planner on an iPhone.
4. In App Store Connect add screenshots, privacy details, your tested build and instructions for creating and saving a task. Click **Add for Review** followed by [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

## Optional — add a native interaction without NPM

You can include this in your launch by testing it before review.

## Load the SDK from a CDN

For plain HTML, add the import at the top of a script with `type="module"`. Keep the existing button listener in the same module so it can see the import. [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) have their own scope.

```javascript
import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
```

For file uploads, check the markup before writing a command. A single field that accepts both photos and PDFs can open a different picker from an image-only field. [Compare the native file picker examples](https://blog.despia.com/webview-mobile-app-file-picker-accept) if the upload sheet surprises you.

## Test the native connection

Inside the button’s click handler, try a light haptic on a compatible device.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('lighthaptic://')
```

An ordinary browser should keep its normal behavior. If the installed app gives no feedback, check the phone’s haptic settings and the loaded deployment before assuming the package failed. For a visible device workflow, [read an NFC tag](https://blog.despia.com/web-app-nfc-javascript-ios-android) on supported hardware.

Try the button with the same HTTPS page in a browser and in an installed build. Both should keep the visible action. Compare the device response with the [haptic feedback reference](https://setup.despia.com/native-features/haptic-feedback). [Create a Despia build from your web URL](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-web-app-into-a-mobile-app&utm_content=home_2).

For a page that needs a result back from the phone, [request an age signal from plain HTML](https://blog.despia.com/html-web-app-despia-age-assurance-cdn). Try declining the request. Check that the page leaves the result unknown instead of displaying a guessed age. If you put that button in a fixed footer, [check the spacing around the home indicator](https://blog.despia.com/making-your-despia-app-feel-super-native-with-css) on a small screen.
