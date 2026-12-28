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

Use the [Lovable guide to iOS and Android distribution](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) to get the Despia build onto the phone you’ll pair with the printer.

## Why doesn’t installing another package solve it?

Your Lovable project can ask for Bluetooth access. The environment running the project has to provide it. An NPM package on its own can’t give a browser the native permissions or device picker it’s missing.

Despia supplies that access on the configured HTTPS page in your installed app. Bluetooth is one of the features where you don’t even need to import `despia-native`. Lovable can call the API directly.

## Enable native Bluetooth for Lovable

[Publish your Lovable app](https://docs.lovable.dev/features/publish) and use its production URL in [Despia](https://setup.despia.com/lovable/how-it-works). Go to **Addons → Bluetooth**, enable Bluetooth and fill in the iOS permission message. Build and install the new version on your phone.

Now give Lovable this prompt.

```plaintext
Read https://setup.despia.com/connectivity/web-bluetooth first.
Use the Despia documentation for Web Bluetooth. Add a
Connect button and open the native picker directly on tap.
Keep the selected device in memory while this page is open.
Show connection errors and let me choose another device.
Do not simulate readings if the API is unavailable.
```

## Replace a Lovable mock reading with a real connection panel

Ask Lovable to remove sample values and any interval that generates readings. Keep the existing card design. Give the card three states before a measurement appears so you can tell which part of the connection failed.

Use this React component in `DeviceCheck.jsx` for an accessory advertising the standard BLE Battery Service. It reads once and disconnects. A second tap opens the picker again so a tester can choose a different device.

```jsx
import { useState } from 'react'

export default function DeviceCheck() {
  const [stage, setStage] = useState('Ready')
  const [result, setResult] = useState(null)
  const [busy, setBusy] = useState(false)

  async function check() {
    setResult(null)
    if (!navigator.bluetooth) { setStage('Bluetooth unavailable'); return }
    let device
    let step = 'Choose device'
    setStage(step)
    setBusy(true)
    try {
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      step = 'Connect'
      setStage(step)
      const server = await device.gatt.connect()
      step = 'Read battery'
      setStage(step)
      const service = await server.getPrimaryService('battery_service')
      const battery = await service.getCharacteristic('battery_level')
      const data = await battery.readValue()
      if (!data.byteLength || data.getUint8(0) > 100) throw Error('Invalid value')
      setResult({ name: device.name || 'Unnamed accessory', level: data.getUint8(0) })
      setStage('Last successful reading')
    } catch (error) {
      setStage(step + ' incomplete: ' + error.message)
    } finally {
      if (device?.gatt?.connected) device.gatt.disconnect()
      setBusy(false)
    }
  }

  return <article>
    <button type="button" disabled={busy} onClick={check}>Read accessory</button>
    <p role="status">{stage}</p>
    {result && <>
      <h2>{result.name}</h2>
      <meter min="0" max="100" value={result.level} /> {result.level}%
    </>}
  </article>
}
```

For a device named Desk Sensor reporting the byte `0x3C`, your own React state would look like this.

```json
{ "name": "Desk Sensor", "level": 60 }
```

`result.name` comes from the selected device and `result.level` comes from decoding the first byte of the characteristic’s `DataView`. A `Connect` failure means the picker returned a device. A `Read battery` failure means the connection opened but discovery or reading did not complete. Give Lovable the exact stage and the accessory documentation before changing any UUIDs.

Cancel the next picker. The meter should disappear. A preview that continues displaying 60% after cancellation is still rendering an old or simulated value.

## What if I need to send data to the device?

Ask the manufacturer which service and characteristic to use and what bytes the device expects. Include the service in the picker request. For a writable characteristic, Despia supports the Web Bluetooth methods `writeValueWithResponse` and `writeValueWithoutResponse`. Pick the mode the characteristic offers and respect its packet size.

A Bluetooth printer is a good example of why that matters. A successful write confirms that data was sent. The printer still needs a command it understands. The [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) documents a REEKON P1L printing on both iOS and Android with a compatible implementation of its protocol.

## Can I use this with any Bluetooth accessory?

Check for BLE support and a protocol your app can implement. Bluetooth Classic, persistent background connections and using the phone as a peripheral are outside this integration. If you reload the page, ask the user to choose the device again.

## What should I send Lovable before it writes the integration?

Give it the accessory’s advertised service, the characteristic UUID and the operation listed in the manufacturer’s documentation. Ask it to identify which value belongs in the picker filter and which one is used after connection. Use the [plain JavaScript BLE walkthrough](https://blog.despia.com/html-web-bluetooth-ble-javascript) to check the sequence before testing a device-specific command.

## Get it on the stores

[Read the native Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) or [connect your Lovable project to Despia](https://despia.com/).
