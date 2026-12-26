---
title: "Lovable In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Lovable In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Use RevenueCat with Despia in a Lovable mobile app. Learn how to verify access in a Supabase Edge Function without relying on a webhook for each request."
datePublished: 2026-07-05T11:08:58.461Z
cuid: cmr7ouod5000109jedgf43tvj
slug: lovable-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/0b250ba3-b3e0-44b5-b6a1-d801f955ec9f.png
tags: mobile-app, revenuecat, lovable

---

If you built your app with Lovable, a premium badge and a protected Supabase function have different jobs. Despia can read RevenueCat customer state for the badge. Your Edge Function still needs to verify the user before spending credits.

## Which Lovable upgrade button actually opens the paywall?

Ask Lovable to trace both the Settings upgrade link and the action on a locked feature. Open the published app with a free account. If only one entry point uses the native offer, update the other before testing entitlement changes.

Use the [native paywall configuration](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check) for the deployed Lovable project. Install the NPM SDK and import it in the client that owns the account state.

## Connect Lovable’s paywall to the signed-in account

Check the generated client code for multiple assignments to the customer callback. Use the same account identity for the paywall and the subsequent read. Test with two accounts on one phone, clearing the old UI state as soon as the first account signs out.

In Lovable, compare `premium` with the actual entitlement ID configured in RevenueCat. Add the check where the generated client already imports Despia.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Ask Lovable to trace which client value selects the plan screen and which backend check allows access. Ask the builder to distinguish a failed [customer request](https://setup.despia.com/payments/revenuecat/reference) from an inactive plan. A retry should never launch [Restore Purchases](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). The SDK may return cached data.

## Verify paid access on the server

If Lovable uses a Supabase Edge Function, validate the caller there. Map the verified user to the RevenueCat identity and check the required entitlement before spending credits. Store provider secrets only on the server.

Ask Lovable to list the Supabase function called when someone spends a credit. Trace the request from a free account and then a subscriber. The function should check the authenticated customer before committing a change. Confirm the stored balance stays the same on denial.

## What happens while the app is closed?

A Lovable page can refresh access on the next visit. If a Supabase function needs to start an email sequence when a plan changes, design a backend trigger for that job.

Open the published Lovable URL in [Despia](https://despia.com/) with the account that actually owns the store purchase.