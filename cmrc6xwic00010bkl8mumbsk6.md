---
title: "TestFlight Build Not Showing on Your Phone? Here's Why"
seoTitle: "TestFlight Build Not Showing on iPhone? How to Fix It"
seoDescription: "TestFlight says No Builds Available or shows an old build? Check your iPhone, tester group, build status and beta review before uploading another iOS build."
datePublished: 2026-07-08T14:46:26.783Z
cuid: cmrc6xwic00010bkl8mumbsk6
slug: testflight-build-not-showing-on-your-phone-here-s-why
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6fb27e92-9e73-475a-9cda-b963fd077bb9.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6fb27e92-9e73-475a-9cda-b963fd077bb9.png
tags: ios, ios-app-development, ios-development, appstore, appreview, testflight

---

If your **TestFlight build isn't showing on your iPhone**, open TestFlight, tap the app and look for **Update**. If the app says **No Builds Available**, ask the developer to check one thing first. Can they see the exact build in the group that invited you?

A developer can install a build while everyone on the public link is still waiting. And if your phone already has the right build number but shows an old screen, you may be looking at a web deployment issue. Here's how to tell which problem you have before anyone uploads another build.

## What do you see in TestFlight?

| On your iPhone | Start here |
| --- | --- |
| The app is missing entirely | Open the invitation on this iPhone and accept it in TestFlight. For a public link, check the device and OS requirements under **Learn More** if shown. |
| The app shows **Open** but you expected **Update** | Compare the installed build number with the one the developer sent. Check the other builds available to you. |
| **No Builds Available** | Ask the developer to check the invited group, its assigned builds and any pending review. |
| The beta has expired | Ask for a newer eligible build. A fresh invitation can't extend an expired build. |
| You have the expected build but the old screen | Check the account, environment and deployed web app before rebuilding. |

## How to find the latest build on your iPhone

Let's say the developer asked you to test **2.4 (108)**. Your iPhone says **2.4 (107)**. Both are version 2.4, but you're one build behind.

1. Open **TestFlight** and tap the app to see its details. Check the number in parentheses.
2. If **Update** appears, tap it. If you're looking for a particular build, tap **Previous Builds** or **Versions and Build Groups** for Xcode Cloud. Choose the version and look for the build number.
3. If 108 is listed, install it and check the number again. If you only see 107, tell the developer exactly what you can see.

The days remaining on 107 tell you when **107** expires. They tell you nothing about access to 108. [Apple gives each build up to 90 days](https://testflight.apple.com/) from upload, even if you joined yesterday.

Here's a message you can copy and send privately. Replace the example details with yours.

> I accepted the email invitation on my iPhone 15 running iOS 18. I can open 2.4 (107). I expected 2.4 (108), but 108 isn't in the available builds. Can you check whether my group has 108?

If you joined through a public link, mention that instead. Leave out invitation links and redemption codes.

## The build is in App Store Connect. Why can't testers see it?

Open [App Store Connect](https://appstoreconnect.apple.com/apps), select your app and open **TestFlight**. Find the iOS version and build number. Then open the group that received the invitation. You're checking two separate lists.

| Example check | What you find |
| --- | --- |
| iOS builds for the app | 2.4 (107) and 2.4 (108) |
| Internal testing group | 2.4 (108) |
| External group linked to the invitation | 2.4 (107) |

In this example, uploading 109 would leave the original problem unsolved. The public link goes to the group that still has 107.

**For internal testing**, select the group under **Internal Testing**. If the build wasn't distributed automatically, click **Add Builds**, choose the eligible build and complete the prompts. Confirm the tester belongs to that group. [Apple explains manual and automatic distribution here](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/).

**For external testing**, select the correct external group, add the eligible build and complete any required TestFlight App Review. If you chose to notify testers manually, notify them once the build is approved. A build marked **TestFlight Internal Only** can't go to external testers. In that case you'll need an upload eligible for external distribution. See [Apple's external testing instructions](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/) or follow our [public link and external group walkthrough](https://blog.despia.com/testflight-no-builds-available-for-external-testers).

## What if the build is missing from App Store Connect too?

In the **TestFlight** tab, select iOS and check **Build Uploads**. Look for your upload by its version, build number and upload time.

- **Processing** means Apple is still processing the upload. If it stays there longer than 24 hours, [Apple recommends contacting support or filing feedback](https://developer.apple.com/help/app-store-connect/reference/app-uploads/build-upload-statuses/).
- **Failed** means you should open the upload details and resolve the reported error. Waiting for a tester to accept another invitation won't fix it.
- **Complete** means processing succeeded. Now check the [build's testing status](https://developer.apple.com/help/app-store-connect/reference/app-uploads/app-build-statuses/). **Missing Compliance** needs your export compliance response. **Ready to Submit** can be eligible for internal testing while external review is still ahead.
- **No matching upload** means you should check the build log, Apple team and app record. If the identifier differs, follow the [bundle ID troubleshooting guide](https://blog.despia.com/build-not-showing-in-testflight-fix-the-bundle-id) before changing your signing setup.

## How to send a web app to TestFlight with Despia

If you've built a web app and have only shared its website URL, your testers won't find it in TestFlight yet. You need an iOS build. You can keep your existing web app and [create the iOS app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=testflight-build-not-showing-on-your-phone-here-s-why&utm_content=home_1).

1. Publish the web app and open the production HTTPS URL on your iPhone. Sign in with a test account and check the screen you want testers to try.
2. In your Despia project, enter that URL under **Dynamic App Store Source**. For an existing iOS app, use the bundle identifier and Apple team that own the listing.
3. Open **Publish → iOS → Build Settings** and connect your Apple developer team using the [App Store Connect credentials guide](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Complete the required assets and build settings.
4. Follow the [automatic iOS publishing steps](https://setup.despia.com/deployment/apple-ios/automatic). Start the build and record the version and build number from the output. Check the upload result, then find those same numbers in App Store Connect.
5. Add the processed, eligible build to your test group. Ask a tester in that group to install it and send back the number they see.

**Already on 108, but the screen still looks old?** Open the production URL in Safari using the same test account. If both show the old screen, check which web deployment is live. If Safari shows the new screen, compare the project's configured source URL and the installed app's session before deciding whether you need another native build.

The final check is simple. Ask the person who originally reported the issue to open the app from TestFlight, confirm **2.4 (108)** and try the changed screen. That verifies both the build they received and the change they needed to test.