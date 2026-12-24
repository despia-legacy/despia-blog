---
title: "How to Add Native Bluetooth to a React Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a React Mobile App with Despia"
seoDescription: "Add native Bluetooth in a React mobile app with Despia. Keep your React web code, open the native BLE picker and reconnect on iOS and Android."
datePublished: 2026-12-23T11:15:40.518Z
cuid: cmy01dymd000002pa1aj5a04a
slug: react-web-bluetooth-gatt-reconnect
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ac7970c1-9ee6-4fa5-ad05-b17ab8a33cd3.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ac7970c1-9ee6-4fa5-ad05-b17ab8a33cd3.png
tags: javascript, ios, android, reactjs, bluetooth

---

If you’re looking for a Bluetooth library for React, most mobile examples assume you’re already using React Native. But what if your app is built with React for the web and all you need is access to the phone’s Bluetooth?

You can use the Web Bluetooth API from your existing React project. Despia provides native BLE connectivity in the installed iOS and Android apps, so there’s no need to rewrite your interface in React Native.

## What do I install in React?

For Bluetooth itself, nothing. Despia exposes `navigator.bluetooth` on your app’s main HTTPS page. You can use it from the same click handler you already have in React. The native part is enabled when you generate the mobile app.

Connect your production web URL to Despia. In **Addons → Bluetooth**, enable the feature, enter your iOS Bluetooth permission message and generate fresh builds. Install them on physical devices with Bluetooth turned on.

## How to open the native Bluetooth picker from React

Use an existing async `onClick` handler. Check that `navigator.bluetooth?.requestDevice` is available in the browser before offering the action. Make the request from the tap so the phone can show the picker.

```javascript
const device = await navigator.bluetooth.requestDevice({
  filters: [{ services: ['battery_service'] }]
})
```

This example needs a BLE device advertising the standard Battery Service. For your own device, use the service UUID in the manufacturer’s documentation. Avoid launching the picker from a mount effect. The user needs to choose when to connect.

## Read data from the selected device

Continue inside the same handler. The connection gives you a GATT server. From there you select the service and the characteristic you want to read.

```javascript
const server = await device.gatt.connect()
const service = await server.getPrimaryService('battery_service')
const battery = await service.getCharacteristic('battery_level')
const value = await battery.readValue()
console.log(value.getUint8(0) + '%')
```

Use the returned number in your React state wherever you want to display it. That one-byte percentage format belongs to Battery Level. Other characteristics can have entirely different data formats.

## How do I reconnect without opening the picker again?

Keep the selected BluetoothDevice in a React ref while the page stays open. When you’re finished reading, call `device.gatt.disconnect()`. If the same device is still selected, you can connect to its GATT server again without running the picker every time.

After reconnecting, repeat the service and characteristic lookups. Holding on to a characteristic from the previous connection is a common reason the first read works and the second one fails.

One more distinction matters in React. A component can unmount without reloading the document. A ref in that component disappears, even if the page still has its selection. Keep the ref in a shared parent if several screens need it. A full document reload clears the selection in Despia.

## Will the same React app still work on the web?

Yes, as long as you handle browsers where Bluetooth isn’t available. Despia leaves an existing browser implementation in place. Its native support is for foreground BLE connections inside your configured app. Bluetooth Classic uses a different protocol.

## Add Bluetooth to your React web app

[See the Web Bluetooth API supported by Despia](https://setup.despia.com/connectivity/web-bluetooth) or [build your React mobile app](https://despia.com/).
