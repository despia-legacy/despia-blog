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

Take a borrowed equipment kit. A technician checks a battery in a storage room. The phone can obtain a result while a backend request fails. Treat “read” and “saved” as different states in your interface.

## Give Replit Agent two separate tasks

> Add a button that calls navigator.bluetooth.requestDevice directly on tap. Filter for battery_service. Connect to GATT, discover battery_service and battery_level, validate a single unsigned byte in the range 0 to 100 and disconnect in finally. Display the percentage locally. Do not send anything yet.

Use an accessory advertising the standard service. Compare the generated code with the [single-file HTML example](https://blog.despia.com/html-web-bluetooth-ble-javascript). Then ask for a separate authenticated Save action using your project’s existing access controls.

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

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## What counts as a completed inspection?

Have the server return a saved record ID as JSON for the first successful write and the same ID for a matching retry. This helper expects a JSON response. A 204 response has no body to parse. Keep the reading visible until the operator can see which record received it.

[Test the measurement logic with a fake peripheral](https://blog.despia.com/codex-web-bluetooth-ble-tests) before simulating a lost server response.

[Build a Replit mobile app with Despia](https://despia.com/) and verify one saved record per confirmed inspection. See [Replit mobile setup](https://setup.despia.com/platform-support/replit).

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*