---
title: "How to Add Native Bluetooth to a Lovable Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a Lovable Mobile App with Despia"
seoDescription: "Add native Bluetooth in a Lovable mobile app with Despia. Use JavaScript to connect, read and write BLE data on iOS and Android without a separate plugin."
datePublished: 2026-12-23T11:15:16.965Z
cuid: cmy01dgfz000608jtbe4vd674
slug: lovable-bluetooth-label-printer-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5c1d33db-4d12-4d7d-90af-aba2c51bcfcb.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5c1d33db-4d12-4d7d-90af-aba2c51bcfcb.png
tags: javascript, ios, android, bluetooth, lovable

---

If you’ve asked Lovable to add Bluetooth to your app, you’ve probably seen it generate code that uses `navigator.bluetooth`. That can work perfectly in a supported browser and still leave you with a “Bluetooth unavailable” message on your iPhone.

You can keep the JavaScript Lovable wrote. With Despia, you can add native Bluetooth Low Energy support to your iOS and Android apps and use the same Web Bluetooth API to communicate with nearby devices.

## Why doesn’t installing another package solve it?

Your Lovable project can ask for Bluetooth access. The environment running the project has to provide it. An NPM package on its own can’t give a browser the native permissions or device picker it’s missing.

Despia supplies that access on the configured HTTPS page in your installed app. Bluetooth is one of the features where you don’t even need to import `despia-native`. Lovable can call the API directly.

## Enable native Bluetooth for Lovable

[Publish your Lovable app](https://docs.lovable.dev/features/publish) and use its production URL in [Despia](https://setup.despia.com/lovable/how-it-works). Go to **Addons → Bluetooth**, enable Bluetooth and fill in the iOS permission message. Build and install the new version on your phone.

Now give Lovable this prompt.

```plaintext
Use the Despia documentation for Web Bluetooth. Add a
Connect button and open the native picker directly on tap.
Keep the selected device in memory while this page is open.
Show connection errors and let me choose another device.
Do not simulate readings if the API is unavailable.
```

## What’s the actual JavaScript to connect?

Here’s the direct call inside an existing async click handler. This first example looks for a device advertising the standard BLE Battery Service.

```javascript
const device = await navigator.bluetooth.requestDevice({
  filters: [{ services: ['battery_service'] }]
})
const server = await device.gatt.connect()
```

Now you have a connection. To read a characteristic, continue in the same handler.

```javascript
const service = await server.getPrimaryService('battery_service')
const battery = await service.getCharacteristic('battery_level')
const value = await battery.readValue()
console.log(value.getUint8(0) + '%')
```

Call `device.gatt.disconnect()` when you’re finished. For a one-time read, put the disconnect in a finally block so it also runs if a read fails.

## What if I need to send data to the device?

Ask the manufacturer which service and characteristic to use and what bytes the device expects. Include the service in the picker request. For a writable characteristic, Despia supports the Web Bluetooth methods `writeValueWithResponse` and `writeValueWithoutResponse`. Pick the mode the characteristic offers and respect its packet size.

A Bluetooth printer is a good example of why that matters. A successful write confirms that data was sent. The printer still needs a command it understands. The [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) documents a REEKON P1L printing on both iOS and Android with a compatible implementation of its protocol.

## Can I use this with any Bluetooth accessory?

Check for BLE support and a protocol your app can implement. Bluetooth Classic, persistent background connections and using the phone as a peripheral are outside this integration. If you reload the page, ask the user to choose the device again.

## Get it on the stores

[Read the native Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) or [connect your Lovable project to Despia](https://despia.com/).
