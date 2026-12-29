---
title: "Convert a Base44 App to Android and Publish It"
seoTitle: "Convert a Base44 App to Android and Publish It"
seoDescription: "Publish a Base44 web app on Google Play with Despia. Create an Android App Bundle, invite testers and check whether your account needs closed testing."
datePublished: 2026-08-07T16:33:55.759Z
cuid: cmsj5zokb00000ajbekdc7yef
slug: convert-a-base44-app-to-android-and-publish-it
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5cc538f2-1c80-4def-a407-0ea34b2c761d.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5cc538f2-1c80-4def-a407-0ea34b2c761d.png
tags: android-app-development, mobile-app-development, android, google-play, mobile-development, base44

---

You can keep the app you built in Base44 and publish it on Google Play with [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=convert-a-base44-app-to-android-and-publish-it&utm_content=home_1). Your Base44 deployment still serves the screens and customer data. Despia creates the Android package your testers install.

## Publish the right Base44 address

Use the [Base44 publishing setup](https://setup.despia.com/platform-support/base44). Open your published URL in a fresh browser session. Try a regular member account instead of the builder account. If the product needs an invitation, create one for a tester.

[Open Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=convert-a-base44-app-to-android-and-publish-it&utm_content=studio_1), create a project and enter that URL in **Dynamic App Store Source**. Choose your app name and icon. If your product serves multiple organizations, use a shared sign-in route so each customer reaches the right workspace.

## Generate the Android file

1. In Despia go to **Project → Android → Bundle ID**. Register that exact package in your verified Play Console account and create the app. Use a package name your business controls.
2. Open **Publish App → Google Android**. For a direct install on a test phone, choose APK. For Play select **AAB**. Follow [the Android build instructions](https://setup.despia.com/deployment/google-android/automatic) and download your signed Android App Bundle.
3. In **Play Console → Testing → Internal testing**, create a release. Complete the signing steps and upload the AAB. Add release notes and roll out the test.
4. Select the test group and send the opt-in link. The Google account that accepts the invitation can differ from the email your tester uses to sign in to Base44.

## Give your testers a real customer task

For a team app, invite two members to different workspaces. Have each create one record on Android. Ask them to reopen it from the web app and then try the other workspace’s private link. The server should refuse unauthorized access even when someone knows the address.

If login returns to a browser without a session in the installed app, test the actual provider’s callback before continuing. [Despia’s Base44 sign-in guide](https://blog.despia.com/base44-google-login-native-sign-in) covers a Google login path.

## Does my Play account need 12 testers?

[Google’s closed testing rule](https://support.google.com/googleplay/android-developer/answer/14151465) applies to personal developer accounts created after November 13, 2023. At least 12 testers must remain opted in continuously for 14 days before you apply for production access. A list of invitations alone doesn’t meet that condition. Internal tests are separate.

Use a closed track when required. Ask testers to report problems with the invitation flow, roles and saving data. Record the changes you made so you can answer the production access questions accurately.

## Publish to customers

Complete your store listing and upload screenshots from the installed app. Include your privacy policy, Data safety responses and any required declarations. Under App access give reviewers usable sign-in details, including the organization they should select. Use sample data without real customer records.

When you have production access, [prepare the production release](https://support.google.com/googleplay/android-developer/answer/9859348). Choose the tested AAB from your library, select countries and regions and review any errors. Send outstanding changes for review from **Publishing overview**.

Building a fitness app? [Connect Base44 to Android Health Connect](https://blog.despia.com/base44-android-health-connect-blood-glucose) before creating your test release. Ask a tester to decline access and verify the screen distinguishes unavailable data from a day with no recorded samples.

[Build your Android app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=convert-a-base44-app-to-android-and-publish-it&utm_content=home_2) or [publish the same Base44 project for iPhone](https://blog.despia.com/convert-a-base44-app-to-ios-and-publish-it).
