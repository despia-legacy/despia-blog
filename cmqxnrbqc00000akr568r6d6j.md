---
title: "Publish Base44 to AppStore: Despia vs Base44 Mobile Submit"
seoTitle: "Publish Base44 to AppStore: Despia vs Base44 Mobile Submit"
seoDescription: "Compare Base44 Mobile Submit with Despia for App Store publishing. Build a signed iOS app, test native features in TestFlight and submit it to Apple."
datePublished: 2026-06-28T10:40:40.754Z
cuid: cmqxnrbqc00000akr568r6d6j
slug: publish-base44-to-appstore-despia-vs-base44-mobile-submit
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7023bf35-2e6c-4276-b7c1-867fc2f8e011.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7023bf35-2e6c-4276-b7c1-867fc2f8e011.png
tags: webview, base, appstore

---

If you want to publish a Base44 project to the App Store, you can use [Base44’s store preparation tools](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores) or connect the published web app to [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=publish-base44-to-appstore-despia-vs-base44-mobile-submit&utm_content=home_1). The choice depends on the mobile features you need to ship.

## What changes when I use Despia?

With Base44’s own publishing flow you prepare the store file from the builder. With Despia you keep the web project in Base44, configure the iOS build in Studio and use the Despia SDK for the native features you choose.

[Create your Despia project](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=publish-base44-to-appstore-despia-vs-base44-mobile-submit&utm_content=studio_1) and paste the published URL into **Dynamic App Store Source**. Try signing in with an ordinary customer account. If you already have an app in the store, verify access to its Apple team and identifiers before attempting to replace it.

## Compare the actual customer experience

| Requirement | What to demonstrate in each candidate build |
| --- | --- |
| Member login | A returning customer can access their existing records |
| Scan an NFC tag | A compatible phone opens the intended record and handles an unknown tag |
| Restore a subscription | A paying customer can recover eligible access on another device |
| Open a push notification | The correct authorized screen opens even from a cold start |

Choose the rows relevant to your product. For example, see [the Base44 NFC guide](https://blog.despia.com/base44-nfc-mobile-app) or [the RevenueCat setup](https://blog.despia.com/base44-revenuecat-setup-storekit-and-play-billing). Check your current Base44 build before assuming any capability is missing.

## Submit the Despia build to Apple

1. Choose the app name, icon and bundle ID. [Register the identifiers for the features in your build](https://setup.despia.com/deployment/apple-ios/automatic) and select the main ID in App Store Connect.
2. Generate an App Manager team API key in App Store Connect. Under **Publish → iOS → Build Settings → Add Development Team** in Despia, [upload the .p8 file and enter the Key ID and Issuer ID](https://setup.despia.com/deployment/apple-ios/publishing-credentials).
3. Complete native feature setup, choose **Publish App** for iOS and wait for Apple to process the upload. Add the build to an internal TestFlight group and invite an eligible tester.
4. Run the relevant tests above. Provide screenshots, privacy details, a working review account and specific instructions for hardware-dependent features. Select the tested build, choose **Add for Review** and [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

For Android, [use the same Base44 deployment for Google Play](https://blog.despia.com/convert-a-base44-app-to-android-and-publish-it).
