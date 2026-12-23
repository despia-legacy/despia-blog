---
title: "SvelteKit Bluetooth on iOS and Android: Disconnect When a Page Closes"
seoTitle: "SvelteKit BLE Connections on iOS and Android"
seoDescription: "Connect a BLE accessory in Svelte 5 with Despia. Release the connection on navigation and test a reused SvelteKit route."
datePublished: 2026-12-23T11:15:31.580Z
cuid: cmy01drpc000308l3anad4cmv
slug: sveltekit-bluetooth-ble-svelte-5
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/370aa7bf-c14d-4f38-81f0-d43ec263feee.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/370aa7bf-c14d-4f38-81f0-d43ec263feee.png
tags: javascript, ios, android, bluetooth, svelte

---

**A SvelteKit route can own a short-lived Bluetooth connection.** The tricky case is leaving the route while the picker or GATT connection is still pending. A cleanup function can run before there is a connection to close.

For an equipment inspection screen, let the route keep the device only while the inspector is there. If it needs to survive several screens, choose a common layout deliberately and decide when the session ends.

## A Svelte 5 connection component

Put this in a `.svelte` component on the inspection route. This sample checks that a device advertising the standard Battery Service can connect. It does not read the battery.

```svelte
<script>
  import { onDestroy } from 'svelte'
  let status = $state('Ready')
  let busy = $state(false)
  let active = $state(false)
  let device
  let closed = false

  function release() {
    device?.removeEventListener('gattserverdisconnected', lost)
    device?.gatt?.disconnect()
    device = undefined
    active = false
  }
  function lost() {
    release()
    status = 'Connection lost'
  }
  async function connect() {
    if (closed || active || busy) return
    if (!navigator.bluetooth?.requestDevice) {
      status = 'Bluetooth unavailable'
      return
    }
    busy = true
    status = 'Choosing'
    try {
      const selected = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      if (closed) return
      device = selected
      await selected.gatt.connect()
      if (closed) {
        selected.gatt.disconnect()
        return
      }
      selected.addEventListener('gattserverdisconnected', lost)
      active = true
      status = 'Connected'
    } catch {
      release()
      status = 'No connection'
    } finally {
      busy = false
    }
  }
  onDestroy(() => { closed = true; release() })
</script>
<button type="button" onclick={connect} disabled={busy || active}>Connect</button>
<button type="button" disabled={!active}
  onclick={() => { release(); status = 'Ready' }}>Disconnect</button>
<output>{status}</output>
```

The handler uses [Svelte 5 event syntax](https://svelte.dev/docs/svelte/v5-migration-guide). The local `selected` reference lets the function close a late connection even if [onDestroy](https://svelte.dev/docs/svelte/lifecycle-hooks) already cleared the component’s reference. No browser API runs during initial rendering.

## Test a navigation that reuses the component

Navigate between two equipment IDs while the same page component remains mounted. Destruction alone will not protect that transition. Key the component by the equipment ID with `{#key equipmentId}<Connection />{/key}` when each record needs a separate session. Verify the second record starts disconnected. Then test cancel, deliberate disconnect and a peripheral losing power.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## What happens when an inspector changes jobs mid-connection?

Start connecting on job A, navigate to job B before the connection settles, then let the first request finish. Job B should still show Ready. Repeat while navigating away with an active connection. These are separate failure paths in a field inspection app.

[Check a real characteristic read](https://blog.despia.com/html-web-bluetooth-ble-javascript) after the connection lifecycle works.

[Build a SvelteKit mobile app with Despia](https://despia.com/) and verify the job switch on both platforms.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*