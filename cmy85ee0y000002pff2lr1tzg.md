---
title: "Add Nearby Search to a v0 Android App With Despia"
seoTitle: "Add Nearby Search to a v0 Android App With Despia"
seoDescription: "Add nearby search to a v0 Android app with Despia. Request one approximate location after a tap, check its age and keep manual area selection available."
datePublished: 2026-12-29T03:30:00.000Z
cuid: cmy85ee0y000002pff2lr1tzg
slug: v0-android-approximate-location-nearby
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/3ccd2d79-d39b-4f8c-90ec-9ddc552d53c0.png
tags: javascript, mobile-development, v0

---

Does a store locator need the exact spot where a customer is standing? For a list of nearby branches you can ask for a single approximate location. The customer can still choose a city if they decline.

[Despia’s Android command](https://setup.despia.com/native-features/gps-location) asks for a coarse result even when a different feature has already obtained precise access. A browser’s low-accuracy preference alone doesn’t offer that guarantee.

Use the Google Play steps in the [v0 publishing guide](https://blog.despia.com/v0-web-app-to-ios-android) to try the location request on an Android phone.

## Set up the Android build

Open **Settings > Configuration > Usage Descriptions** in Studio V3. Fill in Location While Using and enable location support. For an approximate-only locator leave precise, always-on and background location off. On Android 10 and 11, Despia’s separate Nearby feature requires precise access when Local Network is configured. Review that setting before promising an approximate-only build. Install a fresh [Despia build](https://despia.com/) pointing to the [published v0 site](https://v0.app/docs/deployments).

## Read an approximate result

Here’s a shortened example of a successful response with fictional coordinates. The example uses only the fields needed to choose a broad search area.

```json
{
  "approximateLocationResult": {
    "status": "approximate",
    "latitude": 51.51,
    "longitude": -0.12
  }
}
```

`result.approximateLocationResult` gives you the object inside the response. Assign it to `area` and use `area.latitude` and `area.longitude`. Checking the status first avoids interpreting an unavailable location as a real coordinate. Zero is a valid coordinate, so avoid a simple truthiness test.

## Add a city selector that also works without GPS

For a v0 project using Next.js, run `npm install despia-native` in the web project. Create `app/branches/page.jsx` for this test. The store names and rectangles below are examples. They group nearby branches by area without sending a location to your server. They don’t calculate travel time or identify the nearest door.

```jsx
'use client'
import { useEffect, useState } from 'react'

const branches = [
  { id: 'l1', city: 'London', name: 'Market Square' },
  { id: 'l2', city: 'London', name: 'Riverside' },
  { id: 'm1', city: 'Manchester', name: 'Central Arcade' }
]

export default function Branches() {
  const [city, setCity] = useState('')
  const [selected, setSelected] = useState('')
  const [ready, setReady] = useState(false)
  const [busy, setBusy] = useState(false)
  const [notice, setNotice] = useState('Choose a city to begin.')
  useEffect(() => {
    setReady(window.despiaApproximateLocationAvailable === true)
  }, [])

  async function nearby() {
    if (busy || window.despiaApproximateLocationAvailable !== true) return
    setBusy(true)
    setNotice('Checking your area…')
    try {
      const { default: despia } = await import('despia-native')
      const result = await despia('preciselocation://approximate',
        ['approximateLocationResult'])
      const area = result?.approximateLocationResult
      if (area?.status !== 'approximate' || !Number.isFinite(area.latitude)
          || !Number.isFinite(area.longitude)) {
        setNotice('No area available. Choose a city below.')
        return
      }
      const { latitude: lat, longitude: lon } = area
      let match = ''
      if (lat >= 51.3 && lat <= 51.7 && lon >= -0.5 && lon <= 0.2) match = 'London'
      if (lat >= 53.3 && lat <= 53.7 && lon >= -2.5 && lon <= -2) match = 'Manchester'
      setCity(match)
      setSelected('')
      setNotice(match ? 'Approximate match. Confirm your branch.' : 'Choose a city below.')
    } catch {
      setNotice('Location unavailable. Choose a city below.')
    } finally {
      setBusy(false)
    }
  }

  return <main>
    <h1>Choose a branch</h1>
    {ready && <button type="button" disabled={busy} onClick={nearby}>Search nearby</button>}
    <p role="status">{notice}</p>
    <label>City
      <select value={city} disabled={busy} onChange={event => {
        setCity(event.target.value)
        setSelected('')
        setNotice('Choose your branch.')
      }}>
        <option value="">Select a city</option>
        <option>London</option><option>Manchester</option>
      </select>
    </label>
    <ul>{branches.filter(b => b.city === city).map(b => (
      <li key={b.id}><label>
        <input type="radio" name="branch" disabled={busy}
          checked={selected === b.id} onChange={() => setSelected(b.id)} />
        {b.name}
      </label></li>
    ))}</ul>
  </main>
}
```

## Follow the sample through the filter

The example latitude 51.51 lies between 51.3 and 51.7. The longitude −0.12 is inside the London interval. That sets `city` to London. The `filter` keeps two records and `map` renders two radio buttons. Neither is selected until the customer confirms a branch.

Open the browser preview and choose London manually. Select Riverside, then change to Manchester. Only Central Arcade should remain, with no stale selection. On a supported Android build, test after declining location access and after granting precise permission to another feature. The city picker should remain available when the request finishes. Never log raw coordinates for this test.

For production, replace the two illustrative rectangles with your actual service areas. Approximate coordinates can land on the other side of a boundary. Keep the full city list accessible even after a match.