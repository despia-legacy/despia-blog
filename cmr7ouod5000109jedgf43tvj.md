---
title: "Lovable In-App Purchases Without Webhooks (RevenueCat)"
seoTitle: "Lovable In-App Purchases Without Webhooks (RevenueCat)"
seoDescription: "Use RevenueCat with Despia in a Lovable mobile app. Learn how to verify access in a Supabase Edge Function without relying on a webhook for each request."
datePublished: 2026-07-05T11:08:58.461Z
cuid: cmr7ouod5000109jedgf43tvj
slug: lovable-in-app-purchases-without-webhooks-revenuecat
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3a4c1b14-0503-4171-a19f-a6da9b6021f4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3a4c1b14-0503-4171-a19f-a6da9b6021f4.png
tags: mobile-app, revenuecat, lovable

---

If you built your app with Lovable, a premium badge and a protected Supabase function have different jobs. Despia can read RevenueCat customer state for the badge. Your Edge Function still needs to verify the user before spending credits.

For a complete checkout test, [take your Lovable project from its published URL to both store builds](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

## Which Lovable upgrade button actually opens the paywall?

Ask Lovable to trace both the Settings upgrade link and the action on a locked feature. Open the published app with a free account. If only one entry point uses the native offer, update the other before testing entitlement changes.

Use the [native paywall configuration](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check) for the deployed Lovable project. Install the NPM SDK and import it in the client that owns the account state.

## Connect Lovable’s paywall to the signed-in account

Check the generated client code for multiple assignments to the customer callback. Use the same account identity for the paywall and the subsequent read. Test with two accounts on one phone, clearing the old UI state as soon as the first account signs out.

## Ask Lovable to separate a renewal from a cancellation

> Read https://setup.despia.com/payments/revenuecat/reference. Locate the signed-in plan badge and the function that spends a credit. Show me where the current customer is identified. Keep the backend authorization in place. In the mobile badge distinguish an active entitlement with renewal turned off from an expired plan. Keep the website checkout unchanged.

For a React project in Lovable, run `npm install despia-native`. Place the import shown below at the top of the client module. Place this code in the existing account initialization after the customer is identified. Use the component’s existing state setter, or declare `const [planText, setPlanText] = useState('Checking plan…')` at the component’s top level with React’s `useState` imported. Keep the handler out of the render body.

```javascript
import despia from 'despia-native'
```

Use the following in the initialization described above.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) {
  window.onRevenueCatCustomer = customer => {
    const ids = customer?.entitlements?.active
    if (!customer?.ok || !Array.isArray(ids)) {
      setPlanText('Unable to verify plan')
    } else if (!ids.includes('premium')) {
      setPlanText('Free')
    } else if (customer.details?.premium?.renews === false) {
      setPlanText('Premium access active · Renewal off')
    } else {
      setPlanText('Premium access active')
    }
  }
  despia('revenuecat://customer')
}
```

Show `<span role="status">{planText}</span>` inside the mobile account view. For this example, use a renewable subscription with the entitlement ID `premium`. Change both the lookup and the detail key if yours differs.

```json
{"ok":true,"entitlements":{"active":["premium"]},"details":{"premium":{"active":true,"renews":false}}}
```

With these illustrative fields, the user retains access and sees **Renewal off**. Do not show another purchase prompt just because automatic renewal stopped. Use one persistent callback owner and reset the label when the customer changes.

Ask Lovable to trace which client value selects the plan screen and which backend check allows access. Ask the builder to distinguish a failed [customer request](https://setup.despia.com/payments/revenuecat/reference) from an inactive plan. A retry should never launch [Restore Purchases](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). The SDK may return cached data.

## Verify paid access on the server

If Lovable uses a Supabase Edge Function, validate the caller there. Map the verified user to the RevenueCat identity and check the required entitlement before spending credits. Store provider secrets only on the server.

Ask Lovable to list the Supabase function called when someone spends a credit. Trace the request from a free account and then a subscriber. The function should check the authenticated customer before committing a change. Confirm the stored balance stays the same on denial.

## What happens while the app is closed?

A Lovable page can refresh access on the next visit. If a Supabase function needs to start an email sequence when a plan changes, design a backend trigger for that job.

Open the published Lovable URL in [Despia](https://despia.com/) with the account that actually owns the store purchase.
