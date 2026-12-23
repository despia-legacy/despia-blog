---
title: "How to Add Native Bluetooth to a Base44 App on iOS and Android"
seoTitle: "Base44 Bluetooth for iOS and Android with Despia"
seoDescription: "Add a BLE battery check to a Base44 equipment app. See which scanners qualify and what to test on iPhone and Android."
datePublished: 2026-12-23T11:13:38.076Z
cuid: cmy01bc4k000202nv3ji8bmym
slug: base44-native-bluetooth-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c5620375-80d1-4ead-99c2-9d26b42d9fdb.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c5620375-80d1-4ead-99c2-9d26b42d9fdb.png
tags: javascript, ios, android, bluetooth, base44

---

**A Base44 web app can read a nearby Bluetooth Low Energy accessory on iPhone and Android inside a Bluetooth-enabled Despia build.** Your React component calls `navigator.bluetooth`. Despia supplies the native device picker and BLE connection where it provides the API. This path needs no Bluetooth SDK import, URL scheme or backend function.

Imagine an equipment checkout app. A technician selects a scanner, checks its charge and decides whether to send it out. You can prove that workflow with one button before building inventory sync or assigning equipment.

## What does the Web Bluetooth polyfill do?

In the installed app, Despia exposes the familiar Web Bluetooth interface to the configured HTTPS page and preserves an existing browser implementation. You still need to know what the accessory exposes. For this example it must advertise the standard Battery Service and provide a readable Battery Level characteristic. A scanner that only imitates a keyboard is a different integration.

## Set up Base44 and Despia

1. In your [Base44 web project](https://docs.base44.com/developers/app-code/overview/introduction), add a React component to the equipment screen. Keep browser API access inside the click handler so server rendering never attempts to use the phone.
2. Publish the project. Set the stable HTTPS address as your app URL in [Despia](https://despia.com/). Open the page directly in the app. An embedded editor preview cannot demonstrate the native picker.
3. In Studio, enable **Addons → Bluetooth**. Give iOS a concrete permission message such as “Check the battery of equipment you select before checkout.” Save, rebuild and install on each phone. Publishing Base44 alone cannot add this native capability to a previous build.

## React component for a Base44 equipment screen

```jsx
import { useState } from 'react'

export default function CheckBattery() {
  const [text, setText] = useState('No reading yet')
  const [busy, setBusy] = useState(false)

  async function read() {
    if (!window.isSecureContext || !navigator.bluetooth?.requestDevice) {
      setText('Open this page in a Bluetooth-enabled build.')
      return
    }
    setBusy(true)
    setText('Choose an accessory')
    let device
    try {
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      const server = await device.gatt.connect()
      const service = await server.getPrimaryService('battery_service')
      const level = await service.getCharacteristic('battery_level')
      const bytes = await level.readValue()
      if (bytes.byteLength !== 1 || bytes.getUint8(0) > 100) {
        throw new Error('Unexpected battery format')
      }
      setText(bytes.getUint8(0) + '%')
    } catch (error) {
      setText(error.name === 'NotFoundError'
        ? 'Selection or battery data unavailable. Try again.'
        : 'Could not read this accessory. Check permissions and connection.')
    } finally {
      device?.gatt?.disconnect()
      setBusy(false)
    }
  }

  return <div>
    <button type="button" disabled={busy} onClick={read}>Check battery</button>
    <output aria-live="polite">{text}</output>
  </div>
}
```

Render `<CheckBattery />` on the page. The picker runs during the tap, before a network request can consume the user gesture. The handler only displays a reading. It never associates an arbitrary nearby device with the current inventory record.

## Prompt to give Base44

> Add CheckBattery to the equipment detail page. Keep the picker in the button handler. Show the result locally. Clear the reading when the equipment record changes, for example by keying the component with the record ID. Require an explicit confirmation before saving a reading. Preserve existing access rules and show a manual fallback on the web.

## Why is the accessory missing?

On Android 12 or newer, check Nearby devices permission. Android 11 and earlier require fine location permission in the build and may need Location Services. On iOS, double-check the permission description. If incoming links are enabled and the API is missing, Despia’s December 22 notes recommend a fresh V3 staging build. Check the final origin after redirects.

If the picker opens but the scanner is absent, confirm the advertised service with the manufacturer. For a name-based filter, add the required service to `optionalServices`. A matching name alone grants no access to an undeclared service.

**Acceptance test** — cancel once, read a known battery, turn the accessory off during a second attempt and retry. A failure must never leave the prior percentage looking current. Test in the foreground. Despia’s BLE central implementation does not provide Bluetooth Classic or a persistent background connection.

## Will this work with the scanners you already own?

Ask for the exact model and operating mode before buying a fleet. A scanner that types into a focused field may already solve barcode entry. To show its charge at checkout, confirm that it advertises Battery Service and exposes a readable Battery Level. A scanner can support one task without supporting the other.

[Run the standalone battery test](https://blog.despia.com/html-web-bluetooth-ble-javascript) on one loan unit before adding the inventory form.

For an inventory system with a separate backend, [see how to retry a save without duplicating a measurement](https://blog.despia.com/replit-web-bluetooth-phone-server). The same operation-ID pattern works with other backends.

[Build your Base44 mobile app with Despia](https://despia.com/) and test one checkout on each phone platform. See [Base44 mobile setup](https://setup.despia.com/platform-support/base44).

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*