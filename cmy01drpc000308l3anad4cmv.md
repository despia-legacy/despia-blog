---
title: "How to Add Native Bluetooth to a Svelte Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a Svelte Mobile App with Despia"
seoDescription: "Add native Bluetooth in a Svelte mobile app with Despia. Connect a BLE device from SvelteKit, read its data and subscribe to updates on iOS and Android."
datePublished: 2026-12-23T11:15:31.580Z
cuid: cmy01drpc000308l3anad4cmv
slug: sveltekit-bluetooth-ble-svelte-5
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6285675b-4fb8-4dd7-aaf6-fb593c0aeace.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6285675b-4fb8-4dd7-aaf6-fb593c0aeace.png
tags: javascript, ios, android, bluetooth, svelte

---

If you’re building a Svelte or SvelteKit app and need access to Bluetooth on iOS and Android, you can keep your existing web project. Despia gives your installed app native Bluetooth Low Energy support through `navigator.bluetooth`. You can use it directly in Svelte without installing a separate Bluetooth plugin.

To test with a nearby Bluetooth device, [build your Svelte app for iOS and Android with Despia](https://blog.despia.com/sveltekit-web-app-ios-android).

## Where do you enable Bluetooth in SvelteKit?

The native setting is in Despia. Connect your published SvelteKit URL, open **Addons → Bluetooth** and turn on **Enable Bluetooth**. Add an iOS permission message, save and install fresh iOS and Android builds on your test devices.

In SvelteKit, the important part is where you access the API. Your server renders pages, but Bluetooth runs on the phone. Keep the connection request inside the browser click handler. You don’t have to disable server rendering for the rest of your project.

## Build a Svelte 5 battery monitor with a Stop button

Start with a peripheral that advertises the Battery Service. Many devices support a one-time read. Live updates also require the Battery Level characteristic to support notifications or indications. A steady battery might send no changes for a long time.

Put this in a dedicated `+page.svelte`. Keep the selected device private to this view. `onDestroy` releases the listener and connection when the route is removed. The `disposed` check also covers someone leaving while the picker is open.

```svelte
<script>
  import { onDestroy } from 'svelte'
  let rows = $state([])
  let status = $state('Ready')
  let busy = $state(false)
  let listening = $state(false)
  let device, battery
  let disposed = false

  function changed(event) {
    const value = event.target.value
    if (!value?.byteLength) return
    const percent = value.getUint8(0)
    if (percent <= 100) rows = [{ percent }, ...rows].slice(0, 4)
  }
  function stop() {
    battery?.removeEventListener('characteristicvaluechanged', changed)
    device?.removeEventListener('gattserverdisconnected', stop)
    if (device?.gatt?.connected) device.gatt.disconnect()
    listening = false
    status = 'Disconnected'
  }
  onDestroy(() => { disposed = true; stop() })

  async function connect() {
    if (!navigator.bluetooth) { status = 'Bluetooth unavailable'; return }
    busy = true
    rows = []
    status = 'Connecting…'
    try {
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      if (disposed) return
      device.addEventListener('gattserverdisconnected', stop)
      const server = await device.gatt.connect()
      if (disposed) { stop(); return }
      const service = await server.getPrimaryService('battery_service')
      battery = await service.getCharacteristic('battery_level')
      const first = await battery.readValue()
      if (disposed) return
      if (first.byteLength && first.getUint8(0) <= 100) {
        rows = [{ percent: first.getUint8(0) }]
      }
      battery.addEventListener('characteristicvaluechanged', changed)
      await battery.startNotifications()
      if (disposed || !device.gatt.connected) { stop(); return }
      listening = true
      status = 'Listening for changes'
    } catch (error) {
      stop()
      status = 'Live updates unavailable: ' + error.message
    } finally { busy = false }
  }
</script>

<button onclick={connect} disabled={busy || listening}>Start monitor</button>
<button onclick={stop} disabled={!listening}>Stop</button>
<p role="status">{status}</p>
<ol>{#each rows as row}<li>{row.percent}%</li>{/each}</ol>
```

## Read a value or subscribe to changes?

`first` and `event.target.value` are binary views. The page decodes byte zero for this specific characteristic, then creates its own small list. An illustrative state after a drop from 80% to 79% is `[{"percent":79},{"percent":80}]`. `rows[0].percent` gives the latest percentage. If subscription fails, the initial reading can still be present. The status tells you whether it’s live.

Tap Stop and confirm the list stops changing. Return to the route and start once. Each new notification should add one row.

## What happens when I leave the page?

Keep the references to the device and characteristic for as long as you use them. When the user disconnects, stop notifications if you started them, then disconnect the GATT session. Also handle a lost connection so the UI lets the user reconnect.

If you navigate between SvelteKit routes, decide which page or layout owns the connection. Reloading the document clears the selected devices in Despia. After a reconnect, discover the services and characteristics again.

This integration supports foreground BLE connections. For another accessory, replace the battery UUIDs and decoding with the values specified by its manufacturer.

## Why do I receive each change twice after navigation?

Count incoming events while the screen is visible, then leave and return once. A single device update reaching two handlers suggests an old listener is still registered. Remove the same listener reference that was originally attached. If the connection itself ended, [reconnect and obtain a fresh characteristic](https://blog.despia.com/react-web-bluetooth-gatt-reconnect) before subscribing again.

## Build your Svelte mobile app

[See Despia’s Bluetooth examples](https://setup.despia.com/connectivity/web-bluetooth) or [connect your SvelteKit project to Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=sveltekit-bluetooth-ble-svelte-5&utm_content=home_1).