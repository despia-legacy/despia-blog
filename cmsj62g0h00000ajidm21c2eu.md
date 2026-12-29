---
title: "Convert a Base44 App to iOS and Publish It"
seoTitle: "Convert a Base44 App to iOS and Publish It"
seoDescription: "Convert a Base44 web app to an iOS app using Despia. Connect the live URL, test your account and payment flow on iPhone and prepare the App Store release."
datePublished: 2026-08-07T16:36:04.645Z
cuid: cmsj62g0h00000ajidm21c2eu
slug: convert-a-base44-app-to-ios-and-publish-it
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/93aee4ff-621f-40e8-b24a-df8d042c5f0b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/93aee4ff-621f-40e8-b24a-df8d042c5f0b.png
tags: ios, ios-app-developer, mobile-app, ios-app-development, appstore, base44

---

You can publish your Base44 web app on the iPhone App Store using [Despia](https://despia.com/). Keep your existing Base44 login, pages and database. You’ll give Despia the published web address and connect the Apple Developer team that should own the app.

## Start with the Base44 customer login

[Publish your Base44 project](https://setup.despia.com/platform-support/base44) and open the HTTPS address on an iPhone. Copy that published URL into **Dynamic App Store Source** in [Despia Studio](https://v3.despia.com/). Choose your mobile name and icon.

If customers use a private workspace, try signing in as a member without admin privileges. Create a harmless test record. You’ll use it to confirm you connected the right account in TestFlight.

## Create your app in Apple’s developer tools

1. Enroll in the Apple Developer Program under the individual or organization that should publish the app. Make sure you have access to that team in App Store Connect.
2. Pick an explicit bundle ID in Despia. Follow [the iOS setup guide](https://setup.despia.com/deployment/apple-ios/automatic) to register the main app and identifiers for included extensions. Configure the capabilities your actual build needs.
3. Open **App Store Connect → Apps → + → New App**. Select iOS, your app name, primary language and matching main bundle ID. Supply an internal SKU you can recognize.
4. Generate an App Store Connect API team key with **App Manager** access. Secure the .p8 download and record the Key ID and Issuer ID. Never give these credentials to Base44 chat.

## Build the iPhone app with Despia

In **Publish → iOS → Build Settings → Add Development Team**, [enter the two IDs and upload the key](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Save and start **Publish App** for iOS. Wait for Apple to process the upload. Add the build to an internal TestFlight group and invite an eligible member of the team.

Install from TestFlight. Sign in as the customer from the first step and open the record. Edit one field on your phone and refresh the website. If it’s missing, check the customer account and which published project your build opens.

## What should I check before submitting a paid app?

If the app sells digital features, review [Apple’s payment rules](https://developer.apple.com/app-store/review/guidelines/#business) for your product and storefront. If you use [RevenueCat with Base44](https://blog.despia.com/base44-revenuecat-setup-storekit-and-play-billing), configure products before testing. Try a sandbox purchase, a cancellation and a restore. Confirm a second Base44 user can’t see the first user’s paid records.

## Submit the tested build

Upload screenshots showing the main customer task. Complete app privacy, age rating and support details. Put the test login in the review access fields. For a project tracker, your notes might read like this.

> Sign in with the supplied member account. Open Projects, select Sample Project and add a comment. The sample workspace has no live customers.

Choose the tested build on the iOS listing and include any required purchase submissions. Click **Add for Review** and then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). Check the submission status in App Store Connect.

If your app offers [native Sign in with Apple in Base44](https://blog.despia.com/base44-apple-login-native-sign-in), have a tester sign in again after closing the app. Verify the same customer record opens before testing an upgrade.

[Start your Base44 iPhone build](https://despia.com/). For Android, follow the [Google Play publishing guide](https://blog.despia.com/convert-a-base44-app-to-android-and-publish-it).

If you’re still choosing a publishing route, [compare Base44 Mobile Submit and Despia for the App Store](https://blog.despia.com/publish-base44-to-appstore-despia-vs-base44-mobile-submit) with the same iPhone release in mind.