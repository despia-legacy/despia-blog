---
title: "Keep a QR Code Bright in an iOS or Android WebView App"
seoTitle: "Keep a QR Code Bright in an iOS or Android WebView App"
seoDescription: "Keep a QR code bright in a mobile WebView app with Despia. Choose between maximum brightness and preventing dimming, then restore normal screen behavior."
datePublished: 2026-12-26T19:23:33.722Z
cuid: cmy4t4xy9000202p3ahkr9kc2
slug: webview-mobile-app-qr-code-screen-brightness
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/429e2b15-d113-49aa-9ed9-fb53e182e029.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/429e2b15-d113-49aa-9ed9-fb53e182e029.png
tags: javascript, ios, android

---

If a QR code looks sharp on your website but people keep turning up their phone’s brightness at the scanner, you can handle the display change in your mobile app. A white background changes the page color. Despia’s [screen brightness commands](https://setup.despia.com/native-features/screen-brightness) let you control how the phone behaves while that screen is visible.

This feature is for showing a code to another scanner. Reading a barcode through the camera is a separate task.

## Which mode should I choose?

| Screen | Mode | Effect |
| --- | --- | --- |
| A pass held under a reader | on | Maximum brightness and no automatic dimming or lock |
| A longer display session | auto | Normal brightness management with automatic dimming and lock suppressed |
| The rest of the app | off | Return control to the operating system |

Run `npm install despia-native` in your NPM project and add the import to the client module that controls the code screen.

```javascript
import despia from 'despia-native'
```

When the code becomes visible, use this direct call.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('scanningmode://on')
```

For the longer session, replace `on` with `auto`. To finish, use the same environment check in the screen’s exit handler.

```javascript
if (isDespia) despia('scanningmode://off')
```

Keep `isDespia` accessible to both handlers. In a framework, put the exit call in the screen’s cleanup path as well as handling any case where a modal hides without unmounting.

## Why does the rest of my app stay bright?

A close button covers one way out. A swipe, back navigation or automatic redirect can skip that button. Check each route out of the screen.

In a simulated bridge we captured the commands for a complete visit and for one with the exit step omitted. The complete visit ended with `off`. The incomplete visit left `on` as the last command. That check catches a missing instruction without measuring screen brightness.

[Build the app in Despia](https://despia.com/) and start the device at a comfortable midrange brightness. Open the code, scan it, return using the phone’s back gesture and inspect the next page. Repeat with a cancelled presentation. Keep the bright interval as short as the task allows.
