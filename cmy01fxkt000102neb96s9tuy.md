---
title: "Alpine.js Bluetooth: Watch BLE Advertisements and Stop on Exit"
seoTitle: "Alpine.js BLE Advertisement Monitoring with Despia"
seoDescription: "Use Alpine.data and AbortController to observe a selected accessory’s advertisements, stop on demand and release listeners when a component disappears."
datePublished: 2026-12-23T11:17:12.499Z
cuid: cmy01fxkt000102neb96s9tuy
slug: alpine-js-web-bluetooth-advertisements
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b4215459-5d89-4d5b-b636-5441df96edc3.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b4215459-5d89-4d5b-b636-5441df96edc3.png
tags: javascript, ios, android, bluetooth, alpinejs

---

**Despia supports watching advertisements from a selected BLE accessory.** This is useful for a foreground diagnostic panel that tells an installer when it last heard from a particular transmitter. It cannot silently inventory every device in the room.

Use [Alpine.data](https://alpinejs.dev/globals/alpine-data) to put the monitoring lifetime inside one component. The controller and BluetoothDevice stay in a closure. Only status strings and button state need to be reactive.

## Register before Alpine starts

This version assumes a script-based Alpine setup. Replace the name prefix with a verified prefix your peripheral actually advertises.

```javascript
document.addEventListener('alpine:init', () => {
  Alpine.data('beaconPanel', () => {
    let device, controller, listener, disposed = false
    return {
      busy: false,
      watching: false,
      text: 'Idle',
      async start() {
        if (this.busy || this.watching) return
        this.busy = true
        try {
          const choice = await navigator.bluetooth.requestDevice({
            filters: [{ namePrefix: 'DemoTag' }]
          })
          if (disposed) return
          if (!choice.watchAdvertisements) throw new Error()
          device = choice
          controller = new AbortController()
          listener = () => {
            this.text = 'Last seen ' + new Date().toLocaleTimeString()
          }
          device.addEventListener('advertisementreceived', listener)
          this.text = 'Waiting for an advertisement'
          await device.watchAdvertisements({ signal: controller.signal })
          if (!disposed) this.watching = true
        } catch {
          this.stop()
          this.text = 'Could not start monitoring'
        } finally {
          this.busy = false
        }
      },
      stop() {
        if (listener) device?.removeEventListener('advertisementreceived', listener)
        listener = undefined
        controller?.abort()
        controller = device = undefined
        this.watching = false
        this.text = 'Stopped'
      },
      destroy() {
        disposed = true
        this.stop()
      }
    }
  })
})
```

```html
<div x-data="beaconPanel">
  <button type="button" @click="start()" :disabled="busy || watching">Listen</button>
  <button type="button" @click="stop()" :disabled="!watching">Stop</button>
  <output x-text="text"></output>
</div>
```

## How to interpret a silent panel

An accessory can change its advertising behavior while connected. A missing event alone cannot prove that the tag left the building. Test a known advertising device, stop listening and check that the timestamp no longer changes. If the panel uses `x-show`, call Stop when hiding it. A hidden component can remain mounted.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

[Test Bluetooth in your Alpine.js mobile app with Despia](https://despia.com/)

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*