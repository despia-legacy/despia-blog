---
title: "How to Get Native Bluetooth in a WebView Mobile App on iOS and Android"
seoTitle: "Native Bluetooth in a WebView Mobile App on iOS and Android"
seoDescription: "Add native Bluetooth in a WebView mobile app with Despia. Test a real BLE connection on iOS and Android with one HTML file and no Bluetooth SDK import."
datePublished: 2026-12-23T11:16:04.625Z
cuid: cmy01eh7w000002mhbte66ykh
slug: html-web-bluetooth-ble-javascript
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fb8d046f-fa65-4e25-b0a4-72132b6c8764.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/fb8d046f-fa65-4e25-b0a4-72132b6c8764.png
tags: javascript, ios, html, android, bluetooth

---

Your Bluetooth button works on a laptop. You put the same page inside a WebView wrapper, open it on an iPhone and find that `navigator.bluetooth` is missing. **Despia lets you keep the web page and ship a mobile app with native Bluetooth on iOS and Android.**

## Can I fix a missing Bluetooth API with a script tag?

A script can give your page a JavaScript function. Something on the phone still has to ask for permission, discover nearby accessories and connect to the one the user chooses. If the current WebView app has no native implementation for that work, a CDN script alone cannot supply it.

That’s the part Despia adds. Your site runs in WKWebView on iOS and a Chromium-based WebView on Android. In a Bluetooth-enabled build, Despia supplies the Web Bluetooth interface on the configured HTTPS main page when the engine lacks it. An existing browser implementation stays in place.

**Web Bluetooth is the API you write against. Native Bluetooth is how Despia carries out the work.** The same JavaScript can open a native picker, connect to an accessory and receive the bytes it returns. No Bluetooth npm package, URL scheme or separate Swift and Kotlin implementations are required from you.

## What if I already shipped a WebView wrapper?

If you own its native source, you can implement BLE in both projects and expose the operations to JavaScript yourself. That gives you control over the native code and its maintenance.

With Despia, point a project at your existing HTTPS site, turn on **Addons → Bluetooth**, set an iOS permission message and install a fresh build. Your web app stays the source of truth. You can [export the Xcode and Android Studio projects](https://setup.despia.com/introduction) if you later need to maintain the native side yourself.

A website deployment cannot retrofit Bluetooth into an old binary. If you are replacing an app already in the stores, [check your app identifiers and signing access](https://setup.despia.com/lovable/ownership) before planning the update.

## One HTML file tells you how far the phone gets

Save this as `battery.html` and serve it on the configured HTTPS origin. Open it directly in the installed app on a physical phone. Choose an accessory that advertises Battery Service (`0x180F`) and exposes a readable Battery Level (`0x2A19`).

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

If the accessory returns the byte `0x55`, the screen shows 85%. The 20% warning is a decision in your HTML. You can change that threshold in the next web deployment without changing the native Bluetooth implementation.

## The last message tells you what to fix

| Last step | What to check |
| --- | --- |
| Check HTTPS and Bluetooth support | Confirm the installed build includes Bluetooth. Compare the final origin after login and open the page outside any iframe. |
| Choose device | Start directly from a tap. Check permissions and confirm the accessory advertises the service in the filter. |
| Connect | Wake the accessory and check whether another phone is holding its connection. |
| Find Battery Level | Check the characteristic UUID against the device manual. |
| Read percentage | The example expects exactly one byte from 0 to 100. A custom sensor may use a different format. |

Android 12 and later ask for Nearby devices. Earlier Android versions require fine location permission in the build and may need Location Services enabled. On iOS, if the API disappears when incoming links are enabled, [Despia’s troubleshooting guidance](https://setup.despia.com/connectivity/web-bluetooth#enable-bluetooth) calls for a fresh V3 staging build.

The phone acts as a BLE central. This covers foreground operations such as [reading a gauge in React](https://blog.despia.com/react-web-bluetooth-gatt-reconnect) or [printing a label from Lovable](https://blog.despia.com/lovable-bluetooth-label-printer-ios-android). A Bluetooth Classic printer or an unattended background tracker has different requirements.

## Test your WebView mobile app with one accessory

[Check the supported Bluetooth operations](https://setup.despia.com/connectivity/web-bluetooth) and [build with Despia](https://despia.com/). Start with the same HTTPS page and the same accessory on both phones.