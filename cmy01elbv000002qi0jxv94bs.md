---
title: "Can a PWA Use Bluetooth on iPhone and Android? Test the Actual Runtime"
seoTitle: "Web Bluetooth on iPhone and Android for PWA Teams"
seoDescription: "Test Web Bluetooth in an installed PWA and a Despia mobile app. Check BLE device selection, reads and reconnects on each phone."
datePublished: 2026-12-23T11:16:09.949Z
cuid: cmy01elbv000002qi0jxv94bs
slug: pwa-web-bluetooth-iphone-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a8b35aab-bb40-4372-a14b-946ac1c479c9.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a8b35aab-bb40-4372-a14b-946ac1c479c9.png
tags: javascript, ios, android, bluetooth, pwa

---

**Installing a PWA does not guarantee Web Bluetooth support.** The browser environment determines which APIs your page receives. A native Despia build can expose Bluetooth without changing the browser or the existing PWA icon.

## What changes when the same PWA runs inside Despia?

The page can keep its Web Bluetooth calls. In a configured Despia app, the [native BLE implementation](https://setup.despia.com/connectivity/web-bluetooth) can supply `navigator.bluetooth` when the engine lacks it. The phone handles discovery and GATT operations. Your code decodes the result. Despia leaves an existing browser API in place. Opening the site from a separate PWA icon still uses that runtime’s own capabilities.

A useful test starts with three separate launches of the same HTTPS route. Open it from a browser tab, the installed PWA and the Despia app. Record the result for each instead of inferring support from the phone model.

## A capability check that never opens the picker

```javascript
async function bluetoothStatus() {
  const api = navigator.bluetooth
  if (!window.isSecureContext) return 'Secure context required'
  if (window.top !== window) return 'Open the page directly for Despia'
  if (typeof api?.requestDevice !== 'function') return 'Manual entry available'
  if (typeof api.getAvailability !== 'function') return 'Try the chooser'
  try {
    return await api.getAvailability() ? 'Try the chooser' : 'Check Bluetooth settings'
  } catch {
    return 'Availability unknown'
  }
}
```

Use this on the visible page. Do not make the user wait for this asynchronous check inside a Connect tap. Give Connect its own handler that immediately calls `navigator.bluetooth.requestDevice({ filters: [{ services: ['battery_service'] }] })` for a matching test accessory. Handle dismissal without discarding work. [MDN lists Web Bluetooth as having limited availability](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API).

## Copy a button that checks the actual service

Paste this into a test page and use a peripheral advertising Battery Service. Open the same page in each runtime. The button checks discovery and connection, then closes the link. It never sends a write.

```html
<button type="button" id="ble-test">Check accessory</button>
<output id="ble-result" aria-live="polite"></output>
<script>
{
  const button = document.querySelector('#ble-test')
  const result = document.querySelector('#ble-result')
  button.onclick = async () => {
    if (!window.isSecureContext || !navigator.bluetooth?.requestDevice) {
      result.textContent = 'Check HTTPS and Bluetooth support'
      return
    }
    button.disabled = true
    let device
    let step = 'Selection'
    result.textContent = 'Choosing'
    try {
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      step = 'Connect'
      const server = await device.gatt.connect()
      step = 'Find Battery Service'
      await server.getPrimaryService('battery_service')
      result.textContent = 'Battery Service found'
    } catch (error) {
      result.textContent = step + ' · ' + error.name
    } finally {
      device?.gatt?.disconnect()
      button.disabled = false
    }
  }
}
</script>
```

## Three behaviors to keep separate

| Test | What it establishes |
| --- | --- |
| Reload the form offline | Whether the app’s web assets and data are available offline |
| Choose a BLE sensor | Whether the current runtime can show a picker and find a matching advertisement |
| Reload and inspect the selection | Whether the current document still has a selected device |

In Despia’s implementation, `getDevices()` reflects the current document. Reloading clears that selection even when the phone retains Bluetooth permission. A service worker cannot restore the previous page’s GATT object.

## Design for a lost connection

A field inspection app can retain an unsent form while asking the operator to choose the sensor again. Keep a visible timestamp on the last reading. If a connection drops, switch the display to “Last reading” and require a fresh sample before marking it current. Test the same transition after a full reload and after putting the phone to sleep.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## When is a native mobile build worth it for a PWA?

Take the oldest phone you support and the accessory you actually sell. If the PWA can already select it, read a value and reconnect reliably on every supported phone, keep that workflow. If a required phone lacks the API, evaluate the same HTTPS page in a Bluetooth-enabled Despia build. A foreground scan is a different requirement from tracking a beacon overnight.

[Run the same HTML read test](https://blog.despia.com/html-web-bluetooth-ble-javascript) in each environment and record the first failing step.

If you need to listen for a selected tag instead of reading a connected sensor, review [foreground advertisement monitoring](https://blog.despia.com/alpine-js-web-bluetooth-advertisements).

[Test your PWA in a Despia mobile build](https://despia.com/) before changing the web interface. Follow the [iOS build guide](https://setup.despia.com/deployment/apple-ios/automatic) and [Android build guide](https://setup.despia.com/deployment/google-android/automatic).

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*