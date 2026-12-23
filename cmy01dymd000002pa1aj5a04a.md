---
title: "React Web Bluetooth: Reconnect a BLE Device Without Stale GATT Handles"
seoTitle: "React Web Bluetooth for iOS and Android with Despia"
seoDescription: "Reconnect a BLE gauge in a React web app. Reuse a selection on the open page and rediscover GATT services after each connection."
datePublished: 2026-12-23T11:15:40.518Z
cuid: cmy01dymd000002pa1aj5a04a
slug: react-web-bluetooth-gatt-reconnect
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ac7970c1-9ee6-4fa5-ad05-b17ab8a33cd3.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ac7970c1-9ee6-4fa5-ad05-b17ab8a33cd3.png
tags: javascript, ios, android, reactjs, bluetooth

---

**Keep the selected Bluetooth device in a React ref and reacquire its services after a disconnect.** Storing the old characteristic in state is a tempting shortcut. When an accessory wakes up, that reference can belong to a GATT connection that ended minutes ago.

Consider a warehouse tablet that checks the same gauge repeatedly. The operator should be able to choose a device once on the open page and ask for a fresh battery reading after the gauge wakes.

## A hook for two different buttons

The first button chooses an accessory advertising Battery Service. The second reuses the selection. Callers should disable both while busy.

```jsx
import { useEffect, useRef, useState } from 'react'

export function useGauge() {
  const selected = useRef(null)
  const generation = useRef(0)
  const [message, setMessage] = useState('Choose a gauge')
  const [busy, setBusy] = useState(false)
  useEffect(() => () => {
    generation.current++
    selected.current?.gatt?.disconnect()
    selected.current = null
  }, [])

  async function read(choose) {
    const turn = generation.current
    if (busy) return
    setBusy(true)
    setMessage('Reading')
    let device
    try {
      if (choose) {
        const next = await navigator.bluetooth.requestDevice({
          filters: [{ services: ['battery_service'] }]
        })
        if (turn !== generation.current) return
        selected.current?.gatt?.disconnect()
        selected.current = next
      }
      device = selected.current
      if (!device) throw new Error('Choose a gauge first')
      const server = await device.gatt.connect()
      if (turn !== generation.current) return
      const service = await server.getPrimaryService('battery_service')
      const level = await service.getCharacteristic('battery_level')
      const data = await level.readValue()
      if (data.byteLength !== 1 || data.getUint8(0) > 100) throw new RangeError()
      if (turn === generation.current) setMessage(data.getUint8(0) + '%')
    } catch {
      if (turn === generation.current) setMessage('Check selection and try again')
    } finally {
      device?.gatt?.disconnect()
      if (turn === generation.current) setBusy(false)
    }
  }
  return { busy, message, choose: () => read(true), retry: () => read(false) }
}
```

Bind `choose` and `retry` directly to separate click handlers. Hide the controls when `navigator.bluetooth?.requestDevice` is absent, checking in browser code after hydration. The [React effect](https://react.dev/reference/react/useEffect) only handles cleanup. Opening the chooser inside an effect would lose the explicit user gesture.

## What survives a disconnect?

The hook closes each short read deliberately. A sleeping device may require waking before Retry works. Canceling a replacement selection retains the last chosen gauge, so label Retry with the previous selection or clear it if the operator switches records. A full document reload in Despia clears device selections. A component remount also clears this hook’s ref. Ask for a fresh selection then.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## Can a technician retry without selecting the gauge again?

Within this mounted screen, Retry uses the last selection. Show which gauge will be read before enabling Retry. For a shared tablet, reset the component when the operator or job changes. A retained selection is convenient for a second measurement on the same job and risky across unrelated jobs.

[See the Next.js client component](https://blog.despia.com/nextjs-web-bluetooth-app-router) if this React screen is rendered on the server first.

For a sensor that pushes new readings, [compare the BLE notification lifecycle](https://blog.despia.com/vue-js-bluetooth-ble-notifications) before adding a polling timer.

[Build a React mobile app with Despia](https://despia.com/) and test two consecutive jobs on the same phone.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*