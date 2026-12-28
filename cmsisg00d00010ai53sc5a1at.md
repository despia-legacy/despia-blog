---
title: "App Works on iPhone but Not iPad? Here Is the Fix"
seoTitle: "App Works on iPhone but Not iPad? Here Is the Fix"
seoDescription: "Does your paywall work on iPhone but disappear on iPad? Check how your web app detects the Despia runtime and test the same purchase on both devices."
datePublished: 2026-08-07T10:14:42.460Z
cuid: cmsisg00d00010ai53sc5a1at
slug: app-works-on-iphone-but-not-ipad-here-is-the-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/97c1cf88-bf38-4711-80b1-c8335651f2b4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/97c1cf88-bf38-4711-80b1-c8335651f2b4.png
tags: ios, ios-app-development, ios-development, iosdevx

---

If your paywall opens on iPhone but the same button disappears on iPad, look at the condition that shows it. A check for the word `iPhone` can exclude iPad customers and still let an iPhone browser through. In [Despia](https://despia.com/), detect the installed runtime separately from the screen size.

To put the same build on an iPhone and iPad, follow the TestFlight steps in the [web app publishing guide](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## How do I tell whether it’s a device check?

Open the same account and subscription screen on both devices. Look for a condition like this in the web project.

```javascript
const isNativeApp = navigator.userAgent.includes('iPhone')
```

If the button is present but a tap fails, check the configured offering and store products before changing the layout. If the button is missing entirely, compare the condition above with the runtime check below.

## Show the native paywall on both devices

[Connect RevenueCat to Despia](https://setup.despia.com/payments/revenuecat/introduction), configure your current offering and paywall, then install a build with the integration. In your web project install the NPM package.

```bash
npm install despia-native
```

Place the mobile action next to your existing plan details. Keep your ordinary website experience available in the browser.

```html
<button type="button" id="nativePlans" hidden>View plans</button>
```

Run this in a client module after the button mounts. On a server-rendered site, keep the import and access to browser globals on the client.

```javascript
import despia from 'despia-native'

const plans = document.querySelector('#nativePlans')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
plans.hidden = !isDespia
plans.onclick = () => {
  if (isDespia) despia('revenuecat://launchPaywall')
}
```

This uses the current offering. If your app uses signed-in RevenueCat identities, keep your existing account setup and verify the customer before opening the paywall. The runtime check controls which button appears. It cannot authenticate a user, confirm a purchase or grant access.

## What should appear on each screen?

| Test | Expected result |
| --- | --- |
| iPhone with the configured Despia build | View plans opens the native paywall |
| iPad in portrait, landscape and split view | The same action remains reachable at each width |
| Website in Safari | The mobile button stays hidden |
| Customer dismisses the paywall | Their previous access remains unchanged |

If the runtime check succeeds but the button still disappears, inspect your responsive layout. Temporarily remove the media query around the plan card in development. Check whether a fixed bottom bar covers the action and whether the card can scroll when the keyboard is open.

After a sandbox purchase, verify the active entitlement using the [RevenueCat reference](https://setup.despia.com/payments/revenuecat/reference). Repeat after relaunch on the same account. If the price or product is missing, check the offering, product identifiers and storefront before submitting the next build.
