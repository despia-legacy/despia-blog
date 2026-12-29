---
title: "Base44 In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Base44 In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Add subscriptions to a Base44 mobile app using Despia and RevenueCat. Check plan status, handle an empty response and protect paid actions on your backend."
datePublished: 2026-07-05T11:00:18.512Z
cuid: cmr7ojj5c00000akq3sqghp91
slug: base44-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7b9679d6-0c12-41d9-ad16-4315899b2e79.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7b9679d6-0c12-41d9-ad16-4315899b2e79.png
tags: mobileapp, revenuecat, base44

---

Want to sell subscriptions in a Base44 mobile app without maintaining a copy of every purchase? With Despia and RevenueCat, you can display the current plan in your Base44 project and verify paid requests in a backend function. This uses the Despia build, separate from Base44’s own iOS purchase integration.

Use the store setup in the [Base44 conversion guide](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) to test paid access in the iPhone and Android installations.

## Does the Base44 record belong to the subscriber?

Create two test accounts with different plans. Run the same protected Base44 action from both accounts after a fresh sign-in. The paid account should succeed. The free account should still be denied even if the screen has a stale badge.

Start with [RevenueCat products, offerings and SDK setup](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check). The Base44 client needs the SDK import before the customer request.

## Check the Base44 account behind a subscription

Keep the Base44 user and RevenueCat identity aligned. Run the check after login finishes. If a restored customer sees the free plan, compare the ID associated with the original purchase and the identity active in the installed build.

## Put a plan check on the Base44 account screen

Ask Base44 to install the NPM package `despia-native` and add the import below to the signed-in account module. These controls use React state. Import `useState` from React and put this declaration with the component’s other hooks.

```javascript
import despia from 'despia-native'
```

Declare membership state at the top of the component.

```javascript
const [membership, setMembership] = useState('Check membership');
```

Use this button inside the mobile section of the component’s returned JSX. First confirm the purchase and account screens use the same RevenueCat user. This example gives the account screen ownership of the customer callback for one signed-in session. If a billing provider already owns it, reuse that listener.

```jsx
<button type="button" onClick={() => {
  if (!navigator.userAgent.toLowerCase().includes('despia')) {
    setMembership('Open the installed app')
    return
  }
  setMembership('Looking up your plan…')
  window.onRevenueCatCustomer = customer => {
    const active = customer?.entitlements?.active
    if (!customer?.ok || !Array.isArray(active)) {
      setMembership('Plan unavailable. Retry')
      return
    }
    setMembership(active.includes('premium') ? 'Premium member' : 'Free member')
  }
  despia('revenuecat://customer')
}}>{membership}</button>
```

Use your actual entitlement ID in place of `premium`. Here are three partial responses for testing the label, in order.

```json
[
  {"ok":true,"entitlements":{"active":["premium"]}},
  {"ok":true,"entitlements":{"active":[]}},
  {"ok":false}
]
```

Each callback receives one object. The expected results are **Premium member**, **Free member** and **Plan unavailable. Retry**. Your backend should never accept any of these labels as proof of payment. Before switching accounts, finish the pending read, clear the displayed plan and bind the new billing identity.

Try a protected Base44 action as a second account after restoring the first account’s purchase. On a failed [customer lookup](https://setup.despia.com/payments/revenuecat/reference), let the user try again. Keep [the restore control](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android) independent of the Base44 access check. The SDK may return cached data.

## Verify paid access on the server

In the Base44 backend function, derive the customer from the authenticated caller. Look up the active grant before returning paid data. Test a signed-out request, an expired plan and a valid subscriber separately.

Record the account, the action and the result for three runs. A subscriber can complete the operation. A free user sees the upgrade option. If the billing provider is unavailable, show a retry and leave the protected record unchanged. Check the record itself after every run.

## What happens while the app is closed?

If a Base44 record drives a scheduled report, decide how the job will verify eligibility when nobody has opened the app. A check that only runs in the client can’t update that record while the app is closed.

Use the published Base44 URL to [test both accounts in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-in-app-purchases-without-webhooks-revenuecat&utm_content=home_1).
