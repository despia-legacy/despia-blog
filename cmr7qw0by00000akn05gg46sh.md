---
title: "Publish a Base44 Mobile App on iOS and Android"
seoTitle: "Publish a Base44 Mobile App on iOS and Android"
seoDescription: "Publish a Base44 mobile app with Despia. Verify the deployment, set the app identifiers, prepare iOS and Android test builds and check store access."
datePublished: 2026-07-05T12:05:59.881Z
cuid: cmr7qw0by00000akn05gg46sh
slug: convert-base44-to-a-mobile-app-and-publish-it
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c45c81cd-3b32-49ed-a255-9b5d993802fd.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c45c81cd-3b32-49ed-a255-9b5d993802fd.png
tags: webview, mobile-app, web-to-app, base44

---

Have your Base44 project open and ready to publish? [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=convert-base44-to-a-mobile-app-and-publish-it&utm_content=home_1) can turn the published web app into both store builds. Use this checklist if you’re the person submitting the listings and someone else built the project.

## What to get from your Base44 builder

1. Ask for the published URL of the customer app. [Open Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=convert-base44-to-a-mobile-app-and-publish-it&utm_content=studio_1) and enter it in **Dynamic App Store Source**.
2. Get a test login with sample records. Confirm that login works outside the Base44 editor. If an invitation is required, arrange one that still works when the reviewer arrives.
3. Add the final artwork and name. Choose the iOS bundle ID and Android package name. Check which business owns the developer accounts.

## Prepare both uploads

| | iPhone | Android |
| --- | --- | --- |
| Create the record | [Register the identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and choose the main ID in App Store Connect | Register the name from Project → Android → Bundle ID and create the Play listing |
| Build in Despia | [Connect the App Manager key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) under Publish → iOS → Build Settings → Add Development Team, then publish for iOS | Open Publish App → Google Android and [download the signed AAB](https://setup.despia.com/deployment/google-android/automatic) |
| Install | Assign the processed build to an internal TestFlight group and invite an eligible tester | Upload to Internal testing, complete signing, roll out and share the opt-in link |
| Submit | Attach the build, click Add for Review and [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/) | Complete [required testing](https://support.google.com/googleplay/android-developer/answer/14151465), select the tested bundle for [production](https://support.google.com/googleplay/android-developer/answer/9859348) and send changes for review |

An APK is useful for a direct Android installation. Use the AAB for Play. Before submitting, add screenshots, privacy disclosures, support information and reviewer access to each listing. Check Data safety in Play Console.

If your reviewer needs a paid account, [check the Base44 purchase flow](https://blog.despia.com/how-to-get-base44-in-app-purchases-approved) and [test Restore Purchases](https://blog.despia.com/base44-restore-purchases-fix-guideline-3-1-1) before sending review instructions.

## Give the reviewer a short route into your app

For a customer portal, a review note could say this.

> Sign in with the supplied test account. Open Requests, choose Sample Request and add a comment. Reopen the request to see the saved comment. The sample account is isolated from customer records.

Try those steps yourself on each store build. If the record is missing or a permission prompt blocks the task, correct the sample account before submission. [Follow the full Base44 walkthrough](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) for setup and native code.
