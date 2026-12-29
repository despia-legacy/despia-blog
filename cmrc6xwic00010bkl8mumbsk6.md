---
title: "TestFlight Build Not Showing on Your Phone? Here's Why"
seoTitle: "TestFlight Not Showing the Latest Build on iPhone?"
seoDescription: "TestFlight says No Builds Available on your iPhone? Check the invitation, tester group, beta review and build expiry before uploading another iOS build."
datePublished: 2026-07-08T14:46:26.783Z
cuid: cmrc6xwic00010bkl8mumbsk6
slug: testflight-build-not-showing-on-your-phone-here-s-why
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1ff8e843-02a7-4c0c-9826-08df6fba579f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1ff8e843-02a7-4c0c-9826-08df6fba579f.png
tags: ios, ios-app-development, ios-development, appstore, appreview, testflight

---

If TestFlight says “No Builds Available” on your iPhone, ask the developer for the build number and the group that received it. A build can appear in App Store Connect while your group still has no version to install.

If you’re the developer using Despia, check the uploaded build number and send the tester the exact version to look for. If you’re the tester, include the invitation type and your iOS version in your reply. Keep invitation links private.

## Does TestFlight show an old build or no build at all?

Say the developer sent version **2.4 (108)**. Your phone shows **2.4 (107)**. The version matches, but you’re still testing the previous build. Tell the developer both numbers so they can look for 108 in your group.

| What you see on iPhone | What to do first |
| --- | --- |
| An older build with days remaining | Open the app’s page in TestFlight and check whether an update is offered. The time remaining belongs to the older build. |
| No Builds Available | Check whether your invitation is for the same group as the new build. A developer with internal access may see a different list. |
| A public invitation mentions device requirements | Tap **Learn More** and compare the required device and OS with the device you plan to use. |
| An expired beta | Ask for a newer eligible build. The testing window starts when the developer uploads the build. Accepting a new invitation does not restart that clock. |

[Apple’s tester instructions](https://testflight.apple.com/) explain invitation criteria, automatic updates and where to see the remaining test period.

## What should I send the developer?

Open the latest invitation on the device you want to test with. Accept it in TestFlight if you haven’t already. If the app is there but an older version is showing, compare the build number as well as the version. Two builds can share the same version number.

If another tester has the update, ask whether you’re in the same group. Send the developer your invitation email address, device model, iOS version and the build number you see. Keep invitation links and redemption codes private.

## How to check the build in App Store Connect

Open your app in [App Store Connect](https://appstoreconnect.apple.com/apps) and select TestFlight. Find the exact build number before changing anything.

| What you see | What to check next |
| --- | --- |
| No upload for this build | Check the delivery log and the selected team. If the log mentions a bundle ID, [compare it with the app record](https://blog.despia.com/build-not-showing-in-testflight-fix-the-bundle-id). |
| Processing or missing compliance information | Wait for processing or answer the outstanding export compliance questions. |
| Build available to one group only | Open the intended group and check both its builds and its testers. |
| Expired build | Distribute a newer eligible build. Apple allows up to 90 days of testing per build. |

## Why can I install it but my customer can’t?

You might be an internal tester while your customer is external. Open the [internal testing group](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/) and check whether builds are distributed automatically or manually. If you use manual distribution, add the eligible build to that group.

For a customer, open the [external testing group](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/). Check the build’s beta review status and whether testers have been notified. A build uploaded as **TestFlight Internal Only** can’t go to external testers. You’ll need an eligible upload for them.

If the build is visible to you but an invited tester sees nothing, [check external TestFlight availability](https://blog.despia.com/testflight-no-builds-available-for-external-testers) with the exact invitation the tester received.

## How do I know the fix worked?

Have one tester from the affected group install the update and read back the build number. If it matches, you’ve verified distribution all the way to the device.

If you use [Despia](https://despia.com/), follow the [iOS deployment guide](https://setup.despia.com/deployment/apple-ios/automatic) for delivery and [Apple’s TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) for distribution.