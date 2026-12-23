---
title: "Next.js Web Bluetooth on iOS and Android with the App Router"
seoTitle: "Next.js Web Bluetooth for iOS and Android Apps"
seoDescription: "Add a BLE sensor button to the Next.js App Router with Despia. Keep server rendering and read the battery from a client tap."
datePublished: 2026-12-23T11:15:26.750Z
cuid: cmy01dnzy000308kw69u5blah
slug: nextjs-web-bluetooth-app-router
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9f44aa45-6041-4182-98ce-a1649c0b1d15.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9f44aa45-6041-4182-98ce-a1649c0b1d15.png
tags: javascript, ios, android, bluetooth, nextjs

---

**Keep Bluetooth in a Client Component and your data fetching in a Server Component.** A Next.js server can look up an equipment record. Only the user’s phone can ask them to choose the accessory next to it.

The Client Component starts device selection on the phone. The Next.js server can render the rest of the page without access to the peripheral. In a configured Despia build, [native iOS and Android Bluetooth](https://setup.despia.com/connectivity/web-bluetooth) can supply the Web Bluetooth interface through `navigator.bluetooth`. No Bluetooth SDK import is required.

A common mistake is to add `'use client'` and then read `navigator.bluetooth` at the top of the file. Next.js can still pre-render the initial HTML. Put the hardware access inside the event handler so the first render has no browser dependency.

## Keep the route server-rendered

In `app/equipment/page.jsx`, import a small interactive child. The [Next.js client boundary](https://nextjs.org/docs/app/getting-started/server-and-client-components) lets you pass serializable values across it. Pass the display name, never a BluetoothDevice or a GATT server.

```jsx
import BatteryButton from './BatteryButton'

export default function Equipment() {
  return <main><h1>Equipment</h1><BatteryButton label="Loan kit" /></main>
}
```

In `app/equipment/BatteryButton.jsx` add the client code. Choose a peripheral advertising Battery Service.

```jsx
'use client'
import { useState } from 'react'

export default function BatteryButton({ label }) {
  const [message, setMessage] = useState('Ready')
  async function check() {
    if (!navigator.bluetooth?.requestDevice) return setMessage('BLE unavailable')
    let device
    setMessage('Checking')
    try {
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      const gatt = await device.gatt.connect()
      const service = await gatt.getPrimaryService('battery_service')
      const level = await service.getCharacteristic('battery_level')
      const value = await level.readValue()
      if (value.byteLength !== 1 || value.getUint8(0) > 100) throw new RangeError()
      setMessage(value.getUint8(0) + '%')
    } catch {
      setMessage('No reading. Check the accessory and try again.')
    } finally {
      device?.gatt?.disconnect()
    }
  }
  return <button type="button" disabled={message === 'Checking'} onClick={check}>
    {label} · {message}
  </button>
}
```

## Do I need a static export?

For a hosted deployment, keep the Next.js runtime on your host. Despia loads the HTTPS site. If the route depends on server logic, test a hard refresh of the exact route and an expired session before connecting hardware. A static export has [different limits](https://nextjs.org/docs/app/guides/static-exports).

To isolate failures, run a production build first. A build-time navigator error points to browser access during rendering. A deployed page with a missing method points to the environment. A working chooser followed by a failed read points to the connection or accessory profile.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the API when it is missing and preserves an existing browser implementation. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## Can the dashboard stay on your existing server?

Keep the equipment query and account checks on the server. Send a serializable asset label to the button. If users can move from kit A to kit B without a full navigation, key the button by asset ID so the old percentage cannot follow them. Require confirmation before saving a value against the new kit.

[Check the final Vercel origin](https://blog.despia.com/vercel-web-bluetooth-origin-debugging) after production sign-in if the picker disappears.

For a missing picker, [trace the tap and check user activation](https://blog.despia.com/claude-code-web-bluetooth-debugging) before changing the API route.

[Connect your Next.js deployment to Despia](https://despia.com/) and test the signed-in route on iOS and Android.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*