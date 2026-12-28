---
title: "How to Add Native Bluetooth to a React Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a React Mobile App with Despia"
seoDescription: "Add native Bluetooth in a React mobile app with Despia. Keep your React web code, open the native BLE picker and reconnect on iOS and Android."
datePublished: 2026-12-23T11:15:40.518Z
cuid: cmy01dymd000002pa1aj5a04a
slug: react-web-bluetooth-gatt-reconnect
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/40207397-d24a-4274-8151-d4c57ecef5a0.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/40207397-d24a-4274-8151-d4c57ecef5a0.png
tags: javascript, ios, android, reactjs, bluetooth

---

If you’re looking for a Bluetooth library for React, most mobile examples assume you’re already using React Native. But what if your app is built with React for the web and all you need is access to the phone’s Bluetooth?

You can use the Web Bluetooth API from your existing React project. Despia provides native BLE connectivity in the installed iOS and Android apps, so there’s no need to rewrite your interface in React Native.

To test reconnects on a physical phone, [install your React app through TestFlight or Google Play](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app) with Despia.

## What do I install in React?

For Bluetooth itself, nothing. Despia exposes `navigator.bluetooth` on your app’s main HTTPS page. You can use it from the same click handler you already have in React. The native part is enabled when you generate the mobile app.

Connect your production web URL to Despia. In **Addons → Bluetooth**, enable the feature, enter your iOS Bluetooth permission message and generate fresh builds. Install them on physical devices with Bluetooth turned on.

## Build separate Choose device and Read again buttons

The picker belongs in the user’s click event. Store the selected `BluetoothDevice` in a ref and use React state for what the person sees. You can release the radio connection between readings while keeping the selected object available in this component.

Save this as `BatteryPanel.jsx`. Choose an accessory advertising the standard Battery Service. A device with only proprietary services needs its own UUIDs and decoder.

```jsx
'use client'
import { useRef, useState } from 'react'

export default function BatteryPanel() {
  const selected = useRef(null)
  const [busy, setBusy] = useState(false)
  const [canRepeat, setCanRepeat] = useState(false)
  const [reading, setReading] = useState(null)
  const [message, setMessage] = useState('Select a device')

  async function read(choose) {
    if (busy) return
    if (!navigator.bluetooth) { setMessage('Bluetooth unavailable'); return }
    setBusy(true)
    setReading(null)
    setMessage(choose ? 'Choose an accessory' : 'Reconnecting…')
    let device = selected.current
    try {
      if (choose) {
        selected.current = null
        setCanRepeat(false)
        device = await navigator.bluetooth.requestDevice({
          filters: [{ services: ['battery_service'] }]
        })
        selected.current = device
        setCanRepeat(true)
      }
      if (!device) throw Error('Choose a device first')
      const server = await device.gatt.connect()
      const service = await server.getPrimaryService('battery_service')
      const battery = await service.getCharacteristic('battery_level')
      const value = await battery.readValue()
      if (value.byteLength < 1) throw Error('Empty battery reading')
      const percent = value.getUint8(0)
      if (percent > 100) throw Error('Invalid battery percentage')
      setReading({ percent, measuredAt: new Date().toISOString() })
      setMessage('Reading complete')
    } catch (error) {
      setMessage('No new reading: ' + error.message)
    } finally {
      if (device?.gatt?.connected) device.gatt.disconnect()
      setBusy(false)
    }
  }
  return <section>
    <button disabled={busy} onClick={() => read(true)}>Choose device</button>
    <button disabled={busy || !canRepeat} onClick={() => read(false)}>Read again</button>
    <p role="status">{message}</p>
    {reading && <p>{reading.percent}% at {reading.measuredAt}</p>}
  </section>
}
```

The raw value is a `DataView`. The object created by `setReading` might look like this.

```json
{ "percent": 0, "measuredAt": "2026-10-01T10:00:00.000Z" }
```

The condition checks `reading`, so a valid `reading.percent` of zero still renders. Try a successful read, switch off the accessory and tap Read again. A failed connection should remove the old percentage. Turn the device back on and retry while this page remains mounted.

## How do I reconnect without opening the picker again?

Keep the selected BluetoothDevice in a React ref while the page stays open. When you’re finished reading, call `device.gatt.disconnect()`. If the same device is still selected, you can connect to its GATT server again without running the picker every time.

After reconnecting, repeat the service and characteristic lookups. Holding on to a characteristic from the previous connection is a common reason the first read works and the second one fails.

One more distinction matters in React. A component can unmount without reloading the document. A ref in that component disappears, even if the page still has its selection. Keep the ref in a shared parent if several screens need it. A full document reload clears the selection in Despia.

## Will the same React app still work on the web?

Yes, as long as you handle browsers where Bluetooth isn’t available. Despia leaves an existing browser implementation in place. Its native support is for foreground BLE connections inside your configured app. Bluetooth Classic uses a different protocol.

## How can I tell whether React is showing an old reading?

After disconnecting, label the last value as a previous reading. Reconnect and keep that label until a new read succeeds. The two numbers might be identical, so compare the time of the successful reads. If the peripheral pushes updates instead, see the [notification subscription example](https://blog.despia.com/sveltekit-bluetooth-ble-svelte-5).

## Add Bluetooth to your React web app

[See the Web Bluetooth API supported by Despia](https://setup.despia.com/connectivity/web-bluetooth) or [build your React mobile app](https://despia.com/).