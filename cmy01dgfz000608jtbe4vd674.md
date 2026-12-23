---
title: "How to Add Native Bluetooth to Your Lovable Mobile App"
seoTitle: "Native Bluetooth in a Lovable Mobile App with Despia"
seoDescription: "Add native Bluetooth in a Lovable mobile app with Despia. Connect a BLE label printer on iOS and Android and keep your existing order and label screens."
datePublished: 2026-12-23T11:15:16.965Z
cuid: cmy01dgfz000608jtbe4vd674
slug: lovable-bluetooth-label-printer-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5c1d33db-4d12-4d7d-90af-aba2c51bcfcb.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5c1d33db-4d12-4d7d-90af-aba2c51bcfcb.png
tags: javascript, ios, android, bluetooth, lovable

---

You can now add **native Bluetooth to your Lovable mobile app** and print labels on iPhone and Android. With Despia, the operator can open an order, choose a nearby BLE printer and print from the label designer you already built in Lovable. Change the barcode layout in Lovable and both installed apps can load the updated design.

## Can I keep my Lovable web app?

Yes. [Lovable’s mobile builder](https://docs.lovable.dev/features/mobile-apps) uses Expo and React Native. That makes sense if you want a separate mobile interface. For a working web label designer, we’d keep the designer and add native Bluetooth to the app that runs it.

Despia builds iOS and Android apps from your published Lovable URL. The page calls `navigator.bluetooth.requestDevice()`. Where the web engine lacks the API, Despia supplies the native picker, BLE connection and characteristic writes behind that JavaScript interface. You don’t install a Bluetooth package in Lovable.

## Which Bluetooth printers work?

[Despia documents a REEKON P1L printing labels on both platforms](https://setup.despia.com/connectivity/web-bluetooth#check-a-printer-connection) with an app that implements its protocol. That last detail matters. The phone can deliver bytes to a printer and still produce a blank label if the bytes are in the wrong format.

Before you order hardware, get the BLE service UUID, write characteristic UUID, packet limit and label protocol from the manufacturer. A Bluetooth Classic-only printer needs a different integration.

## Give Lovable a connection test before asking it to print

Connect the published HTTPS URL in Despia Studio. Enable **Addons → Bluetooth**, add a purpose message for iOS and install fresh builds on physical phones. Use the order screen in the installed app. A Lovable editor preview cannot demonstrate the native picker.

Here’s the prompt we’d use with the printer manual attached.

> Keep the existing label preview. Add a Check printer button beside Print. Use the service and characteristic from the manufacturer’s BLE guide. If either is missing, ask me for it. Show the supported write modes before sending any print data. Keep Print disabled until we have a working encoder for this printer.

Save this as `printer.js`. The picker filter assumes the printer advertises the service. Use the full UUID strings from the manual.

```javascript
async function choosePrinter(serviceId, writeId) {
  if (!navigator.bluetooth?.requestDevice) throw new Error('BLE unavailable')
  const device = await navigator.bluetooth.requestDevice({
    filters: [{ services: [serviceId] }]
  })
  try {
    const server = await device.gatt.connect()
    const service = await server.getPrimaryService(serviceId)
    return { device, output: await service.getCharacteristic(writeId) }
  } catch (error) {
    device.gatt?.disconnect()
    throw error
  }
}

async function sendLabel(output, packets, limit) {
  if (!Number.isInteger(limit) || limit < 1 || !packets.length ||
      packets.some(p => !(p instanceof Uint8Array) || !p.length || p.length > limit)) {
    throw new Error('Check packet framing and printer limits')
  }
  for (const packet of packets) {
    if (output.properties.write) await output.writeValueWithResponse(packet)
    else if (output.properties.writeWithoutResponse) {
      await output.writeValueWithoutResponse(packet)
    } else throw new Error('This characteristic cannot accept writes')
  }
}

export { choosePrinter, sendLabel }
```

To try the connection independently, serve this as `check.html` beside `printer.js` on the configured origin. It sends no print data.

```html
<form id="printer-check">
  <label>Service UUID <input name="service" required></label>
  <label>Write characteristic UUID <input name="outputId" required></label>
  <button type="submit">Check printer</button>
  <output aria-live="polite"></output>
</form>
<script type="module">
import { choosePrinter } from './printer.js'
const form = document.querySelector('#printer-check')
const button = form.querySelector('button')
const result = form.querySelector('output')
form.onsubmit = async event => {
  event.preventDefault()
  if (button.disabled) return
  let printer
  button.disabled = true
  result.textContent = 'Checking…'
  try {
    printer = await choosePrinter(
      form.elements.service.value.trim(),
      form.elements.outputId.value.trim()
    )
    const p = printer.output.properties
    const modes = []
    if (p.write) modes.push('with response')
    if (p.writeWithoutResponse) modes.push('without response')
    result.textContent = modes.length
      ? 'Writable ' + modes.join(' and ')
      : 'No supported write mode'
  } catch (error) {
    result.textContent = 'Printer check failed · ' + error.name
  } finally {
    printer?.device.gatt.disconnect()
    button.disabled = false
  }
}
</script>
```

## Why did the write succeed but the label never came out?

The connection test tells you which writes are available. For the actual Print action, call `choosePrinter` from a tap, then pass its `output` to `sendLabel(output, packets, limit)` with the encoded `Uint8Array` packets and the vendor’s limit in bytes. Close the connection in a `finally` block after the job or keep it for the next order while the page stays open.

The helper prefers writes with a response. Follow the manual if your printer requires a different mode, a pause or an acknowledgment between packets. A write without response only confirms local submission. Inspect the first label and scan the barcode before printing a batch. If the connection drops after a write, check the roll before retrying the order.

Once that works, you can change the label layout in Lovable and [ship the web update](https://blog.despia.com/lovable-ota-updates) without rebuilding the Bluetooth integration.

## Print your first label from Lovable

[Connect your Lovable project to Despia](https://setup.despia.com/lovable/how-it-works) and [build your mobile app](https://despia.com/). Start with the printer and label stock your team actually uses.