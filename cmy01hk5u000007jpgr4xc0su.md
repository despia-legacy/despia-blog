---
title: "Webflow Bluetooth: Filter Nearby BLE Accessories by Product Name"
seoTitle: "Webflow Web Bluetooth Filters for iOS and Android"
seoDescription: "Use Webflow custom code to narrow a BLE picker by product prefix, allow a service and diagnose missing accessories without a Bluetooth library."
datePublished: 2026-12-23T11:18:28.397Z
cuid: cmy01hk5u000007jpgr4xc0su
slug: webflow-bluetooth-device-filter
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/217b7814-b235-42a6-b36d-9d69b885eba2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/217b7814-b235-42a6-b36d-9d69b885eba2.png
tags: javascript, ios, android, bluetooth, webflow

---

**A Webflow product page can offer a “Check my accessory” button that filters nearby BLE devices by advertised name.** If you later want to read a service, declare it in the picker options. A product name on its own does not grant access to every characteristic.

Suppose you sell two versions of a sensor. Both advertise a recognizable prefix but only one advertises the standard Battery Service. A service filter can hide the second device even if that device exposes the service after connection.

## Add the controls in Webflow

Place the button and output in a Code Embed on the product page, or assign their IDs to equivalent elements already on the page. Use each ID once. Verify your role and plan allow [custom scripts in Webflow](https://help.webflow.com/hc/en-us/articles/33961357265299-Custom-code-in-head-and-body-tags). Place only the script block in the page’s Before body tag field and publish. Replace `DemoSense` with the actual prefix.

```html
<button type="button" id="check-product">Check my accessory</button>
<output id="product-status"></output>
<script>
const checkProduct = document.getElementById('check-product')
const productStatus = document.getElementById('product-status')
checkProduct.onclick = async () => {
  let device
  checkProduct.disabled = true
  productStatus.textContent = 'Checking'
  try {
    device = await navigator.bluetooth.requestDevice({
      filters: [{ namePrefix: 'DemoSense' }],
      optionalServices: ['battery_service']
    })
    const server = await device.gatt.connect()
    await server.getPrimaryService('battery_service')
    productStatus.textContent = 'Battery Service found'
  } catch {
    productStatus.textContent = 'Could not confirm the service'
  } finally {
    device?.gatt?.disconnect()
    checkProduct.disabled = false
  }
}
</script>
```

## What did the check prove?

A success means the chosen device exposed Battery Service. It says nothing about the power level or whether a different, vendor-specific feature works. For a read, discover `battery_level` and call `readValue()`. For a proprietary sensor use the manufacturer’s service UUID.

If the picker is empty, compare the advertised local name with your marketing name. Try a known-good unit. Some phones omit advertising fields, and another app may already hold the connection. A matching prefix cannot establish authenticity or ownership.

For a member portal that needs to store a reading, see the [Wized workflow](https://blog.despia.com/wized-webflow-ble-battery).


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

[Bring a Webflow product experience to mobile with Despia](https://despia.com/)

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*