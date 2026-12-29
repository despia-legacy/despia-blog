---
title: "React In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "React In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Keep a React mobile app in sync with RevenueCat using Despia. Read active entitlements, show plan status and test a route change during a pending request."
datePublished: 2026-07-05T11:36:42.094Z
cuid: cmr7puc0q000009kvhm7l3dwl
slug: react-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/88ca13a7-882b-47f9-9cbf-52a897e543f3.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/88ca13a7-882b-47f9-9cbf-52a897e543f3.png
tags: reactjs, webview, mobile-app, webtoapp, react-web

---

When a React paywall works on the first visit but stops updating after navigation, check which component owns the RevenueCat callback. In a Despia build, you can request paid access information without waiting for a webhook to update your database.

Keep your React backend in place as you [build and submit the iOS and Android apps](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app) with Despia.

## Can a React remount open checkout twice?

In development, mount the plan selector, leave it and return before tapping Upgrade. Check that the paywall opens once on the tap. Opening it during render or mount can start a purchase flow without a new user action.

Follow the [NPM installation and paywall example](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check) in the React client. Keep the SDK import at module scope and the paywall request in the event that opens checkout.

## Avoid stale React state after a purchase

Keep one owner for the global callback. Register it in browser code before requesting the customer. If you attach it in a React effect, clean up only your own handler on unmount. Test development remounts and navigation back to the paywall.

## Show the current plan from a persistent React component

Install the NPM package with `npm install despia-native`. Put this component in the signed-in mobile layout above your changing routes. Use it after RevenueCat has the correct account identity. The effect owns the listener. A tap starts the read, so a development remount won’t open checkout.

```javascript
import { createElement, useEffect, useState } from 'react'
import despia from 'despia-native'

export default function PlanStatus() {
  const [label, setLabel] = useState('Check plan')
  const [mobile, setMobile] = useState(false)

  useEffect(() => {
    const isDespia = navigator.userAgent.toLowerCase().includes('despia')
    if (!isDespia) return
    const receive = customer => {
      const ids = customer?.entitlements?.active
      setLabel(customer?.ok && Array.isArray(ids)
        ? (ids.includes('premium') ? 'Premium' : 'Free')
        : 'Unable to load plan. Retry')
    }
    window.onRevenueCatCustomer = receive
    setMobile(true)
    return () => {
      if (window.onRevenueCatCustomer === receive) {
        delete window.onRevenueCatCustomer
      }
    }
  }, [])

  if (!mobile) return null
  return createElement('button', {
    type: 'button',
    onClick: () => {
      setLabel('Checking…')
      despia('revenuecat://customer')
    }
  }, label)
}
```

Render `<PlanStatus />` once. This example assumes a client-side React project. With server rendering, load the component in a browser-only boundary. Keep this as the sole owner of the callback, or move its state update into your existing billing provider.

```json
{"ok":true,"entitlements":{"active":["premium"]}}
```

With this partial response the button changes from **Checking…** to **Premium**. Match the exact entitlement ID in your project. An empty active list means the example plan is absent. An unsuccessful read leaves a retry button. The sample handles one signed-in session. Stop new requests during an account change and finish pending reads before binding a different customer. Unmounting alone cannot identify which account a delayed global callback belongs to.

Delay the first lookup and switch users. Ignore a late response for the previous React session. If the [customer check](https://setup.despia.com/payments/revenuecat/reference) fails, show a retry state in React. Keep [restoration](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) on a separate button. The SDK may return cached data.

## Verify paid access on the server

Inside your API route, verify the signed-in session and derive the RevenueCat customer from that session. Ignore any account selector supplied by the browser when deciding which user owns this request. Return paid data only after confirming the required grant.

Give Cursor or Codex this review task before editing the component.

> Read https://setup.despia.com/payments/revenuecat/reference and use its callback fields. Find every assignment to window.onRevenueCatCustomer and every place the paywall opens. Show which handler survives navigation from Plans to Account. Add a test that delays the response until Plans has unmounted, then confirm that the visible account gets the right status.

## What happens while the app is closed?

Unmounting a component stops it from displaying later changes. For backend provisioning that must run even when React is closed, use a server-side event flow.

[Test the React build in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=react-in-app-purchases-without-webhooks-revenuecat&utm_content=home_1) after checking both development remounts and the production bundle.
