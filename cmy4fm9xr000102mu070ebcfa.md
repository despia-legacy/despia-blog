---
title: "How to Add In-App Purchases to a v0 Mobile App"
seoTitle: "How to Add In-App Purchases to a v0 Mobile App"
seoDescription: "Set up in-app purchases for a v0 mobile app with Despia and RevenueCat. Connect store products, open a native paywall and check existing subscriber access."
datePublished: 2026-12-26T13:05:07.776Z
cuid: cmy4fm9xr000102mu070ebcfa
slug: v0-mobile-app-in-app-purchases-revenuecat
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0df95d29-c2e4-4ded-963d-16646c03825f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0df95d29-c2e4-4ded-963d-16646c03825f.png
tags: nextjs, subscriptions, v0, revenuecat

---

If your v0 app already has paying customers on the web, what happens when one of them installs your iOS app and taps Upgrade?

You can keep your Next.js pricing page and use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=v0-mobile-app-in-app-purchases-revenuecat&utm_content=home_1) to open RevenueCat’s native paywall only for accounts that need it. Start with two test accounts. One has an active web plan. The other has never subscribed.

If you’re working in v0, paste this into the project chat.

> Consult <https://setup.despia.com/payments/revenuecat/introduction> and <https://setup.despia.com/payments/revenuecat/reference>. Trace the existing account check before my Upgrade button. Keep web checkout unchanged. In Despia, show an active customer’s benefits immediately after server verification. For an eligible free account open the native paywall. Recheck access after checkout, cancellation and restoration. Never grant access just because the paywall closed.

Check their existing access before opening a paywall. A customer who already has the same benefits should be able to sign in and use them. For someone who wants to subscribe in the mobile app, [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=v0-mobile-app-in-app-purchases-revenuecat&utm_content=home_2) can present a native RevenueCat paywall from the pricing screen you built in v0.

Match the store identifiers you use here with the ones you choose when you [publish your v0 app on iOS and Android](https://blog.despia.com/v0-web-app-to-ios-android) with Despia.

## Connect the products to the right account

Create your subscription products in App Store Connect and Google Play Console. In RevenueCat, configure the App Store and Play Store apps with their matching identifiers and credentials. Import the products.

For this example, create an entitlement called `premium` and attach both stores’ corresponding products. Add the products to packages in an offering with the identifier `default`. Configure and publish a paywall for that offering.

The offering determines what the customer sees. The entitlement tells you what access a purchase provides. If your existing web billing system is separate, your backend needs to consider that subscription too.

Follow [Despia’s RevenueCat setup](https://setup.despia.com/payments/revenuecat/introduction). Enable **App > Settings > Integrations > RevenueCat** and enter the iOS and Android public SDK keys in their respective fields. Install fresh native builds. Keep private store credentials out of your v0 project.

## Open the paywall from your Next.js pricing page

Run `npm install despia-native` with NPM. Before rendering Upgrade, have the authenticated backend resolve existing web and store access for the current account. This example uses `/api/me/access`. It’s a route you provide in Next.js. The response is your application contract, not the raw RevenueCat customer object.

```json
{
  "accountId": "acct_demo_42",
  "access": { "premium": true, "source": "web" }
}
```

`result.access.premium` is the boolean that decides whether to show Upgrade. `result.access.source` explains why a test customer already has access. The opaque `result.accountId` identifies the signed-in customer to RevenueCat. Derive it server-side from the session. Never accept a customer ID from a URL as proof of ownership.

## Render access before offering a second subscription

Create `app/pricing/MobilePlan.jsx`. Render it in your existing signed-in page with `<MobilePlan key={accountId} accountId={accountId} />`. Use the stable account identifier from your server. The key makes React discard previous state on account changes. This example assumes you’ve verified [native command support](https://setup.despia.com/payments/revenuecat/reference) in the installed build.

```jsx
'use client'
import { useEffect, useState } from 'react'

export default function MobilePlan({ accountId }) {
  const [access, setAccess] = useState('checking')
  const [native, setNative] = useState(false)
  const [revision, setRevision] = useState(0)

  useEffect(() => {
    setNative(/despia/i.test(navigator.userAgent))
    const controller = new AbortController()
    setAccess('checking')
    fetch('/api/me/access', { cache: 'no-store', signal: controller.signal })
      .then(response => {
        if (!response.ok) throw new Error('Lookup failed')
        return response.json()
      })
      .then(result => {
        if (controller.signal.aborted) return
        if (!accountId || result.accountId !== accountId ||
            typeof result.access?.premium !== 'boolean') throw new Error('Unknown account')
        setAccess(result.access.premium ? 'active' : 'free')
      })
      .catch(() => { if (!controller.signal.aborted) setAccess('error') })
    return () => controller.abort()
  }, [accountId, revision])

  async function upgrade() {
    if (!native || !accountId || access !== 'free') return
    setAccess('requested')
    try {
      const { default: despia } = await import('despia-native')
      despia('revenuecat://launchPaywall?external_id=' +
        encodeURIComponent(accountId) + '&offering=default')
    } catch {
      setAccess('error')
    }
  }

  return <section>
    <h2>Your plan</h2>
    <div role="status">
      {access === 'checking' && 'Checking your plan…'}
      {access === 'active' && 'Premium is active'}
      {access === 'error' && 'Could not confirm access. Please retry.'}
      {access === 'requested' && 'Check access again after closing the store screen.'}
      {access === 'free' && 'Free plan'}
    </div>
    {native && access === 'free' && <button type="button" onClick={upgrade}>
      Upgrade
    </button>}
    <button type="button" disabled={access === 'checking'}
      onClick={() => setRevision(n => n + 1)}>Check access again</button>
  </section>
}
```

Replace `default` with the intended offering ID. Keep the website’s own checkout separate. The explicit refresh button lets you test the return path without treating the paywall closing as evidence of payment. Connect the same refresh to your existing purchase and restore handlers in production.

Use the sample account in staging. With `premium: true`, Upgrade should never appear. Change it to false and check again in the installed build. Upgrade should now appear. Return a 503 and make sure the screen offers a retry instead of selling the same subscription again.

## What should happen after purchase?

Closing the paywall doesn’t prove a purchase. Refresh access through your backend using the authenticated account and [verify the entitlement on the server](https://blog.despia.com/revenuecat-without-webhooks-restore-and-a-server-check). A client-supplied ID alone cannot authorize a protected Next.js route.

Test these accounts in the stores’ test environments before release.

| Customer | Expected result |
| --- | --- |
| Existing web subscriber | Signs in and sees the benefits already paid for |
| New customer who cancels | Returns to the free experience |
| New subscriber | Keeps premium access after a fresh sign-in |
| Returning store customer | Can reach Restore Purchases from settings |

For the last case, configure RevenueCat Customer Center and [add a restore action](https://blog.despia.com/how-to-add-a-restore-purchases-button-ios-android). Then switch accounts on the same phone. Check that the previous customer’s protected data disappears.

If part of your v0 app will stay free, [compare rewarded and interstitial ads in v0](https://blog.despia.com/v0-admob-interstitial-rewarded-ads) before deciding which actions should require a subscription.