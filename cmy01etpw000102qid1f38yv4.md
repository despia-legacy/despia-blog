---
title: "Wized and Webflow Bluetooth: Put a BLE Reading in the Data Store"
seoTitle: "Wized and Webflow BLE Battery Reads with Despia"
seoDescription: "Connect a Webflow button to a BLE device and display the result in Wized. Confirm the active record before saving a reading."
datePublished: 2026-12-23T11:16:20.843Z
cuid: cmy01etpw000102qid1f38yv4
slug: wized-webflow-ble-battery
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/da905185-e2e4-4dd1-a7ae-852893209592.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/da905185-e2e4-4dd1-a7ae-852893209592.png
tags: javascript, ios, android, bluetooth, webflow

---

**A Wized app can show a BLE reading in a Webflow design without loading a separate Bluetooth library.** Wized manages the displayed state. 

The Webflow button starts the native picker. Your handler reads the bytes and writes a number into Wized. Only a later save action needs to contact your backend. In a configured Despia build, [native iOS and Android Bluetooth](https://setup.despia.com/connectivity/web-bluetooth) can supply the Web Bluetooth interface through `navigator.bluetooth`. No Bluetooth SDK import is required.

## Create a local result before saving anything

In Wized, create variables named `ble_percent` and `ble_status`. Bind them to a value and a status label in your page. Give a real button the ID `read-ble` and set its type to button. Keep it outside a form submission flow. Publish the Webflow page with Wized installed.

In [Webflow footer code](https://help.webflow.com/hc/en-us/articles/33961357265299-Custom-code-in-head-and-body-tags), use the [Wized initialization queue and Data Store](https://docs.wized.com/javascript-api/). This expects a stable button in the document and a device advertising Battery Service.

```html
<script>
window.Wized = window.Wized || []
window.Wized.push((Wized) => {
  const button = document.getElementById('read-ble')
  if (!button) return
  const v = Wized.data.v
  button.onclick = async () => {
    let device
    button.disabled = true
    v.ble_percent = null
    v.ble_status = 'Choosing'
    try {
      if (!navigator.bluetooth?.requestDevice) {
        v.ble_status = 'Enter the reading manually'
        return
      }
      device = await navigator.bluetooth.requestDevice({
        filters: [{ services: ['battery_service'] }]
      })
      const server = await device.gatt.connect()
      const service = await server.getPrimaryService('battery_service')
      const level = await service.getCharacteristic('battery_level')
      const view = await level.readValue()
      if (view.byteLength !== 1 || view.getUint8(0) > 100) throw new RangeError()
      v.ble_percent = view.getUint8(0)
      v.ble_status = 'Review before saving'
    } catch {
      v.ble_status = 'No reading'
    } finally {
      device?.gatt?.disconnect()
      button.disabled = false
    }
  }
})
</script>
```

## Display the candidate without losing a zero reading

For a plain JavaScript output, add `<output id="ble-preview"></output>` beside the button. Put this helper inside the Wized callback after `const v = Wized.data.v`. Call `renderCandidate()` after each assignment to `v.ble_percent`. Both `null` and `undefined` mean there is no candidate. A numeric zero still displays as `0%`.

```javascript
function formatBattery(percent) {
  return percent == null ? 'No reading' : percent + '%'
}
function renderCandidate() {
  document.querySelector('#ble-preview').textContent = formatBattery(v.ble_percent)
}
```

## Why not open the picker from requestend?

A completed network request can arrive long after the click. Wized’s initialization callback should attach the button handler. The user’s tap should open the chooser. If you need to load a member profile first, finish loading it before enabling the button.

For a member portal, keep the selected record fixed while the reading is pending. If the member changes, discard the result. Bind a separate Confirm button to your authorized save request and verify that a canceled selection clears the old number. A zero-percent reading should still be visible.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the API when it is missing and preserves an existing browser implementation. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## Can two members safely share a checkout tablet?

Start a read for member A, then test what happens if the account changes before the chooser closes. Either block that change during the request or discard the result using a record check. The example assumes a stable record. Keep the server responsible for authorizing each save.

[Check the Webflow name filter](https://blog.despia.com/webflow-bluetooth-device-filter) if a compatible model is missing from the chooser.

If the project uses WeWeb instead, [return the result from a WeWeb action](https://blog.despia.com/weweb-native-bluetooth-workflow) rather than assigning Wized variables.

[Build a Wized mobile app with Despia](https://despia.com/) and test the shared-tablet workflow.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*