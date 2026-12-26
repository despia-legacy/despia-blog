---
title: "Turn a Web App Into a Mobile App With JavaScript"
seoTitle: "Turn a Web App Into a Mobile App With JavaScript"
seoDescription: "Turn a web app into a mobile app using JavaScript and Despia. Load the SDK from a CDN and test a native haptic from an existing button on your phone."
datePublished: 2026-07-23T11:01:10.584Z
cuid: cmrxehzc400000akw50kuhtf8
slug: turn-a-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/4c8489eb-e69e-49b3-93dc-a63cfb3bd509.png
tags: cdn, npm, webview, webapp, pwa

---

If you already have a working website, you can test your first native interaction without moving the interface to a new framework. Start with a button you already have.

## Which URL do I use?

Publish the page on your HTTPS domain. Check that it opens outside your editor, that a new visitor can sign in and that a narrow screen can display the whole form. Set that URL in Despia and install a test build on your phone.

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

Try the button with the same HTTPS page in a browser and in an installed build. Both should keep the visible action. Compare the device response with the [haptic feedback reference](https://setup.despia.com/native-features/haptic-feedback). [Create a Despia build from your web URL](https://despia.com/).
