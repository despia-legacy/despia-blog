---
title: "How to Get a Lovable App Onto Both App Stores"
seoTitle: "How to Get a Lovable App Onto Both App Stores"
seoDescription: "Compare Lovable’s Expo workflow with shipping your existing web interface through Despia. Prepare iPhone and Android builds for store submission."
datePublished: 2026-07-30T07:31:36.069Z
cuid: cms773fgb00010ahq1l74dfr9
slug: lovable-to-mobile-app-how-to-get-on-the-stores
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8f4d46af-78fb-4a80-80c0-fc2ebb58dfd0.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8f4d46af-78fb-4a80-80c0-fc2ebb58dfd0.png
tags: android-app-development, ios, android, ios-app-development, ai-tools, appstore, ai-agents, googleplay, lovable

---

If your Lovable website already works well on a phone, you can take that interface to both app stores with [Despia](https://despia.com/). You keep one set of pages for the website and the installed apps.

## Which Lovable project should I use?

[Lovable’s mobile workflow](https://docs.lovable.dev/features/mobile-apps) lets you build a dedicated mobile interface with Expo and React Native. If that’s the project you’ve built, use its mobile publishing workflow. The Despia route below starts with the hosted web app.

Publish the web project. [Create an app in Studio](https://v3.despia.com/) and set **Dynamic App Store Source** to the published URL. If you’ve built a restaurant app, pick the route that displays the menu and lets customers order. Try changing an item’s availability in Lovable’s connected backend and reopening the menu.

## One menu, two store listings

Set the name, icon and platform identifiers in Despia. The two accounts can use the same menu and order history. Each store needs its own app record.

1. **Apple**. [Register your bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic), then choose the main one in App Store Connect. Use **Publish → iOS → Build Settings → Add Development Team** to [connect the App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Publish the iOS build and assign it to an internal TestFlight group after processing. Invite an eligible team member to try a test order.
2. **Google**. Register the package name from **Project → Android → Bundle ID** in Play Console and create the app. Choose **Publish App → Google Android**. An APK works for a direct test. [Build a signed AAB](https://setup.despia.com/deployment/google-android/automatic) and upload it to an internal testing release for Play. Complete signing, roll out and install from the tester invitation.

## Check the order before you open to customers

Mark an item unavailable while it’s in the test cart. Try checking out on both phones. The server should reject the unavailable item and the menu should explain how to finish the order. Give reviewers a way to run the flow without placing a real delivery.

Add screenshots, privacy disclosures and review access. In App Store Connect attach the build, use **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). In Play Console complete Data safety and any [required closed test](https://support.google.com/googleplay/android-developer/answer/14151465). When eligible, [create a production release](https://support.google.com/googleplay/android-developer/answer/9859348) using the tested bundle and submit pending changes.

For a product that sells digital subscriptions, [see the Lovable and RevenueCat walkthrough](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

When an order is ready, [notify the customer with OneSignal](https://blog.despia.com/lovable-push-notifications-with-onesignal-native). Use a [Lovable deep link](https://blog.despia.com/lovable-deep-links) to bring them back to that order and check that another account cannot open it.

For the iPhone submission, [run the Lovable App Store review checklist](https://blog.despia.com/lovable-app-store-approval-the-rejection-checklist) while signed in with the account you plan to give the reviewer.