---
title: "App Store Guideline 3.1.2: Check EULA Links by Storefront"
seoTitle: "App Store Guideline 3.1.2: Check EULA Links by Storefront"
seoDescription: "Resolve a Guideline 3.1.2 subscription rejection. Compare localized App Store descriptions, license links and the paywall in the submitted iPhone build."
datePublished: 2026-07-09T12:30:09.594Z
cuid: cmrdhihm400000aj9dvlifbrw
slug: fix-guideline-3-1-2-subscription-eula-rejections
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/40e1c076-75f9-4444-9f03-b404da363233.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/40e1c076-75f9-4444-9f03-b404da363233.png
tags: ios, ios-app-development, appstore, eula

---

If Apple’s Guideline 3.1.2 notice asks for a functional Terms of Use link, first identify the language and storefront the reviewer used. A link in your default description may be missing from another localization.

For a Despia iOS release, compare the exact storefront and language mentioned in the notice with the ones on your own phone. If your English page works and another language fails, trace its destination before editing the subscription product.

For the iPhone upload and review steps, see the [web app guide to the App Store and Google Play](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## Where should I check the subscription agreement?

Open the version you submitted in App Store Connect. Keep the reviewer’s message beside the listing and record which item is missing or inaccessible.

| Item | What to compare |
| --- | --- |
| Standard license | If you use [Apple’s standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), check the link in the affected app description. |
| Custom license | Check the agreement and applicable regions in [App Store Connect](https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement/). Verify the paywall opens the applicable terms. |
| Privacy policy | Test the privacy URL separately. A working privacy page doesn’t replace the subscription terms. |
| Purchase information | Compare the plan name, benefits, duration and full renewal price with the product the customer selects. |

See [Apple’s subscription guidance](https://developer.apple.com/app-store/subscriptions/) for how to present the offer before purchase.

## How do I reproduce a localization problem?

1. Choose one affected storefront and language. Compare its app description with the default language. Check where each link ends up after any redirects.
2. Open the submitted build with the reviewer’s account type. Visit the purchase screen without an existing subscription and open both documents.
3. Return to the plan selector. Verify the selected product, currency, trial terms if applicable and total renewal amount. Device language alone doesn’t establish the customer’s store region.
4. Save a short record of the build number, storefront, language, screen and final URL. Repeat the failing step after your change.

## Which change goes back to Apple?

Correct listing text in App Store Connect. If a hosted page was broken, open it from the submitted build to confirm the fix. A correction inside the packaged app requires a new build. Follow the instructions in Apple’s message for resubmission.

Use the [review response example](https://blog.despia.com/guideline-3-1-2-eula-rejection-the-fast-fix) to describe the exact location you changed. For an app using [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=fix-guideline-3-1-2-subscription-eula-rejections&utm_content=home_1), check the [build update instructions](https://setup.despia.com/editor/publishing-an-update) before deciding whether to rebuild.
