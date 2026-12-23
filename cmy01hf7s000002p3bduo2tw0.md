---
title: "WeWeb Bluetooth: Return a BLE Reading to a No-Code Workflow"
seoTitle: "WeWeb Bluetooth for iOS and Android with Despia"
seoDescription: "Read a BLE sensor in a WeWeb workflow. Return a validated percentage, preserve zero and confirm before saving an inspection."
datePublished: 2026-12-23T11:18:21.995Z
cuid: cmy01hf7s000002p3bduo2tw0
slug: weweb-native-bluetooth-workflow
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/520dc99d-602c-4189-9629-54b82e4cf8db.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/520dc99d-602c-4189-9629-54b82e4cf8db.png
tags: javascript, ios, android, bluetooth, weweb

---

**In WeWeb, put the device request in a Custom JavaScript action and let the rest of the workflow handle the result.** For Despia Bluetooth, you can use `navigator.bluetooth` directly. A CDN or UMD loader for other SDK commands is unnecessary here.

The JavaScript action starts the picker on the phone. Returning a number lets the workflow consume the result without passing around a live native connection. In a configured Despia build, [native iOS and Android Bluetooth](https://setup.despia.com/connectivity/web-bluetooth) can supply the Web Bluetooth interface through `navigator.bluetooth`. No Bluetooth SDK import is required.

A field service team might want to add the current battery percentage to an inspection. Returning a plain object lets the workflow distinguish a valid zero from an unsuccessful read.

## Structure the workflow around the tap

Open the button’s click workflow and add [Custom JavaScript](https://docs.weweb.io/workflows/actions/custom-javascript.html) as its first action. Finish fetching the inspection record before enabling the button. The device request needs an active user gesture. If your workflow defers execution, check activation on the published page and move the call into a direct button event handler if necessary.

Copy the entire block, including the first `return`, into the Custom JavaScript action body. It returns a promise for an object. Check the resolved action result in your project before wiring any save request.

```javascript
return (async () => {
  if (!navigator.bluetooth?.requestDevice) return { ok: false, reason: 'unsupported' }
  let device
  try {
    device = await navigator.bluetooth.requestDevice({
      filters: [{ services: ['battery_service'] }]
    })
    const server = await device.gatt.connect()
    const service = await server.getPrimaryService('battery_service')
    const level = await service.getCharacteristic('battery_level')
    const value = await level.readValue()
    if (value.byteLength !== 1 || value.getUint8(0) > 100) {
      return { ok: false, reason: 'invalid' }
    }
    return { ok: true, percent: value.getUint8(0) }
  } catch (error) {
    return { ok: false, reason: error.name }
  } finally {
    device?.gatt?.disconnect()
  }
})()
```

## Branch on ok, then ask for confirmation

Use the preceding action result in the [WeWeb workflow](https://docs.weweb.io/workflows/intro-to-workflows.html). If `ok` is true, assign `percent` to a numeric variable and show a confirmation step. If false, clear the last candidate value and allow manual entry. Keep the result separate from a saved inspection until someone confirms it.

On a physical phone with a Battery Service accessory, test three cases. Cancel the chooser, read a device, then cancel again. The third attempt should leave no percentage available for submission. If the chooser never appears, check the installed build and whether a preceding action delayed the request.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the API when it is missing and preserves an existing browser implementation. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## Can you keep the existing no-code save workflow?

Keep its input contract explicit. A valid response can be `{ ok: true, percent: 0 }`. Branching on the percentage alone would send an empty battery down the failure path. Disable Save while the read is pending and clear the candidate when the active inspection changes.

[Compare with a direct HTML tap](https://blog.despia.com/html-web-bluetooth-ble-javascript) if the published workflow never opens a picker.

[Build a WeWeb mobile app with Despia](https://despia.com/) and test the confirmation step on a phone.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*