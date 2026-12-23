---
title: "Replit Bluetooth Apps: Read the Sensor on the Phone, Save on the Server"
seoTitle: "Replit Web Bluetooth Apps for iOS and Android"
seoDescription: "Read a BLE sensor on a phone and save a confirmed result to Replit. Handle a lost response without duplicating an inspection."
datePublished: 2026-12-23T11:18:33.983Z
cuid: cmy01hogu000002qcfc3w7s6l
slug: replit-web-bluetooth-phone-server
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9d69902f-2a7d-47c4-b6c6-ad5ac1bad1da.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9d69902f-2a7d-47c4-b6c6-ad5ac1bad1da.png
tags: javascript, ios, android, bluetooth, replit

---

**A hosted Replit server cannot use the customer’s phone radio directly.** Put the Bluetooth call in the page the phone opens. Send your backend only the measurement the user has agreed to save.

Your deployed client can ask the phone to read a sensor even when the next HTTP save fails. Keep the radio operation separate from the database transaction. In a configured Despia build, [native iOS and Android Bluetooth](https://setup.despia.com/connectivity/web-bluetooth) can supply the Web Bluetooth interface through `navigator.bluetooth`. No Bluetooth SDK import is required.

Take a borrowed equipment kit. A technician checks a battery in a storage room. The phone can obtain a result while a backend request fails. Treat “read” and “saved” as different states in your interface.

## Give Replit Agent two separate tasks

> Add a button that calls navigator.bluetooth.requestDevice directly on tap. Filter for battery_service. Connect to GATT, discover battery_service and battery_level, validate a single unsigned byte in the range 0 to 100 and disconnect in finally. Display the percentage locally. Do not send anything yet.

Use an accessory advertising the standard service. Compare the generated code with the [single-file HTML example](https://blog.despia.com/html-web-bluetooth-ble-javascript). Then ask for a separate authenticated Save action using your project’s existing access controls.

## Copy a standalone reader into your published site

Place this HTML on the configured HTTPS origin. Use a device advertising Battery Service. The reader owns the connection and closes it in `finally`. It shows a local result only. For the Save action, keep the returned number with the current inspection and have the operator confirm it before calling the helper below.

```html
<button type="button" id="ble-test">Read battery</button>
<output id="ble-result" aria-live="polite"></output>
<script>
async function readBattery(device) {
  try {
    const server = await device.gatt.connect()
    const service = await server.getPrimaryService('battery_service')
    const level = await service.getCharacteristic('battery_level')
    const bytes = await level.readValue()
    if (bytes.byteLength !== 1 || bytes.getUint8(0) > 100) throw new RangeError()
    return bytes.getUint8(0)
  } finally {
    device.gatt.disconnect()
  }
}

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
      step = 'Read battery'
      const percent = await readBattery(device)
      result.textContent = percent + '%'
    } catch (error) {
      result.textContent = step + ' · ' + error.name
    } finally {
      button.disabled = false
    }
  }
}
</script>
```

## Retry a save without taking another measurement

This client helper assumes you implemented a same-origin endpoint. Pass it the same unique operation ID on each retry of one confirmed reading. Generate a new ID for a new reading.

```javascript
async function saveReading(assetId, percent, operationId) {
  if (!Number.isInteger(percent) || percent < 0 || percent > 100) {
    throw new RangeError('Invalid battery percentage')
  }
  const response = await fetch('/api/inspections', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ assetId, percent, operationId })
  })
  if (!response.ok) throw new Error('Save not confirmed')
  return response.json()
}
```

Integrate the authentication and CSRF controls your backend requires. Verify account access to the asset, validate the percentage again and enforce a unique operation ID per account in storage. A repeated request with different data should be rejected. The client alone cannot prevent duplicates.

## Test the published app

[Replit publishing](https://docs.replit.com/cloud-services/deployments/about-deployments) creates a separate running version of the project. Publish the changes and configure its stable HTTPS address in Studio. Verify the app loads the new version before diagnosing Bluetooth.

Simulate a response lost after a successful database write. Retry with the same operation ID and verify one record exists. Keep accessory names and identifiers out of the request unless the product requires them.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the API when it is missing and preserves an existing browser implementation. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## What counts as a completed inspection?

Have the server return a saved record ID as JSON for the first successful write and the same ID for a matching retry. This helper expects a JSON response. A 204 response has no body to parse. Keep the reading visible until the operator can see which record received it.

[Test the measurement logic with a fake peripheral](https://blog.despia.com/codex-web-bluetooth-ble-tests) before simulating a lost server response.

[Build a Replit mobile app with Despia](https://despia.com/) and verify one saved record per confirmed inspection. See [Replit mobile setup](https://setup.despia.com/platform-support/replit).

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*