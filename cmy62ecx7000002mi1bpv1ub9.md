---
title: "Add Android Health Connect to a Base44 Mobile App"
seoTitle: "Add Android Health Connect to a Base44 Mobile App"
seoDescription: "Read blood glucose records in a Base44 mobile app using Android Health Connect and Despia. Select read-only access and handle missing or empty data."
datePublished: 2026-12-27T16:30:00.000Z
cuid: cmy62ecx7000002mi1bpv1ub9
slug: base44-android-health-connect-blood-glucose
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d09ceee5-b6ff-4920-8591-e045725a014f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d09ceee5-b6ff-4920-8591-e045725a014f.png
tags: javascript, mobile-development, base44

---

If you’ve built a health dashboard in Base44, how do you show the blood glucose readings someone already has in Android Health Connect? You can use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-android-health-connect-blood-glucose&utm_content=home_1) to request access from your existing interface, read individual records and render them in a list with their timestamps and units.

This example reads records already stored in Health Connect when the user taps a button. It doesn’t connect to a sensor, collect data in the background or interpret the readings. We’ll start with fictional records so you can build the entire screen before testing on Android.

To install the Android build, follow the Google Play steps in the [Base44 publishing guide for iOS and Android](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## Configure the Android build

Use your deployed Base44 site as the Start URL for the Despia project. The [store files Base44 generates](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores) and the build you create in Despia have their own native configurations. Install the Despia build for this test.

1. In Studio, open **Addons → Health Data** and enable Health.
2. Enter a public HTTPS privacy policy URL. Leaving this blank excludes Health Connect from the Android build even if Apple Health works on iPhone.
3. Under **Select Android permissions**, choose **Read blood glucose**. This screen doesn’t require writes, background access or extended history.
4. Save, rebuild Android and install the result. Review the [Despia Health Connect setup and Google Play declarations](https://setup.despia.com/health-data/google-health) before distribution.

In your Base44 web project, add the NPM package `despia-native`. If you run the project locally, use `npm install despia-native`.

**Updating an existing app?** The named field requires a fresh V3 build with the December 28 Health update. Keep using the previous command and `healthkitResponse` for customers on older installations until they update. Publishing the Base44 website alone cannot add this support.

## Ask Base44 to add the readings to your dashboard

> Use Despia Docs if connected or read <https://setup.despia.com/health-data/google-health>. Find my existing dashboard and use despia-native to check Health Connect availability on Android. Request individual glucose records on tap using the unified health read command with raw=true and key=glucose. Display the timestamp and unit for each record. Keep sample data out of the installed view and exclude this screen from recording and analytics.

## Read the response one level at a time

Here’s the direct call inside an async click handler after importing `despia`. Use `raw=true` to keep the individual timestamps.

```javascript
const result = await despia(
  'health://read?value=HKQuantityTypeIdentifierBloodGlucose&raw=true&key=glucose',
  ['healthResponse']
)
```

The single-metric option `key=glucose` gives the returned list a short name. A shortened, fictional response looks like this.

```json
{
  "healthResponse": {
    "glucose": [
      {
        "startDate": "2026-12-23T12:41:42Z",
        "endDate": "2026-12-23T12:41:42Z",
        "value": 108,
        "unit": "mg/dL"
      },
      {
        "startDate": "2026-12-23T08:20:00Z",
        "endDate": "2026-12-23T08:20:00Z",
        "value": 102,
        "unit": "mg/dL"
      }
    ]
  }
}
```

`result.healthResponse` is an object. Read the list at `result.healthResponse.glucose`. Then `samples[0]?.value` reads one value and `samples.map(...)` renders all the records.

Use the unit attached to the sample. The Android bridge returns glucose in `mg/dL` even if it was originally recorded in another unit. Don’t convert the value twice. The first element of an arbitrary response is not necessarily the latest reading, so the example sorts a copy first.

## Build the Base44 readings panel

Save the sample JSON as `glucose-example.json` beside `GlucosePanel.jsx`. Create the following React component. The preview and native paths share the same rendering code. A failed native read never switches to sample measurements.

```jsx
import { useState } from 'react'
import despia from 'despia-native'
import example from './glucose-example.json'

const dateFormat = new Intl.DateTimeFormat(undefined, {
  dateStyle: 'medium', timeStyle: 'short'
})

export default function GlucosePanel({ demo = false }) {
  const [rows, setRows] = useState([])
  const [message, setMessage] = useState('')
  const [busy, setBusy] = useState(false)

  async function read() {
    if (busy) return
    setBusy(true)
    setRows([])
    setMessage('Loading readings…')
    try {
      let result
      if (demo) {
        result = example
      } else {
        const ua = navigator.userAgent.toLowerCase()
        if (!ua.includes('despia') || !ua.includes('android')) {
          setMessage('Open the installed Android app to read Health Connect.')
          return
        }
        const { healthConnectStatus: provider } = await despia(
          'healthconnect://status', ['healthConnectStatus']
        )
        if (!provider?.available) {
          setMessage(provider?.status === 'not_included'
            ? 'Health Connect is missing from this build.'
            : 'Health Connect is unavailable. Check your device settings.')
          return
        }
        result = await despia(
          'health://read?value=HKQuantityTypeIdentifierBloodGlucose&raw=true&key=glucose',
          ['healthResponse']
        )
      }
      const response = result?.healthResponse
      if (response?.error) throw new Error('Read failed')
      const samples = response?.glucose
      if (!Array.isArray(samples)) throw new Error('Missing records')
      const valid = samples.filter(s =>
        Number.isFinite(s?.value) && typeof s.unit === 'string' &&
        s.unit.length > 0 && Number.isFinite(Date.parse(s.startDate))
      )
      valid.sort((a, b) => Date.parse(b.startDate) - Date.parse(a.startDate))
      setRows(valid)
      setMessage(samples.length === 0
        ? 'No readings available. Check access and the time range.'
        : 'Showing ' + valid.length + ' of ' + samples.length + ' records')
    } catch {
      setMessage('Could not read records. Check access and try again.')
    } finally {
      setBusy(false)
    }
  }

  return (
    <section aria-labelledby="glucose-title">
      <h2 id="glucose-title">{demo ? 'Sample data only' : 'Blood glucose'}</h2>
      <button type="button" onClick={read} disabled={busy}>
        {busy ? 'Loading…' : demo ? 'Show sample readings' : 'Show readings'}
      </button>
      <p role="status">{message}</p>
      <ul>
        {rows.map((s, index) => (
          <li key={s.startDate + '-' + index}>
            <strong>{s.value} {s.unit}</strong>{' — '}
            <time dateTime={s.startDate}>
              {dateFormat.format(new Date(s.startDate))}
            </time>
          </li>
        ))}
      </ul>
    </section>
  )
}
```

Import the panel into your existing dashboard. Render `<GlucosePanel demo />` only on a development page. Tap **Show sample readings**. The status should show two of two records and the first line should show **108 mg/dL**, followed by the time in the phone’s local time zone.

On the installed Android app use `<GlucosePanel />`. Keep the component inside the signed-in view and unmount it on sign-out or account change. Avoid sending readings to analytics or logging the response. The sample keeps them in component state.

## Why does Health Connect return an empty array?

An empty array means this request returned no records. It can happen when access is missing. It does not establish a glucose value of zero.

In an async handler on the installed app, inspect the provider status separately.

```javascript
const { healthConnectStatus } = await despia(
  'healthconnect://status', ['healthConnectStatus']
)
const declared = healthConnectStatus.declared
const granted = healthConnectStatus.granted
```

`declared` lists the permissions compiled into the build. `granted` lists permissions available to the app. A provider can be available without granting this record type. If the permission is missing from the build, fix Studio and rebuild. If it was declared but declined, let the user choose whether to grant it from a settings screen.

## Test the states that can mislead users

- In the fixture, replace the array with `[]`. Expect the empty message and no rows.
- Remove the glucose field entirely. Expect the error state. A missing response and an empty response should look different.
- Reverse the example records. The newest timestamp should still appear first.
- On an authorized test device, compare a known record with Health Connect, then revoke access and request another read. The previous list should disappear immediately.

[Review the Android record and permission reference](https://setup.despia.com/health-data/google-health) and [configure your Base44 mobile app in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-android-health-connect-blood-glucose&utm_content=home_2).
