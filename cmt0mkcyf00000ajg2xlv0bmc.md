---
title: "How to Build a Base44 Mobile App You Own"
seoTitle: "How to Build a Base44 Mobile App You Own"
seoDescription: "Publish your Base44 app through your own Apple and Google accounts with Despia. Choose a domain, keep signing access and verify who controls each listing."
datePublished: 2026-08-19T21:49:59.336Z
cuid: cmt0mkcyf00000ajg2xlv0bmc
slug: how-to-build-a-base44-mobile-app-you-own
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6b32c542-ae43-4682-8d98-0e2079565e5d.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6b32c542-ae43-4682-8d98-0e2079565e5d.png
tags: android-app-development, ios, android, ios-app-developer, ios-app-development, ai-tools, ai-agents, base44

---

If an agency is turning your Base44 web app into a mobile app, whose name goes on the App Store listing? With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=how-to-build-a-base44-mobile-app-you-own&utm_content=home_1) you can use your own Apple and Google developer accounts. Give the people helping you the access they need while keeping the accounts with your business.

## Start with a URL your team controls

Publish your project in Base44. If you have a custom domain, make sure someone at your business can manage its DNS. [Create the Despia project](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=how-to-build-a-base44-mobile-app-you-own&utm_content=studio_1) and set **Dynamic App Store Source** to the published URL. Open it as an ordinary customer to check that signing in doesn’t require a builder account.

Choose a display name and app icon. Before creating store records, ask the owner of each account to confirm these details.

| Item | What your team should be able to do |
| --- | --- |
| Base44 project | Publish the customer site and manage collaborators |
| Apple Developer | See the main bundle ID and the extension identifiers |
| App Store Connect | Open the app, inspect builds and manage team access |
| Play Console | Find the package, view app signing details and manage releases |
| Despia | Access the project and its publishing settings |

## Put the iPhone app under your Apple team

[Register the identifiers](https://setup.despia.com/deployment/apple-ios/automatic) with the intended team. Create the App Store Connect record with the primary bundle ID. Have an authorized person connect an [App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) through **Publish → iOS → Build Settings → Add Development Team** in Despia. Upload the .p8 file there with its Key ID and Issuer ID. Don’t send the file in chat.

Select **Publish App**, then check the processed build appears in your own App Store Connect account. Add it to an internal TestFlight group and invite an eligible colleague. Have them install and complete a normal customer task. Attach the tested build, complete the listing, privacy and review details and choose **Add for Review** followed by [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

## Keep control of the Google Play release

Copy **Project → Android → Bundle ID** and register that package name in the company Play Console account. Create your app. In Despia open **Publish App → Google Android** and [generate the signed AAB](https://setup.despia.com/deployment/google-android/automatic). An APK can be installed directly for a quick test.

1. Create an internal test release. Upload the bundle and follow the Play App Signing prompts. Document who manages the upload key and who can request recovery. Keep private material in secure storage.
2. Roll out to the test group. Have a second authorized team member find the release in Play Console and install from the opt-in link.
3. Complete the store listing, Data safety and reviewer access. After [required testing](https://support.google.com/googleplay/android-developer/answer/14151465), [create a production release](https://support.google.com/googleplay/android-developer/answer/9859348) and send pending changes for review.

Before handing over the app, ask the new owner to [send a Base44 test notification with OneSignal](https://blog.despia.com/base44-push-notifications-with-onesignal-native) from an account the business controls. Confirm it reaches the test phone without help from the original builder.

## What happens at handover?

Have someone on your team open the Base44 editor, Despia Studio and both store consoles without using an agency login. If any account is missing, resolve it while both sides are available. Control of a store listing doesn’t establish ownership of the source code, creative assets or customer data. Confirm those separately in your agreement.

Taking over an existing listing? [Find the Base44 bundle ID and Android package name](https://blog.despia.com/base44-bundle-id-and-package-name-what-to-know) in the existing release before creating another identifier.