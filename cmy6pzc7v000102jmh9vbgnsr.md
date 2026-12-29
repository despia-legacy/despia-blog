---
title: "How to Sell Subscriptions in a Base44 Android App"
seoTitle: "How to Sell Subscriptions in a Base44 Android App"
seoDescription: "Sell subscriptions in your Base44 Android app with Despia and RevenueCat. Connect Google Play, open a paywall and verify paid access after checkout."
datePublished: 2026-12-28T03:30:00.000Z
cuid: cmy6pzc7v000102jmh9vbgnsr
slug: base44-android-revenuecat-paywall-offering-test
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5f760be7-a338-42de-9d09-baf2d6bc2d39.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5f760be7-a338-42de-9d09-baf2d6bc2d39.png
tags: javascript, mobile-development, base44

---

If you’ve built your app in Base44 and want to sell a monthly subscription on Google Play, how do you get the native purchase screen to open when someone taps **Upgrade**?

You can keep your Base44 app, your login and the page you’ve already designed. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-android-revenuecat-paywall-offering-test&utm_content=home_1) brings the native RevenueCat SDK into your Android app. RevenueCat presents your paywall, Google Play handles checkout and your Base44 account determines who should get access.

We’ll take the flow all the way through the first paid action. A subscriber will be able to share a private PDF report from their phone.

Once you’ve connected the customer and configured the offering, this is the call behind your Upgrade button.

```javascript
despia('revenuecat://launchPaywall?offering=android_monthly')
```

Let’s set up `android_monthly` and connect it to a real Base44 user.

For the signed Play installation, follow the Android steps in the [Base44 guide to publishing with Despia on both stores](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## What you need from Base44

Publish your app from Base44. Copy the HTTPS address your customers use to sign in. [Create an Android app in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-android-revenuecat-paywall-offering-test&utm_content=home_2) and paste that URL into **Dynamic App Store Source**.

Choose the Android package name for your app. If you already have a Play listing, use its existing package name and confirm you have the right upload signing credentials. You’ll use the same package name when connecting Google Play to RevenueCat.

Now open your Base44 project and find the page where customers upgrade. If you already sell subscriptions on your website, keep the check for existing access. Someone who signed in with a valid plan should see their benefits immediately once your backend confirms them.

## Create one subscription and one paywall

There are three names people tend to mix up when setting this up for the first time.

| Where you set it up | Example | What it does |
| --- | --- | --- |
| Google Play Console | Subscription `pro` with base plan `monthly` | Defines what Google sells and how often it renews. |
| RevenueCat entitlement | `premium` | Identifies the benefit a paying customer receives. |
| RevenueCat offering | `android_monthly` | Selects the group of packages and the paywall you want to present. |

The names above are examples. Use your own identifiers consistently.

1. In Google Play Console, create a subscription for your app, configure the monthly base plan, set its price and availability and activate the plan.
2. In RevenueCat, open **Project settings → Apps → + New → Play Store**. Enter the package name and connect the [Google Play credentials for RevenueCat](https://www.revenuecat.com/docs/service-credentials/creating-play-service-credentials). Use a dedicated service account for purchase verification. Keep it separate from the account that uploads your Android builds.
3. In RevenueCat, create the `premium` entitlement. Import your Google Play product and attach the intended subscription plan to that entitlement.
4. Create an offering called `android_monthly` and add the product to its monthly package. Design and publish a paywall for that offering. For your first test, give it a heading you’ll recognize on the phone.

Why does this distinction matter? You can add an annual plan later and attach it to the same `premium` entitlement. The Base44 page can keep checking one benefit, regardless of which billing period the customer chooses.

## Connect RevenueCat to Despia

In RevenueCat, open **Project settings → API keys** and copy the Android public SDK key. In Despia go to **App → Settings → Integrations → RevenueCat**. Enable the integration and enter the public SDK key for the matching platform. If you’re building for iOS too, use the separate iOS public SDK key for that app.

Keep your Google service account file and private RevenueCat API keys out of Base44’s frontend and chat. The [Despia RevenueCat setup](https://setup.despia.com/payments/revenuecat/introduction) shows where each credential belongs.

Create a new Android build. A web update can change your Upgrade button. The build is what gives that button access to the native billing SDK.

## What should I tell Base44?

**Optional setup for Base44 AI.** Connect [Despia MCP](https://setup.despia.com/mcp-server) so the builder can look up the difference between opening a paywall and checking whether a subscription is active. You can skip this and use the links in the prompt below.

[Base44 requires a Builder plan or higher and a workspace owner or admin](https://docs.base44.com/documentation/account-and-billing/setting-up-a-custom-mcp) to add a custom MCP server.

1. In the app editor’s AI chat, choose **+ → Connectors → Add custom MCP**. You can also open **Connectors** from the workspace sidebar. If these options haven’t rolled out to your account, check your account settings.
2. Enter **Despia Docs** as the name and `https://setup.despia.com/mcp` as the URL.
3. Under **Authentication**, select **Not required**. Leave custom headers empty and click **Add server**. You don’t need any RevenueCat credentials for documentation search.

Paste this into the Builder chat for your existing app.

> If Despia Docs is connected, use it to find the paywall command and the callback that returns active entitlements. Check the Despia RevenueCat setup guide at <https://setup.despia.com/payments/revenuecat/introduction> and the API reference at <https://setup.despia.com/payments/revenuecat/reference>. Use the documented commands and callbacks for Android. Tell me which dashboard settings I need to configure myself.
>
> Install the NPM package despia-native. Find the current signed-in user and my existing Upgrade button. Keep the website checkout unchanged. In the Despia Android app, identify the customer in RevenueCat using the stable account ID that my backend uses. Check existing access before showing an offer. Connect Upgrade to the android_monthly offering and add Manage subscription to the account page. Keep paid actions protected on the backend. Show me the changed files.

If Base44 asks you to approve the dependency, review the package name and approve it.

## Connect the purchase to the right Base44 account

Use the same stable, opaque account ID on your server and in RevenueCat. If an integration already exists, keep its customer mapping. Using an email address or generating a new ID each time the page opens can separate a returning customer from their purchase.

Here’s a working React example for a Despia build using RevenueCat bridge 2. Ask Base44 to put it in `MobilePlans.jsx`. Pass the signed-in account ID as a string in `userId`. Render this component only in the installed Android app, after your backend has confirmed the customer doesn’t already have access through another plan.

The component owns the billing callbacks while it’s mounted. If your app already registers them globally, merge this logic there. Mount one copy per account and use the account ID as its React key.

```jsx
import { useEffect, useState } from 'react'
import despia from 'despia-native'

export default function MobilePlans({ userId }) {
  const [status, setStatus] = useState('Checking account')
  const [busy, setBusy] = useState(true)

  useEffect(() => {
    const ua = navigator.userAgent.toLowerCase()
    if (!ua.includes('despia') || !ua.includes('android') || !userId) {
      setStatus('Open the Android app and sign in')
      return
    }

    window.onRevenueCatUser = account => {
      if (!account?.ok || account.user !== userId || !account.registered) {
        setStatus('Could not confirm this account')
        return
      }
      despia('revenuecat://customer')
    }

    window.onRevenueCatCustomer = customer => {
      const active = customer?.entitlements?.active
      if (!customer?.ok || customer.user !== userId ||
          !(customer.bridge >= 2) || !Array.isArray(active)) {
        setStatus('Access unconfirmed')
        setBusy(true)
        return
      }
      setStatus(active.includes('premium') ? 'Premium active' : 'Free plan')
      setBusy(false)
    }

    window.onRevenueCatResult = result => {
      if (result?.source !== 'paywall') return
      setStatus(result.cancelled ? 'Offer closed' : 'Checking access')
      despia('revenuecat://customer')
    }

    window.onRevenueCatCenter = event => {
      if (event?.event === 'dismissed') despia('revenuecat://customer')
    }

    despia('revenuecat://login?external_id=' + encodeURIComponent(userId))
    return () => {
      delete window.onRevenueCatUser
      delete window.onRevenueCatCustomer
      delete window.onRevenueCatResult
      delete window.onRevenueCatCenter
    }
  }, [userId])

  return <section>
    <p role="status">{status}</p>
    {status === 'Free plan' && <button type="button" disabled={busy}
      onClick={() => {
        setBusy(true)
        despia('revenuecat://launchPaywall?offering=android_monthly')
      }}>Upgrade</button>}
    <button type="button" disabled={busy} onClick={() => {
      setBusy(true)
      despia('revenuecat://center')
    }}>Manage subscription</button>
  </section>
}
```

For example, if your Base44 page already has a signed-in account called `user` and your backend uses `user.id` for RevenueCat, the component goes where you currently show the mobile upgrade action.

```jsx
<MobilePlans key={user.id} userId={String(user.id)} />
```

The native paywall displays the packages you configured. You don’t have to recreate the store’s purchase form in Base44. Configure RevenueCat Customer Center with a restore option so returning customers can use **Manage subscription**.

On sign-out, remove the account panel and call `despia('revenuecat://logout')` inside the installed app before binding another account. Don’t switch accounts during an open purchase. If the build can’t confirm the account or access, the example keeps checkout disabled. Reopen the membership page after checking the connection and account mapping.

## How does Base44 know the customer paid?

A customer can close the paywall without buying. Even a completed transaction doesn’t tell you which benefit the customer should receive. The example requests the customer’s current access after the paywall closes.

Here’s a shortened example of the response for a paying customer.

```json
{
  "ok": true,
  "bridge": 2,
  "user": "acct_42",
  "entitlements": {
    "active": ["premium"]
  }
}
```

When the signed-in ID is `acct_42`, the page displays **Premium active**. The value to check is `customer.entitlements.active`. It’s an array, so use `active.includes('premium')`. Another benefit could appear first.

If the same customer has an empty active list and no other subscription, the page shows **Free plan** and the Upgrade button. If the reply belongs to a different account, access stays unconfirmed.

**What actually protects paid features?** Your backend. Before returning a premium record, verify the signed-in account and its access on the server. Use [RevenueCat webhooks](https://setup.despia.com/best-practices/backend/revenuecat/webhooks) to keep account access up to date after renewals, refunds and expiration. Never grant paid access just because the browser sent `premium: true`.

## Let subscribers share a PDF straight from your Base44 app

What should happen the moment someone pays? Give them the feature they just bought. For example, a customer looking at their monthly dashboard could tap **Share monthly report** and send a PDF to their accountant using Android’s native share sheet.

You’ll need a PDF your app already generates and a private place to store it. If your paid feature is something else, keep the entitlement check and substitute your own action.

### Ask Base44 for the protected report link

> Use Despia Docs if connected. Read <https://setup.despia.com/native-features/file-sharing> and <https://setup.despia.com/best-practices/backend/revenuecat/webhooks>. Find our existing monthly PDF generator and entitlement records. If either is missing, tell me what we need before editing.
>
> Add a Base44 backend function called getMonthlyReport. Authenticate the request and derive the account from the session. Check the account’s current premium access on the server and select only its own latest monthly report. Return a short-lived signed HTTPS link as pdfUrl. If access is still syncing, return a pending state without a URL. Reject unauthorized requests. Never log the signed URL. Test with a second account.

`getMonthlyReport` is a function you create in your own app. [Base44 backend functions](https://docs.base44.com/developers/backend/resources/backend-functions/overview) can identify the caller from the request. Your PDF storage provider determines how you sign the link.

Here’s an illustrative success response. Replace the example host in the code below with your own file origin.

```json
{
  "pdfUrl": "https://files.example.com/reports/monthly.pdf?signature=example"
}
```

### Add the button beside Manage subscription

Use your project's existing Base44 client import in `MobilePlans.jsx`. The snippet assumes that client is named `base44`. Add `const [reportNote, setReportNote] = useState('')` beside the other state declarations. Paste this inside the component’s section after the Manage subscription button.

```jsx
{status === 'Premium active' && <>
  <button type="button" disabled={busy} onClick={async () => {
    setBusy(true)
    setReportNote('Preparing report…')
    try {
      const { data } = await base44.functions.invoke('getMonthlyReport', {})
      if (data?.state === 'pending') {
        setReportNote('Your subscription is syncing. Try again shortly.')
        return
      }
      const pdf = new URL(data.pdfUrl)
      if (pdf.origin !== 'https://files.example.com') throw new Error()
      despia('sharefile://?src=' + encodeURIComponent(pdf.href))
      setReportNote('')
    } catch {
      setReportNote('Report unavailable. Try again to request a new link.')
    } finally {
      setBusy(false)
    }
  }}>Share monthly report</button>
  <p role="status">{reportNote}</p>
</>}
```

[Base44’s invoke method](https://docs.base44.com/developers/references/sdk/docs/interfaces/functions) puts the returned JSON in `response.data`. The snippet extracts `data`, then uses `data.pdfUrl`. Encoding the whole URL keeps the signature’s query parameters together.

**Why might a report open on the website but fail on the phone?** [Despia downloads the PDF](https://setup.despia.com/native-features/file-sharing) without the browser’s cookies. The signed link must return the actual PDF over HTTPS with HTTP 200, `Content-Type: application/pdf` and a size of at most 20 MiB. A link to a sign-in page won’t work.

Each tap requests a fresh link. If a link expires during the native download, tap again. The JavaScript catches failures while requesting the link. It can’t tell you whether the customer sent the file.

## Publish the Android build and try the first purchase

Publish the Base44 changes to the URL you connected earlier. In Despia create a signed Android App Bundle with RevenueCat enabled. Use the [Google Play publishing guide](https://setup.despia.com/deployment/google-android/automatic) to distribute it through an internal testing track.

Install from Google Play with an eligible [license tester](https://developer.android.com/google/play/billing/test). Check that the purchase sheet offers a test payment method before confirming a transaction.

1. **Open Upgrade.** Confirm that the paywall has the heading you published and that Google Play displays the expected product, localized price and billing period. A fallback offering can make the wrong paywall look like a successful integration.
2. **Close the offer.** A free account should still be free. Reopen it and complete a test purchase.
3. **Share the monthly report.** Send a sample PDF to your own test account and open the attachment. Confirm that RevenueCat shows the entitlement for the correct account and that your backend allows the action once it has verified access.
4. **Sign in with a second test account.** Confirm that the first customer’s paid data isn’t available to the second. Return to the original account and test restoration.

Once that works, prepare your Google Play release. Your customers can now go from the Upgrade button you built in Base44 to a native Google Play purchase.

[Connect your Base44 app to Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-android-revenuecat-paywall-offering-test&utm_content=home_3) and start with the subscription you want to sell.

If Play Console flags the billing library itself, [resolve the Android billing dependency warning](https://blog.despia.com/fix-the-google-play-billing-library-warning-in-despia) before changing any subscription prices.