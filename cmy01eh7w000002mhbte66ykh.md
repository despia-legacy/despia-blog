---
title: "How to Add Native Bluetooth to a WebView Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a WebView Mobile App with Despia"
seoDescription: "Get native Bluetooth in a WebView mobile app with Despia. Access BLE devices on iOS and Android from HTML and JavaScript using navigator.bluetooth."
datePublished: 2026-12-23T11:16:04.625Z
cuid: cmy01eh7w000002mhbte66ykh
slug: html-web-bluetooth-ble-javascript
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fb8d046f-fa65-4e25-b0a4-72132b6c8764.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fb8d046f-fa65-4e25-b0a4-72132b6c8764.png
tags: javascript, ios, html, android, bluetooth

---

If you’ve converted a website into a mobile app with a WebView wrapper, you may have found that Bluetooth stops working as soon as you open the app on your phone. The same JavaScript that works in a desktop browser can return `undefined` for `navigator.bluetooth` in the WebView.

You can add native Bluetooth Low Energy support to a WebView app with Despia. Your website still uses the Web Bluetooth API. The installed app handles access to the phone’s Bluetooth hardware.

## Why can’t I just add a Bluetooth script to my website?

A script can expose a JavaScript method. It still needs something on the device that can open the picker, request permission and connect to the accessory.

Despia provides that native implementation in its iOS and Android builds. It fills in the Web Bluetooth API when it’s missing and leaves an existing implementation in place. That’s what the term polyfill means here. Your JavaScript can use the interface it already knows.

If your current wrapper doesn’t have a native Bluetooth implementation, adding an NPM package to the page won’t change the installed app. You’ll need to ship a native build that includes the feature.

## How to enable Bluetooth on iOS and Android

Create a Despia project with the HTTPS URL of your web app. Open **Addons → Bluetooth**, select **Enable Bluetooth**, then enter the message iPhone users should see when the app requests access. Save and generate fresh builds.

On Android 12 and later, look for the Nearby devices permission. Android 11 and earlier require fine location permission in the build and may need Location Services enabled to scan. Use a physical phone for the test.

## How to connect from plain JavaScript

There’s no SDK import or custom URL scheme to learn for Bluetooth. Put the following directly inside the async click handler of a button on your page. Check that `navigator.bluetooth?.requestDevice` exists before offering the button.

```javascript
const device = await navigator.bluetooth.requestDevice({
  filters: [{ services: ['battery_service'] }]
})
try {
  const server = await device.gatt.connect()
  const service = await server.getPrimaryService('battery_service')
  const battery = await service.getCharacteristic('battery_level')
  const value = await battery.readValue()
  console.log(value.getUint8(0) + '%')
} finally {
  device.gatt.disconnect()
}
```

The filter deliberately limits the picker to accessories advertising the standard Battery Service. Select one that supports reading Battery Level. The page connects, reads the percentage from the accessory and disconnects. If the user cancels, handle the rejected request in the click handler and let them try again.

## What if my device doesn’t appear?

Try the checks in this order.

* **The API is missing.** Check the installed build and open the main page at the configured HTTPS origin. An iframe or unrelated domain won’t receive Despia’s Bluetooth API.
* **The picker opens but the device is missing.** Check the service the accessory actually advertises. An accessory can expose a service after connection without advertising it during discovery. If you filter by name instead, list the services you’ll access in `optionalServices`.
* **The device connects but the read fails.** Check the characteristic UUID and whether the characteristic supports reading. Some devices only send values through notifications.

## Does this work with Bluetooth Classic?

Despia’s integration makes the phone a BLE central. It can connect to compatible peripherals and read, write or subscribe to their characteristics. It doesn’t add Bluetooth Classic, unrestricted background scanning or a driver for every device.

## What if I need live values or a second connection?

For a value that arrives over time, see the [Svelte notification example](https://blog.despia.com/sveltekit-bluetooth-ble-svelte-5). If a second connection fails, the [React reconnect guide](https://blog.despia.com/react-web-bluetooth-gatt-reconnect) walks through obtaining fresh references.

## Add native Bluetooth to your WebView

[Read the Despia Bluetooth reference](https://setup.despia.com/connectivity/web-bluetooth) or [build your iOS and Android app from your existing URL](https://despia.com/).
