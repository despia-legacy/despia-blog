---
title: "How to Add Native Bluetooth to a Base44 Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a Base44 Mobile App with Despia"
seoDescription: "Get native Bluetooth in a Base44 mobile app with Despia. Connect to BLE devices on iOS and Android using the Web Bluetooth API from your existing project."
datePublished: 2026-12-23T11:13:38.076Z
cuid: cmy01bc4k000202nv3ji8bmym
slug: base44-native-bluetooth-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5ad778d7-9765-4854-b0f2-928540c93c44.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5ad778d7-9765-4854-b0f2-928540c93c44.png
tags: javascript, ios, android, bluetooth, base44

---

If you’ve been trying to connect your Base44 app to a Bluetooth device, you may have already got it working in a desktop browser. Open the same page on an iPhone and the option to connect can disappear altogether. How do you get native Bluetooth into the mobile app without rebuilding your Base44 project?

[Despia for Base44](https://setup.despia.com/platform-support/base44) lets you keep the project you have and add Bluetooth Low Energy (BLE) to the iOS and Android builds. You call `navigator.bluetooth` directly from Base44.

For the first connection test, [take your Base44 app from a published URL to iOS and Android builds](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) with Despia.

## How does Base44 get access to the phone’s Bluetooth?

When you open the published Base44 site in a browser, that browser decides which APIs are available. In a Bluetooth-enabled Despia app, Despia supplies the Web Bluetooth API on the configured page when the browser implementation is missing. The phone handles the device picker, permissions and connection.

You might see this called a polyfill. The useful part is that Base44 can write ordinary Web Bluetooth code and the installed app can use the native Bluetooth stack. There’s no separate Despia command or NPM import for this feature.

## Turn on Bluetooth in Despia

1. Publish your Base44 web app and copy its HTTPS URL into Despia.
2. Open **Addons → Bluetooth** in Despia Studio and turn on **Enable Bluetooth**.
3. Enter an iOS permission message that explains why your app needs to connect to a nearby device.
4. Save and build the apps. Install the new build on a physical phone.

## What do I paste into Base44?

Start with this prompt. It keeps the connection request tied to a tap, which is important for opening the picker.

```plaintext
Read https://setup.despia.com/connectivity/web-bluetooth before making changes.
Add a Connect Bluetooth button to my existing app. In its
async click handler, call navigator.bluetooth.requestDevice
directly from the tap. Check that the API exists before
offering the button. Handle cancellation and allow another
attempt. Use the code below for the first connection test.
```

For this test, choose a BLE accessory that advertises the standard Battery Service and supports reading Battery Level. The code reads an actual value from that accessory.

Here’s a complete React screen you can give Base44 for a first test. It lets the operator choose a record, take a reading and check the value before saving anything. It assumes an accessory that advertises the standard Battery Service.

The following labels are fictional Base44 records. Your own app might use different fields. The selected record is a manual choice and does not prove the connected device belongs to it.

```json
[
  { "id": "asset-1", "name": "Front desk" },
  { "id": "asset-2", "name": "Workshop" }
]
```

Use `<BatteryCheck assets={assets} />` after your asset list has loaded. Save this component as `BatteryCheck.jsx`.

```jsx
import { useEffect, useState } from 'react'

export default function BatteryCheck({ assets = [] }) {
  const [available, setAvailable] = useState(false)
  const [id, setId] = useState('')
  const [busy, setBusy] = useState(false)
  const [rows, setRows] = useState([])
  const [status, setStatus] = useState('')
  useEffect(() => { setAvailable(Boolean(navigator.bluetooth)) }, [])

  async function measure() {
    const asset = assets.find(item => item.id === id)
    if (!asset || busy) return
    let device
    setBusy(true)
    setStatus('Choose the matching accessory')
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
      const row = { assetId: id, label: asset.name, percent }
      setRows(old => [row, ...old].slice(0, 5))
      setStatus('Review the new row before saving')
    } catch (error) {
      setStatus('No row added: ' + error.message)
    } finally {
      if (device?.gatt?.connected) device.gatt.disconnect()
      setBusy(false)
    }
  }
  return <section>
    <label>Asset
      <select value={id} disabled={busy} onChange={e => setId(e.target.value)}>
        <option value="">Choose an asset</option>
        {assets.map(a => <option key={a.id} value={a.id}>{a.name}</option>)}
      </select>
    </label>
    {available ? <button disabled={!id || busy} type="button" onClick={measure}>
      Take reading
    </button> : <p>Bluetooth is unavailable here.</p>}
    <p role="status">{status}</p>
    <ol>{rows.map((row, i) => <li key={i}>{row.label} — {row.percent}%</li>)}</ol>
  </section>
}
```

Choose Workshop and read a device returning byte `0x50`. The unsigned byte is 80. `rows[0].assetId` should be `asset-2` and `rows[0].percent` should be 80. Select Front desk without taking a new reading. The previous row must still say Workshop. The code stores a snapshot of the label when the read finishes.

These rows exist only in memory. If you need history, add a confirmation step and send only approved fields to your existing Base44 data workflow. Enforce record access on the server.

## How do I connect my own Bluetooth device?

Get the service and characteristic UUIDs from the manufacturer. A service groups related features on the accessory. A characteristic is the particular value you read, write or subscribe to. Replace the battery identifiers with the ones your device exposes and decode the response according to its protocol.

If the accessory doesn’t advertise the Battery Service, it won’t appear in the filtered picker above. That’s a common reason a phone sees a device in Settings while the app doesn’t show it.

## Why is Bluetooth missing in the Base44 preview?

Test the published page at the exact HTTPS origin configured in Despia, in the main window of the installed app. An embedded preview can’t establish that the native API is working. Android 12 and later may ask for Nearby devices. Older Android versions need the appropriate location permission for scanning.

This integration covers foreground BLE connections. If the hardware only supports Bluetooth Classic, a different connection method is needed.

## What if the device has a Bluetooth logo but no service list?

Ask the manufacturer whether it exposes a BLE GATT service and which characteristic your app should use. Pairing in the phone’s settings alone doesn’t answer that question. If you only need to read a passive tag when someone taps it, compare the [Base44 NFC workflow](https://blog.despia.com/base44-nfc-mobile-app) before choosing hardware.

## Add Bluetooth to your Base44 app

[See the supported Bluetooth operations](https://setup.despia.com/connectivity/web-bluetooth) or [build your Base44 app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-native-bluetooth-ios-android&utm_content=home_1).
