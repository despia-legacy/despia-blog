---
title: "Do You Need a Mac to Ship an iOS App With Despia?"
seoTitle: "Do You Need a Mac to Ship an iOS App With Despia?"
seoDescription: "Take your web app from Windows or Linux to TestFlight with Despia. Connect your Apple developer account, install on an iPhone and submit for review."
datePublished: 2026-12-28T04:20:01.430Z
cuid: cmy6rqotm000202kz8grp9q0q
slug: ship-ios-app-without-mac-testflight-build-check
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d900cb19-ba5c-445e-9c25-cd08882d6624.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d900cb19-ba5c-445e-9c25-cd08882d6624.png
tags: ios, web-development, testflight

---

You can publish your web app to the App Store from Windows or Linux with [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=ship-ios-app-without-mac-testflight-build-check&utm_content=home_1). Despia runs the iOS build in the cloud. You still need access to an Apple Developer team and someone with an iPhone who can test the result.

## What can I do from a browser?

[Create a project in Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=ship-ios-app-without-mac-testflight-build-check&utm_content=studio_1). Paste your published URL into **Dynamic App Store Source**, then set your app name, artwork and iOS bundle ID. Choose the page a new customer should see on opening the app. Your computer can be switched off when the tester launches it, so use a host reachable over HTTPS.

## How does Apple receive the app?

1. [Register the bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic) using your Apple Developer account. Create the iOS record in App Store Connect, selecting the main identifier.
2. Create an App Manager team API key in App Store Connect. Save its private .p8 file securely. In Despia choose **Publish → iOS → Build Settings → Add Development Team**. [Supply the key file and both IDs](https://setup.despia.com/deployment/apple-ios/publishing-credentials) and save.
3. Use **Publish App** to start the iOS build. Despia handles the build and upload. Once Apple finishes processing, open TestFlight in App Store Connect. Add the build to an internal group and invite an eligible team member.

## What should my iPhone tester send back?

Ask them to install with TestFlight, open the app from its icon and complete one task using a fresh account. Have them send you the screen they landed on, the result of the task and the first place they needed help. If a required field is missing or covered by the keyboard, ask which iPhone they used and try the fixed form again before submission.

Prepare screenshots of the finished app, fill out privacy information and supply review access. Attach the build to the iOS listing, choose **Add for Review** and click [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). You can check the review status from the same browser.

## When would I still want a Mac?

Local Xcode debugging, running Apple's iOS Simulator and custom native project work are good reasons to use a Mac. When the work is in the web interface and the native build is handled by [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=ship-ios-app-without-mac-testflight-build-check&utm_content=home_2), you can keep your current development machine. Budget time for a real iPhone test before you select that build for App Review.

If signing stops with error 65, [check the registered bundle identifiers](https://blog.despia.com/ios-build-error-65-register-your-bundle-ids) against the project you’re trying to build.