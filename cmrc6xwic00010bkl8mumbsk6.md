---
title: "TestFlight Build Not Showing on Your Phone? Here's Why"
seoTitle: "TestFlight Build Not Showing on Your Phone? Here's Why"
seoDescription: "TestFlight says No Builds Available on your iPhone? Check the invitation, tester group, beta review and build expiry before uploading another iOS build."
datePublished: 2026-07-08T14:46:26.783Z
cuid: cmrc6xwic00010bkl8mumbsk6
slug: testflight-build-not-showing-on-your-phone-here-s-why
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4bc365c1-45af-45ce-b506-aa4610b7a868.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4bc365c1-45af-45ce-b506-aa4610b7a868.png
tags: ios, ios-app-development, ios-development, appstore, appreview, testflight

---

If TestFlight says “No Builds Available” on your iPhone, ask the developer for the build number and the group that received it. A build can appear in App Store Connect while your group still has no version to install.

If you’re the developer using Despia, check the uploaded build number and send the tester the exact version to look for. If you’re the tester, include the invitation type and your iOS version in your reply. Keep invitation links private.

## What can I check on my phone?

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

## How do I know the fix worked?

Have one tester from the affected group install the update and read back the build number. If it matches, you’ve verified distribution all the way to the device.

If you use [Despia](https://despia.com/), follow the [iOS deployment guide](https://setup.despia.com/deployment/apple-ios/automatic) for delivery and [Apple’s TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) for distribution.
