---
title: "Test a Base44 Android Home Screen Widget in Despia Staging"
seoTitle: "Test a Base44 Android Home Screen Widget in Despia Staging"
seoDescription: "Preview an Android home screen widget for Base44 in a Despia staging build. Serve an SVG, test refresh delays and check for stale data."
datePublished: 2026-12-28T17:30:00.000Z
cuid: cmy7jys7p000007jvbad7cux6
slug: base44-android-home-screen-widget-svg
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/0f43b624-4963-42be-a118-9391209f6556.png
tags: javascript, mobile-development, base44

---

**Android staging preview.** The current Despia guide documents this Android feature for staging. Use a fresh staging build with the target enabled to test the example below.

How would you show opening hours from your Base44 app on the Android home screen? You can point [Despia](https://despia.com/) at a small SVG served over HTTPS. The launcher displays the result, so the first thing to check is whether the endpoint works without an active browser session.

Start with a public status rather than private customer data. A widget can be visible to anyone looking at the home screen.

For the underlying app, [follow the Base44 guide to building for Android](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide). Keep this widget experiment separate from your production submission.

## Test a tiny status endpoint

Serve this at a public HTTPS path you control with `Content-Type: image/svg+xml`. You can host the endpoint separately if the Base44 route returns HTML.

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 140">
  <rect width="300" height="140" rx="20" fill="#12342a"/>
  <text x="20" y="78" font-size="30" fill="white">Open until 6</text>
</svg>
```

Open the address in a private browser window. It should render the green card without taking you through Base44 sign-in. If the first thing you see is the navigation bar of your web app, you probably pointed the widget at an HTML page.

## Turn a store record into a widget image

For a dynamic version, have your existing hours service calculate the current state in the store’s time zone. Include holidays in that calculation. Expose only a small public result. The example below uses a 24-hour clock and shows the local date so that yesterday’s image is recognizable.

```json
{
  "open": true,
  "closes": "18:00",
  "asOf": "2027-01-02 14:30"
}
```

`hours.open` controls the color and headline. `hours.closes` belongs to the current opening interval. `hours.asOf` is the time the data was checked. Don’t replace it with the viewer’s current clock on every render. That could make old data appear fresh.

Here’s a standalone Node.js test endpoint for a separate host. It does not require a Node process inside Base44. Save it as `widget.mjs` and run `node widget.mjs`. The local server demonstrates the conversion. The phone needs a publicly reachable HTTPS deployment.

```javascript
import { createServer } from 'node:http'

const hours = { open: true, closes: '18:00', asOf: '2027-01-02 14:30' }

createServer((request, response) => {
  const path = new URL(request.url, 'http://localhost').pathname
  if (path !== '/status.svg') {
    response.writeHead(404).end()
    return
  }
  if (typeof hours.open !== 'boolean' ||
      !/^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}$/.test(hours.asOf) ||
      (hours.open && !/^[0-9]{2}:[0-9]{2}$/.test(hours.closes))) {
    response.writeHead(503).end()
    return
  }
  const headline = hours.open ? 'Open until ' + hours.closes : 'Closed'
  const color = hours.open ? '#12342a' : '#3c3345'
  const svg = [
    '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 140">',
    '<rect width="300" height="140" rx="20" fill="' + color + '"/>',
    '<text x="18" y="40" fill="white" font-size="15">STORE HOURS</text>',
    '<text x="18" y="79" fill="white" font-size="27">' + headline + '</text>',
    '<text x="18" y="111" fill="white" font-size="14">As of ' + hours.asOf + '</text>',
    '</svg>'
  ].join('')
  response.writeHead(200, { 'Content-Type': 'image/svg+xml', 'Cache-Control': 'no-store' })
  response.end(svg)
}).listen(3000)
```

Open `http://localhost:3000/status.svg` on your development computer. Expect **Open until 18:00** above the timestamp. Change `open` to `false`, update the sample time and restart the test server. The card should now be purple and say **Closed**.

For live data, replace the fixed object with a fresh server-side read inside the request handler. Validate the date and time values with your scheduling logic. The example checks their display format only. If you add customer-supplied text, escape it for XML. Return an error when the source is unavailable instead of guessing that the store is open.

## Register the widget on Android

In **App > Targets > Home Widget**, enable the target, set the name and fallback image and install an Android staging build. Add `despia-native` through NPM. In a browser module after your app is ready, point the widget at your real endpoint.

```javascript
import despia from 'despia-native'
const ua = navigator.userAgent.toLowerCase()
if (ua.includes('despia') && ua.includes('android')) {
  despia('widget://https://example.com/status.svg?refresh=30')
}
```

Open the app and use the Android launcher’s widget picker. No entry? Check the installed build and target. A placeholder? Check whether your endpoint returns SVG without login.

[The refresh value](https://setup.despia.com/native-features/home-widgets) is a request in minutes. The documented Android periodic range is 15 to 10,080 minutes. Android can delay updates. On a test endpoint, change the status and timestamp together, then simulate a failed response. Android can keep displaying the last successful image. A visible timestamp helps the reader spot stale hours. Recheck the business hours when the customer actually places an order.