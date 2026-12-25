---
title: "RevenueCat Without Webhooks for Mobile App Access Checks"
seoTitle: "RevenueCat Without Webhooks for Mobile App Access Checks"
seoDescription: "Use RevenueCat without webhooks for on-demand access checks in a Despia app. Learn when to refresh customer state and when to process events."
datePublished: 2026-07-05T11:47:04.901Z
cuid: cmr7q7oky000009kian7qc649
slug: revenuecat-without-webhooks-restore-and-a-server-check
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/20520df5-facb-413f-a457-485fd2893df0.png
tags: webview, revenuecat, hybridapp, webnative

---

Can you use RevenueCat in a Despia mobile app without webhooks? Yes, if access is checked on demand. Refresh the interface from customer state and check protected operations on the server. A user-initiated purchase restore is a separate action.

## Why webhooks are the part you get stuck on

A webhook carries purchase or subscription events to your backend. That matters when actions such as provisioning access must happen while the app is closed. If you maintain a separate copy of billing state, account for delayed or repeated deliveries.

Drop the mirror and the question gets simpler. There are only two things you actually need to answer, and neither one needs an event pipeline.

## The two questions you actually need to answer

First, what should the interface display? Use the customer response and plan for loading, cached data and errors.

Two, should this server actually do the expensive or protected thing being asked of it. That is a trust decision, and only the server can answer it safely.

## When you can skip a local subscription database

For an app that needs a current access decision only when someone opens a screen, start with an on-demand read. A billing event that must trigger fulfilment while the app is closed needs a separate delivery mechanism.

Install `despia-native` from NPM and add `import despia from 'despia-native'` once in the client module of your configured Despia build. The example checks the `premium` entitlement.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Test a renewal while the client is away, then check what the server sees before the next app launch. A cached [customer response](https://setup.despia.com/payments/revenuecat/reference) is useful for the interface. Keep a separate [restore option](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) and allow a retry if access is unknown.

## Verify paid access on the server

On your server, resolve the RevenueCat customer from the authenticated account. Check active grants before serving each paid operation. A provider outage needs a retry path. For background account updates, follow [Despia’s webhook guide](https://setup.despia.com/best-practices/backend/revenuecat/webhooks).

## Ship it from your existing codebase

The native paywall, purchase, and restore calls are one `despia()` away, inside the web app you already have. No Xcode, no native project to maintain, no billing SDK on the web layer.

[Read the full RevenueCat setup guide at setup.despia.com](https://setup.despia.com/payments/revenuecat/introduction)