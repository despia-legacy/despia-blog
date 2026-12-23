---
title: "Build a Web Bluetooth Feature With Codex and Test It Without Hardware"
seoTitle: "Test Web Bluetooth for Mobile Apps with Codex"
seoDescription: "Test BLE battery parsing and disconnects with Codex. Use Despia documentation to plan a separate physical iOS and Android check."
datePublished: 2026-12-23T11:18:39.417Z
cuid: cmy01hsnd000108l572qwevt4
slug: codex-web-bluetooth-ble-tests
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e3741041-1b8b-4c20-870a-6958319c3e3b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e3741041-1b8b-4c20-870a-6958319c3e3b.png
tags: javascript, ios, android, bluetooth

---

**Codex can help you verify the JavaScript around a BLE connection before a device arrives.** It can exercise parsing, branching and disconnect logic against a fake peripheral. A passing test does not establish that a phone can discover or operate the real device.

## Ground the task in Despia’s API

If you use the [Codex CLI with MCP](https://developers.openai.com/codex/mcp/), add the public [Despia documentation server](https://setup.despia.com/mcp-server) in an environment where you are authorized to configure it.

```bash
codex mcp add despia --url https://setup.despia.com/mcp
```

Ask Codex to retrieve the Web Bluetooth guide, report its source URL and describe the restrictions before editing. If the lookup fails, supply the [Bluetooth reference](https://setup.despia.com/connectivity/web-bluetooth) directly. The connector retrieves documentation. Device access comes from the installed app.

## Give Codex a contract it can test

> Put selection in the click handler. Extract a function that accepts the chosen device. It must return a number from zero to 100 or report an error, and it must release the GATT connection after a failed read. Use the native Web Bluetooth method names. Do not import a Bluetooth SDK.

Save this standalone test as `battery.test.mjs` and run `node --test battery.test.mjs`. Once your implementation exists, import it in place of the example function.

```javascript
import test from 'node:test'
import assert from 'node:assert/strict'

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

for (const number of [0, 92, 255]) {
  test('reading ' + number, async () => {
    let closed = 0
    const level = { readValue: async () => new DataView(Uint8Array.of(number).buffer) }
    const service = { getCharacteristic: async () => level }
    const server = { getPrimaryService: async () => service }
    const device = { gatt: { connect: async () => server, disconnect: () => closed++ } }
    if (number > 100) await assert.rejects(readBattery(device), RangeError)
    else assert.equal(await readBattery(device), number)
    assert.equal(closed, 1)
  })
}

test('a failed read releases the connection', async () => {
  let closed = 0
  const level = { readValue: async () => { throw new Error('Link lost') } }
  const service = { getCharacteristic: async () => level }
  const server = { getPrimaryService: async () => service }
  const device = { gatt: { connect: async () => server, disconnect: () => closed++ } }
  await assert.rejects(readBattery(device), /Link lost/)
  assert.equal(closed, 1)
})
```

## Move from the test to a phone

Use `navigator.bluetooth.requestDevice({ filters: [{ services: ['battery_service'] }] })` directly in a tap handler. Catch cancellation before passing a selected device into `readBattery`. Have Codex test that a rejected picker never calls the reader. On a phone, verify permission denial, a known accessory and a disconnect during discovery. Record which steps actually ran.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## Which tests belong in a client acceptance report?

Separate the tests for the byte decoder, the picker and the physical read. A mocked peripheral can prove rejection of malformed payloads. To verify the actual connection, record the phone OS, installed build, accessory model and observed reading during a supervised test.

[See the Base44 equipment example](https://blog.despia.com/base44-native-bluetooth-ios-android) for a workflow where an operator reviews a reading before it is saved.

Use [the picker diagnostic checklist](https://blog.despia.com/claude-code-web-bluetooth-debugging) for a failing tap.

[Build your Codex web project with Despia](https://despia.com/) and run the hardware checks before client sign-off.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*