---
title: "Base44 In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Base44 In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Check RevenueCat access in a Base44 mobile app with Despia. Verify paid requests in a backend function without waiting for a webhook."
datePublished: 2026-07-05T11:00:18.512Z
cuid: cmr7ojj5c00000akq3sqghp91
slug: base44-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/ecbf0d76-f6ad-4e99-a9e6-98e9e402ef63.png
tags: mobileapp, revenuecat, base44

---

Want to sell subscriptions in a Base44 mobile app without maintaining a copy of every purchase? With Despia and RevenueCat, you can display the current plan in your Base44 project and verify paid requests in a backend function. This uses the Despia build, separate from Base44’s own iOS purchase integration.

## Does the Base44 record belong to the subscriber?

Create two test accounts with different plans. Run the same protected Base44 action from both accounts after a fresh sign-in. The paid account should succeed. The free account should still be denied even if the screen has a stale badge.

Start with [RevenueCat products, offerings and SDK setup](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check). The Base44 client needs the SDK import before the customer request.

## Check the Base44 account behind a subscription

Keep the Base44 user and RevenueCat identity aligned. Run the check after login finishes. If a restored customer sees the free plan, compare the ID associated with the original purchase and the identity active in the installed build.

Reuse the SDK import in the Base44 client. This lookup checks `premium` for the current customer. Verify protected data separately on the server.

```javascript
window.onRevenueCatCustomer = customer => {
  if (!customer.ok) return
  console.log(customer.entitlements.active.includes('premium'))
}
if (navigator.userAgent.toLowerCase().includes('despia')) despia('revenuecat://customer')
```

Try a protected Base44 action as a second account after restoring the first account’s purchase. On a failed [customer lookup](https://setup.despia.com/payments/revenuecat/reference), let the user try again. Keep [the restore control](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) independent of the Base44 access check. The SDK may return cached data.

## Verify paid access on the server

In the Base44 backend function, derive the customer from the authenticated caller. Look up the active grant before returning paid data. Test a signed-out request, an expired plan and a valid subscriber separately.

Record the account, the action and the result for three runs. A subscriber can complete the operation. A free user sees the upgrade option. If the billing provider is unavailable, show a retry and leave the protected record unchanged. Check the record itself after every run.

## What happens while the app is closed?

If a Base44 record drives a scheduled report, decide how the job will verify eligibility when nobody has opened the app. A check that only runs in the client can’t update that record while the app is closed.

Use the published Base44 URL to [test both accounts in Despia](https://despia.com/).