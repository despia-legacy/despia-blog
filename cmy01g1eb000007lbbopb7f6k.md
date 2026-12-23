---
title: "Add a Bluetooth Device Picker to a jQuery Web App Without Duplicate Prompts"
seoTitle: "jQuery Web Bluetooth for iOS and Android Forms"
seoDescription: "Add a BLE chooser to a jQuery work order form with Despia. Keep one click handler after AJAX updates and verify the selection."
datePublished: 2026-12-23T11:17:17.426Z
cuid: cmy01g1eb000007lbbopb7f6k
slug: jquery-web-bluetooth-device-picker
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b04603e7-00cb-4546-ae6b-16d9f9d401d2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b04603e7-00cb-4546-ae6b-16d9f9d401d2.png
tags: jquery, javascript, ios, android, bluetooth

---

**Put the Bluetooth click handler on a stable parent when jQuery replaces the contents of a form.** It can handle newly inserted buttons without binding another listener after every AJAX success.

Imagine a repair desk where operators reopen a work order several times. They need one chooser per click, a way to cancel and a clear indication that the selected tool still needs a connection test.

## Keep the selection local to the current button

Load jQuery before the following script. Put the code in a module or function so repeat initialization does not redeclare global constants. Keep `#workshop` on the page while replacing the inner form. Give each form a `<button type="button" class="pick-tool">Choose tool</button>` and an `<output>`. Replace the illustrative name prefix with the actual advertised prefix.

```javascript
const workshop = $('#workshop')
const selector = 'button.pick-tool'
workshop.off('click.despiaTool', selector)
  .on('click.despiaTool', selector, async function () {
    const button = $(this)
    const form = button.closest('form')
    const status = form.find('output').first()
    button.removeData('bleTool').prop('disabled', true)
    status.text('Choosing')
    try {
      const tool = await navigator.bluetooth.requestDevice({
        filters: [{ namePrefix: 'BenchTool' }],
        optionalServices: ['battery_service']
      })
      if (!this.isConnected || this.form !== form[0]) return
      button.data('bleTool', tool)
      status.text('Selected. Connection test pending.')
    } catch {
      status.text('No selection. Check Bluetooth support or try again.')
    } finally {
      button.prop('disabled', false)
    }
  })
```

The [delegated handler](https://api.jquery.com/on/) uses a normal function so `this` refers to the matched button. The event namespace lets you reinitialize the feature without removing unrelated click handlers. Use a module or initialize once to avoid redeclaring top-level constants.

## Add a separate verification step

Read `button.data('bleTool')` on the same button. If it is missing, ask the operator to select again. For a tool that supports Battery Service, connect with `await tool.gatt.connect()` and request `getPrimaryService('battery_service')` on that server. Disconnect in a finally block. Listing a service in `optionalServices` grants a route to request it, without guaranteeing that the tool implements it.

A tool’s display name is not a verified inventory identity. Keep it out of saved records until the operator checks the physical label. Replace the entire form on a work-order change so its button and local selection leave together.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## How much of a legacy work order screen must change?

Start with the persistent container and one form. Load three successive work orders, then tap once. Expect one chooser and a selection attached only to the active button. If your code reuses the same button between jobs, explicitly clear its stored selection when the job changes.

[Review the stale-result guard](https://blog.despia.com/htmx-web-bluetooth-swap) for a second example of handling partial page replacement.

[Bring your jQuery application to mobile with Despia](https://despia.com/) and pilot one work order.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*