---
title: "How to Add Native Bluetooth to a Svelte Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a Svelte Mobile App with Despia"
seoDescription: "Add native Bluetooth in a Svelte mobile app with Despia. Connect a BLE device from SvelteKit, read its data and subscribe to updates on iOS and Android."
datePublished: 2026-12-23T11:15:31.580Z
cuid: cmy01drpc000308l3anad4cmv
slug: sveltekit-bluetooth-ble-svelte-5
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/370aa7bf-c14d-4f38-81f0-d43ec263feee.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/370aa7bf-c14d-4f38-81f0-d43ec263feee.png
tags: javascript, ios, android, bluetooth, svelte

---

If you’re building a Svelte or SvelteKit app and need access to Bluetooth on iOS and Android, you can keep your existing web project. Despia gives your installed app native Bluetooth Low Energy support through `navigator.bluetooth`. You can use it directly in Svelte without installing a separate Bluetooth plugin.

## Where do you enable Bluetooth in SvelteKit?

The native setting is in Despia. Connect your published SvelteKit URL, open **Addons → Bluetooth** and turn on **Enable Bluetooth**. Add an iOS permission message, save and install fresh iOS and Android builds on your test devices.

In SvelteKit, the important part is where you access the API. Your server renders pages, but Bluetooth runs on the phone. Keep the connection request inside the browser click handler. You don’t have to disable server rendering for the rest of your project.

## Connect to a BLE device directly from Svelte

The following code belongs in the async click handler of your existing Connect button. Use a nearby device that advertises the Battery Service for this example.

```javascript
const device = await navigator.bluetooth.requestDevice({
  filters: [{ services: ['battery_service'] }]
})
const server = await device.gatt.connect()
const service = await server.getPrimaryService('battery_service')
const battery = await service.getCharacteristic('battery_level')
```

The first call opens the picker. The next three give you the characteristic that holds the battery level. If you’re also serving the page to regular browsers, check that `navigator.bluetooth?.requestDevice` exists before showing the Connect option.

## Read a value or subscribe to changes?

To display the current value, continue in the same handler.

```javascript
const value = await battery.readValue()
console.log(value.getUint8(0) + '%')
```

If you want the interface to update when the value changes, check whether `battery.properties.notify` or `battery.properties.indicate` is true. For a characteristic that supports notifications, listen for changes before starting the subscription.

```javascript
battery.addEventListener('characteristicvaluechanged', event => {
  console.log(event.target.value.getUint8(0) + '%')
})
await battery.startNotifications()
```

You can assign that percentage directly to your Svelte state instead of printing it. Don’t expect an immediate change event. The device may only send an update when the value changes. That’s why reading once before subscribing is useful.

## What happens when I leave the page?

Keep the references to the device and characteristic for as long as you use them. When the user disconnects, stop notifications if you started them, then disconnect the GATT session. Also handle a lost connection so the UI lets the user reconnect.

If you navigate between SvelteKit routes, decide which page or layout owns the connection. Reloading the document clears the selected devices in Despia. After a reconnect, discover the services and characteristics again.

This integration supports foreground BLE connections. For another accessory, replace the battery UUIDs and decoding with the values specified by its manufacturer.

## Why do I receive each change twice after navigation?

Count incoming events while the screen is visible, then leave and return once. A single device update reaching two handlers suggests an old listener is still registered. Remove the same listener reference that was originally attached. If the connection itself ended, [reconnect and obtain a fresh characteristic](https://blog.despia.com/react-web-bluetooth-gatt-reconnect) before subscribing again.

## Build your Svelte mobile app

[See Despia’s Bluetooth examples](https://setup.despia.com/connectivity/web-bluetooth) or [connect your SvelteKit project to Despia](https://despia.com/).
