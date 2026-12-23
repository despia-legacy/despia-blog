---
title: "Laravel and Bluetooth: Read a BLE Sensor Into a Blade Form"
seoTitle: "Laravel Bluetooth for iOS and Android with Blade"
seoDescription: "Read a BLE sensor into a Laravel inspection form with Despia. Keep manual entry, confirmation and server validation."
datePublished: 2026-12-23T11:17:23.158Z
cuid: cmy01g5tm000008kzdysa14l9
slug: laravel-blade-web-bluetooth
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1f214be5-9353-4d79-af4c-2d05346fae1b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1f214be5-9353-4d79-af4c-2d05346fae1b.png
tags: laravel, javascript, ios, android, bluetooth

---

**A Laravel controller on a remote host cannot open the picker on a customer’s phone.** Let Blade render the inspection form, JavaScript request the accessory and Laravel handle the authenticated submission.

A practical boundary is an editable battery percentage. Technicians can type it when hardware is unavailable or fill it from a matching BLE device. The value only leaves the phone after they press Save.

## Render a normal form first

Assume your application already has an authorized inspection route named `inspections.store` and a server-provided `$asset`.

```blade
<form method="POST" action="{{ route('inspections.store', $asset) }}">
  @csrf
  <label>Battery %
    <input name="battery" type="number" min="0" max="100" required>
  </label>
  <button type="button" id="read-cell">Read from device</button>
  <output aria-live="polite"></output>
  <button type="submit">Save inspection</button>
</form>
```

## Load the reader in your Vite entry

Add this to your [Laravel Vite](https://laravel.com/docs/12.x/vite) JavaScript entry for a single form rendered on page load. Use an accessory advertising the standard Battery Service.

```javascript
const button = document.querySelector('#read-cell')
if (button) button.onclick = async () => {
  const form = button.form
  const field = form.elements.namedItem('battery')
  const note = form.querySelector('output')
  const save = form.querySelector('[type="submit"]')
  let device
  field.readOnly = button.disabled = save.disabled = true
  field.value = ''
  note.textContent = 'Reading'
  try {
    device = await navigator.bluetooth.requestDevice({
      filters: [{ services: ['battery_service'] }]
    })
    const server = await device.gatt.connect()
    const service = await server.getPrimaryService('battery_service')
    const battery = await service.getCharacteristic('battery_level')
    const value = await battery.readValue()
    if (value.byteLength !== 1 || value.getUint8(0) > 100) throw new RangeError()
    field.value = String(value.getUint8(0))
    note.textContent = 'Check the equipment label before saving'
  } catch {
    note.textContent = 'Enter a value manually or try again'
  } finally {
    device?.gatt?.disconnect()
    field.readOnly = button.disabled = save.disabled = false
  }
}
```

## Validate again on the server

Authorize access to the route’s asset and validate the submitted field with `$request->validate(['battery' => 'required|integer|between:0,100'])`. Keep CSRF protection on the web route. A value supplied by JavaScript is still client input. Do not use it as proof that a specific device was present.

Test a zero reading, a value above 100 and an expired session. Also check that pressing Read alone creates no database row. If Livewire replaces your form, review the listener lifetime before reusing this one-time binding.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

## How should a field team handle manual overrides?

If the distinction matters for reporting, keep the measured candidate separate from the editable value and ask for a reason when they differ. Store who confirmed the result. Client-supplied metadata cannot establish the physical origin of the reading.

[Handle a replaced inspection form](https://blog.despia.com/htmx-web-bluetooth-swap) if the site loads the next job without a full page reload.

For older pages that load forms through AJAX, use [a delegated jQuery picker](https://blog.despia.com/jquery-web-bluetooth-device-picker) instead of binding a new listener on each response.

[Build a Laravel mobile app with Despia](https://despia.com/) and verify the complete inspection flow.

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*