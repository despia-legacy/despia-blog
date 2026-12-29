---
title: "How to Add Native Bluetooth to a WebView Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a WebView Mobile App with Despia"
seoDescription: "Get native Bluetooth in a WebView mobile app with Despia. Access BLE devices on iOS and Android from HTML and JavaScript using navigator.bluetooth."
datePublished: 2026-12-23T11:16:04.625Z
cuid: cmy01eh7w000002mhbte66ykh
slug: html-web-bluetooth-ble-javascript
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f33f8031-6a22-4de6-b57b-11f984ebf46a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f33f8031-6a22-4de6-b57b-11f984ebf46a.png
tags: javascript, ios, html, android, bluetooth

---

If you’ve converted a website into a mobile app with a WebView wrapper, you may have found that Bluetooth stops working as soon as you open the app on your phone. The same JavaScript that works in a desktop browser can return `undefined` for `navigator.bluetooth` in the WebView.

You can add native Bluetooth Low Energy support to a WebView app with Despia. Your website still uses the Web Bluetooth API. The installed app handles access to the phone’s Bluetooth hardware.

For a hardware test, [build your WebView app for the App Store and Google Play](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) with Despia and try connecting to a nearby peripheral.

## Why can’t I just add a Bluetooth script to my website?

A script can expose a JavaScript method. It still needs something on the device that can open the picker, request permission and connect to the accessory.

Despia provides that native implementation in its iOS and Android builds. It fills in the Web Bluetooth API when it’s missing and leaves an existing implementation in place. That’s what the term polyfill means here. Your JavaScript can use the interface it already knows.

If your current wrapper doesn’t have a native Bluetooth implementation, adding an NPM package to the page won’t change the installed app. You’ll need to ship a native build that includes the feature.

## How to enable Bluetooth on iOS and Android

Create a Despia project with the HTTPS URL of your web app. Open **Addons → Bluetooth**, select **Enable Bluetooth**, then enter the message iPhone users should see when the app requests access. Save and generate fresh builds.

On Android 12 and later, look for the Nearby devices permission. Android 11 and earlier require fine location permission in the build and may need Location Services enabled to scan. Use a physical phone for the test.

## Connect from plain HTML and show the last five readings

Start with an accessory that advertises the standard Battery Service and lets you read Battery Level. Many custom devices use different services. This example reads once per tap and releases the connection afterwards. You do not need to import a second Bluetooth library.

```html
<button id="battery">Read battery</button>
<output id="level" aria-live="polite">No reading yet</output>
<meter id="gauge" min="0" max="100" hidden></meter>
<ol id="history"></ol>
<script>
  const button = document.querySelector('#battery')
  const level = document.querySelector('#level')
  const gauge = document.querySelector('#gauge')
  const historyList = document.querySelector('#history')
  button.onclick = async () => {
    if (!navigator.bluetooth) {
      level.value = 'Bluetooth unavailable in this environment'
      return
    }
    let device
    button.disabled = true
    gauge.hidden = true
    level.value = 'Choose an accessory'
    try {
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      const server = await device.gatt.connect()
      const service = await server.getPrimaryService('battery_service')
      const battery = await service.getCharacteristic('battery_level')
      const value = await battery.readValue()
      if (value.byteLength < 1) throw Error('Empty battery reading')
      const percent = value.getUint8(0)
      if (percent > 100) throw Error('Invalid battery percentage')
      const reading = { percent, time: new Date().toLocaleTimeString() }
      gauge.value = reading.percent
      gauge.hidden = false
      level.value = reading.percent + '%'
      const item = document.createElement('li')
      item.textContent = reading.time + ' — ' + level.value
      historyList.prepend(item)
      if (historyList.children.length > 5) historyList.lastElementChild.remove()
    } catch (error) {
      level.value = 'Read incomplete: ' + error.message
    } finally {
      if (device?.gatt?.connected) device.gatt.disconnect()
      button.disabled = false
    }
  }
</script>
```

## What does the accessory return?

`readValue()` resolves to a `DataView`. For this characteristic, a byte of `0x4B` is decimal 75. Read the unsigned byte at offset zero with `value.getUint8(0)`. The page then creates its own display object. Here is an example serialized as JSON.

```json
{ "percent": 75, "time": "10:04:22" }
```

`reading.percent` drives the meter and `reading.time` labels the row. The phone supplies the time. The device sends a byte, so `JSON.parse(value)` would be the wrong operation.

To test the decoder without hardware, run `new DataView(Uint8Array.of(0x4B).buffer).getUint8(0)` in a browser console. Expect 75. Then test the picker separately on a phone. Cancelling a read should leave the existing history untouched and re-enable the button.

## What if my device doesn’t appear?

Try the checks in this order.

- **The API is missing.** Check the installed build and open the main page at the configured HTTPS origin. An iframe or unrelated domain won’t receive Despia’s Bluetooth API.
- **The picker opens but the device is missing.** Check the service the accessory actually advertises. An accessory can expose a service after connection without advertising it during discovery. If you filter by name instead, list the services you’ll access in `optionalServices`.
- **The device connects but the read fails.** Check the characteristic UUID and whether the characteristic supports reading. Some devices only send values through notifications.

## Does this work with Bluetooth Classic?

Despia’s integration makes the phone a BLE central. It can connect to compatible peripherals and read, write or subscribe to their characteristics. It doesn’t add Bluetooth Classic, unrestricted background scanning or a driver for every device.

## What if I need live values or a second connection?

For a value that arrives over time, see the [Svelte notification example](https://blog.despia.com/sveltekit-bluetooth-ble-svelte-5). If a second connection fails, the [React reconnect guide](https://blog.despia.com/react-web-bluetooth-gatt-reconnect) walks through obtaining fresh references.

## Add native Bluetooth to your WebView

[Read the Despia Bluetooth reference](https://setup.despia.com/connectivity/web-bluetooth) or [build your iOS and Android app from your existing URL](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=html-web-bluetooth-ble-javascript&utm_content=home_1).