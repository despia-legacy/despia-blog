---
title: "Web Bluetooth in Plain HTML: Read a BLE Battery Without npm"
seoTitle: "Web Bluetooth HTML Example for iPhone and Android"
seoDescription: "Read a BLE battery in plain JavaScript with Despia. Test the device picker, GATT connection and characteristic without npm."
datePublished: 2026-12-23T11:16:04.625Z
cuid: cmy01eh7w000002mhbte66ykh
slug: html-web-bluetooth-ble-javascript
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fb8d046f-fa65-4e25-b0a4-72132b6c8764.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fb8d046f-fa65-4e25-b0a4-72132b6c8764.png
tags: javascript, ios, html, android, bluetooth

---

**You can test Web Bluetooth with one HTML file.** Publish this file on your configured HTTPS host. In a Bluetooth-enabled Despia build, use `navigator.bluetooth` from a tap. You can skip npm, UMD and ES module imports for this feature.

Choose an accessory that advertises Battery Service (0x180F) and exposes a readable Battery Level (0x2A19). The first number identifies a group of features. The second identifies the value to read within that group.

## Is this Web Bluetooth or native Bluetooth?

**Web Bluetooth is the JavaScript interface. Despia can supply the native iOS or Android implementation behind it.** In a Bluetooth-enabled build, Despia makes the API available to the configured HTTPS main page when the web engine lacks it. If the engine already implements Web Bluetooth, Despia preserves that implementation. Testing for `navigator.bluetooth` alone cannot identify the provider.

| Your JavaScript | What happens when Despia supplies the API |
| --- | --- |
| `requestDevice()` in a tap handler | The phone presents a native picker for matching accessories and handles permission as needed. |
| `device.gatt.connect()` | The phone acts as the BLE central and connects to the selected accessory. |
| `getPrimaryService()` and `getCharacteristic()` | The app locates a service and a value exposed by that accessory. |
| `readValue()` | Your code gets a `DataView` containing the bytes read from the device. |
| `disconnect()` | The example releases its connection after the read. |

For Battery Level, a single byte of `0x55` means 85%. The same byte in a vendor-specific service might mean something else. The manufacturer defines that format.

## Prepare the phone before you paste the example

In Despia Studio, enable **Addons → Bluetooth**, set a specific iOS permission message and install a fresh build. Save the following as `battery.html` on the configured HTTPS origin. Open it directly in the installed app, in the foreground, on a physical phone. An iframe or a local file cannot exercise Despia’s integration. Android 12 and later use Nearby devices permission. Earlier Android versions need fine location permission in the build and may need Location Services enabled. See [Despia’s Bluetooth setup](https://setup.despia.com/connectivity/web-bluetooth).

## A single page that reports the failing step

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>BLE battery test</title>
<button type="button" id="read">Read battery</button>
<output id="status" aria-live="polite">Ready</output>
<script>
const read = document.querySelector('#read')
const statusBox = document.querySelector('#status')
read.onclick = async () => {
  if (!window.isSecureContext || !navigator.bluetooth?.requestDevice) {
    statusBox.textContent = 'Check HTTPS and Bluetooth support'
    return
  }
  let device
  let step = 'Choose device'
  read.disabled = true
  statusBox.textContent = step
  try {
    device = await navigator.bluetooth.requestDevice({
      filters: [{ services: [0x180f] }]
    })
    step = 'Connect'
    const server = await device.gatt.connect()
    step = 'Find Battery Service'
    const service = await server.getPrimaryService(0x180f)
    step = 'Find Battery Level'
    const characteristic = await service.getCharacteristic(0x2a19)
    step = 'Read percentage'
    const view = await characteristic.readValue()
    if (view.byteLength !== 1 || view.getUint8(0) > 100) throw new RangeError()
    const percent = view.getUint8(0)
    statusBox.textContent = percent + '%' +
      (percent <= 20 ? ' · Low battery' : '')
  } catch (error) {
    statusBox.textContent = step + ' · ' + error.name
  } finally {
    device?.gatt?.disconnect()
    read.disabled = false
  }
}
</script>
</html>
```

## What should the output show?

A reading of 15 shows `15% · Low battery`. The 20% threshold is a UI choice in this example. It does not come from the operating system. Zero is a valid reading. A two-byte payload or a number above 100 produces `Read percentage · RangeError`.

If selection fails, check the tap, permissions and advertisement first. If the error starts with `Find Battery Level`, the device already connected. Check its characteristic list before changing the app’s domain. Despia supports foreground BLE central operations. Bluetooth Classic and continuous background tracking need a different approach.

## The picker is empty. Should I change the filter?

A peripheral may expose Battery Service after connection without advertising it. If the vendor confirms a name prefix, try `filters: [{ namePrefix: 'YourVendor' }]` with `optionalServices: [0x180f]` in the same options object. Replace the prefix. [MDN explains how service access follows the request](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/requestDevice).

If discovery works but the reading fails, check whether this characteristic supports a read. A one-byte battery percentage is specific to this example. Do not use that decoder for a multibyte temperature or weight measurement.


## What should a hardware vendor demonstrate?

Ask for a live read on the accessory you plan to ship. Record the advertised service, the readable characteristic and the expected byte format. The example accepts one byte from 0 to 100. A temperature probe with a different payload needs its own decoder, even if discovery succeeds.



[Build an iOS and Android app from your HTML with Despia](https://despia.com/) and repeat the test on both phones. Follow the [iOS build guide](https://setup.despia.com/deployment/apple-ios/automatic) and [Android build guide](https://setup.despia.com/deployment/google-android/automatic).

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*