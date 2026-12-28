---
title: "Make QR Codes Easier to Scan in a Muse Code Mobile App"
seoTitle: "Make QR Codes Easier to Scan in a Muse Code Mobile App"
seoDescription: "Raise screen brightness for QR tickets in a Muse Code mobile app with Despia. Pick a display mode and restore normal behavior when the ticket closes."
datePublished: 2026-12-28T14:30:00.000Z
cuid: cmy7djia8000106li37qkd06x
slug: muse-code-qr-ticket-screen-brightness
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8ea5d059-f5ef-44b3-bab1-05aacfd94e53.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8ea5d059-f5ef-44b3-bab1-05aacfd94e53.png
tags: javascript, mobile-development, meta

---

You’ve added a QR ticket to your mobile app. It looks sharp on a desktop and disappears under the reflection of a station light. Before changing QR libraries, try making the ticket display easier for the reader to see.

[Despia’s screen controls](https://setup.despia.com/native-features/screen-brightness) let you choose between full brightness and keeping the current brightness while preventing the screen from dimming. They control the display. They don’t read a barcode through the camera.

To check the ticket at a real scanner, [take the Muse Code app from its web URL to iPhone and Android builds](https://blog.despia.com/meta-muse-code-web-app-to-ios-android) with Despia.

## Map every way to leave the ticket

In [Muse Code](https://dev.meta.ai/docs/muse-code), ask for the route that shows the ticket, its close button, back navigation and any automatic redirect after a ticket expires. A fix attached only to the close button can leave the next screen at full brightness.

## Wait for the QR image to load

For a small Vite React project, run `npm install despia-native`. Use two existing non-sensitive QR images in your public directory. Save the following list as `tickets.json` beside your component. The paths are test assets you provide. Despia doesn’t generate the QR image.

```json
[
  { "id": "out", "name": "Outbound ticket", "src": "/outbound.png" },
  { "id": "back", "name": "Return ticket", "src": "/return.png" }
]
```

`tickets[1].src` points to the return image. The code uses `ticket.id` as the React key so switching tickets starts a fresh loading state. A successful load for one ticket must never be treated as proof the next image is ready.

## Build the ticket view in React

Save this as `Tickets.jsx` and render `<Tickets />` on the test route. The app starts with a list. Only the ticket component owns the display mode. An image error, simulated expiry or route change should leave the phone under normal system control.

```jsx
import { useEffect, useState } from 'react'
import despia from 'despia-native'
import tickets from './tickets.json'

function Ticket({ ticket, close }) {
  const [state, setState] = useState('loading')
  const [bright, setBright] = useState(true)

  useEffect(() => {
    if (state !== 'ready' || !/despia/i.test(navigator.userAgent)) return
    function sync() {
      if (document.hidden) despia('scanningmode://off')
      else if (bright) despia('scanningmode://on')
      else despia('scanningmode://auto')
    }
    sync()
    document.addEventListener('visibilitychange', sync)
    return () => {
      document.removeEventListener('visibilitychange', sync)
      despia('scanningmode://off')
    }
  }, [state, bright])

  return <section>
    <h2>{ticket.name}</h2>
    {state !== 'expired' && state !== 'error' &&
      <img src={ticket.src} alt={ticket.name + ' QR code'}
        style={{ display: 'block', width: '100%', maxWidth: 360, height: 'auto' }}
        onLoad={() => setState('ready')} onError={() => setState('error')} />}
    <p role="status">{state}</p>
    {state === 'ready' && <label>
      <input type="checkbox" checked={bright} onChange={e => setBright(e.target.checked)} />
      Use full brightness
    </label>}
    <button type="button" onClick={close}>Close ticket</button>
    <button type="button" onClick={() => setState('expired')}>Simulate expiry</button>
  </section>
}

export default function Tickets() {
  const [current, setCurrent] = useState(null)
  if (current) return <Ticket key={current.id} ticket={current}
    close={() => setCurrent(null)} />
  return <ul>{tickets.map(ticket => <li key={ticket.id}>
    <button type="button" onClick={() => setCurrent(ticket)}>{ticket.name}</button>
  </li>)}</ul>
}
```

## Understand the three commands

| Screen state | Command | Expected behavior |
| --- | --- | --- |
| Image ready and full brightness selected | `scanningmode://on` | Bright display with dimming and automatic locking suppressed. |
| Image ready and full brightness cleared | `scanningmode://auto` | Keep current brightness and prevent dimming and automatic locking. |
| Ticket expires or closes | `scanningmode://off` | Normal system behavior resumes. |

React runs the effect cleanup when the state changes away from ready or the component unmounts. If your router hides old pages without unmounting them, pass in the actual route visibility too. A hidden tab inside your application can still be part of a visible browser document.

The simulated expiry only changes this preview. Use your real validation result to hide expired tickets. There is no scan-success response from these display commands. Test with an actual reader and verify the ticket independently.

## Run the test at low brightness

Install your [Despia build](https://despia.com/), lower the phone’s brightness manually and open the ticket. Close it with Back. Repeat with the close button and an expired test ticket.

If brightness stays high on just one route, give Muse that exact sequence. Ask for the missing teardown path before adding another brightness call. Also check a ticket that fails to load. An error page has no code to scan and should leave the display alone.