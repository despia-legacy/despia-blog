---
title: "Lovable EULA Rejection? Fix Guideline 3.1.2"
seoTitle: "Lovable EULA Rejection? Fix Guideline 3.1.2"
seoDescription: "Fix a Lovable subscription paywall after Apple flags missing terms. Check the deployed page, the installed build and your App Store metadata."
datePublished: 2026-07-24T08:52:22.513Z
cuid: cmrypc6zl00000ake70j5aote
slug: lovable-eula-rejection-fix-guideline-3-1-2
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/21e10a75-2f14-42a1-bebd-997b121e4ae7.png
tags: ios, ios-app-developer, ios-app-development, eula, lovable, appreview

---

If Apple flagged a missing Terms of Use link in your Lovable app, open the subscription screen from the same build and account the reviewer used. A working link in the Lovable preview tells you very little about the page that build loads.

## What Guideline 3.1.2 requires

[Apple’s subscription guidance](https://developer.apple.com/app-store/subscriptions/) covers the purchase screen and store metadata. Before purchase, make the subscription name, duration, price and any applicable unit price clear. Include working privacy policy and Terms of Use links in the app and in the metadata.

## The EULA link

Use Apple's standard EULA if you do not have a custom one:

`https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`

Then place it in both spots Apple checks:

1.  App Store Connect: add it to your App Description, or add a custom EULA in the EULA field under App Information.
    
2.  In your Lovable paywall, put both links near the purchase controls. An additional copy in account settings makes them easy to find after purchase.
    

Switch between monthly and annual plans. Check that the billing period and amount update together and that the legal links remain reachable with larger text enabled.

## Is the installed app loading the right Lovable deployment?

Compare the preview, your published web domain and the installed build. Add a recognizable label to the footer in preview, publish the change and check which version appears on the phone. If only the preview changed, check the production deployment before editing the native project.

[Lovable offers its own App Store publishing workflow](https://docs.lovable.dev/features/mobile-apps-app-store). If you use Despia with a hosted Lovable page, verify the URL configured in your build. A footer on that page can change with the web deployment. A bundled screen or native code change may require a new build. Replace the example privacy URL below and render both values as visible links.

```javascript
// Links rendered in the paywall footer, before the purchase button
const legalLinks = {
    privacy: 'https://yourapp.com/privacy',
    eula:    'https://www.apple.com/legal/internet-services/itunes/dev/stdeula/',
}
```

## Confirm and resubmit

Test both links from the paywall with a fresh session. Each should open the expected document without a sign-in redirect. Tell App Review which screen contains the links and follow the resubmission instructions for your case.

## The checklist

*   Applicable license terms in App Store Connect
    
*   Published privacy policy and Terms of Use links accessible from the paywall
    
*   Title, length, and price shown as text
    
*   Auto-renew and cancellation wording near the button
    

## Get it on the stores

[Connect your Lovable project to Despia](https://despia.com/) and check your production paywall on a phone before submitting the build.

[See the setup docs at setup.despia.com](https://setup.despia.com)