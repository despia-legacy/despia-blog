---
title: "Guideline 3.1.2 EULA Rejection: The Fast Fix"
seoTitle: "Guideline 3.1.2 EULA Rejection: The Fast Fix"
seoDescription: "Identify whether an Apple subscription rejection concerns the listing, paywall or a broken link. Check the correct EULA and prepare a precise review reply."
datePublished: 2026-07-24T08:48:24.293Z
cuid: cmryp736o00010ahx78rog0k9
slug: guideline-3-1-2-eula-rejection-the-fast-fix
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/55d898c9-34c7-4b5f-bfbb-5a087511c24a.png
tags: ios, ios-app-developer, ios-app-development, appstore, eula, appreview

---

A Guideline 3.1.2 rejection can point to the App Store listing, the purchase screen or both. Read the reviewer’s message before changing the app. A missing description link and a paywall link that opens a blank page need different fixes.

If you used Despia to [connect store purchases](https://setup.despia.com/store-rejections/common-rejection/in-app-purchases), save two pieces of evidence before editing. Copy the localized listing text and record which paywall the installed build displays. The listing and paywall can be maintained by different people.

For the handoff from a tested paywall to App Store Connect, see the [Despia web app submission guide](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## What should I check on the purchase screen?

For an auto-renewable subscription, the app itself must clearly show:

*   The subscription title
    
*   The length of the subscription
    
*   The price, and the price per unit if relevant
    
*   A functional privacy policy link
    
*   A functional Terms of Use (EULA) link
    

[Apple’s subscription page](https://developer.apple.com/app-store/subscriptions/) also calls for links to the privacy policy and Terms of Use in the App Store metadata.

## The EULA link

If you rely on Apple’s standard license, its public URL is

`https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`

Check the agreement against the one shown to subscribers.

1.  If you use the standard agreement, include its link in your app description. For a [custom license](https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement/), check the agreement and territories configured under App Information.
    
2.  On the device, follow the links from the purchase screen. Confirm that the documents match the product and language under review.
    

If the store listing is localized, inspect the affected language as well as your default description. A link can be present in one version and missing in another.

## Show the terms, do not just price a button

Show the full cost and billing period before the purchase action. Add renewal and cancellation information that matches your plan.

If you offer a trial, compare what the page says today with the charge that begins when the trial ends. Check the renewal interval and the full price in the customer’s storefront. A monthly equivalent on its own can leave the actual annual charge unclear.

## Does the fix require a new build?

| Where the issue appears | What to change | What to verify |
| --- | --- | --- |
| Store listing only | Edit the affected metadata in App Store Connect | Check the saved description or license for the relevant locale |
| Hosted paywall | Update the published page | Reopen the submitted build and follow both links |
| Bundled interface or native code | Correct the implementation and prepare a replacement build if required | Test the build number you intend to submit |

With a Despia app loading a hosted paywall, a web deployment can correct a broken link. Check what the installed version actually displays and follow the instructions in App Store Connect. Apple decides whether further review is needed.

## What should I tell App Review?

Give the reviewer a reproducible path. For example, adapt this reply only after testing each step.

> We updated the Terms of Use link in the English app description. In build [number], sign in with the review account, open Settings, then choose Upgrade. The Terms of Use and Privacy Policy links are below the plan selector.

[Use Despia to test your web paywall in an installed app](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=guideline-3-1-2-eula-rejection-the-fast-fix&utm_content=home_1) before submitting it for review.

[Learn more at setup.despia.com](https://setup.despia.com)

For a subscription page shared with your website, [check the WebView EULA link](https://blog.despia.com/web-app-eula-rejection-fix-guideline-3-1-2) from inside the paywall before resubmitting.