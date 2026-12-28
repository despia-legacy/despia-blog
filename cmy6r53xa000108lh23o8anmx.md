---
title: "TestFlight “No Builds Available” for External Testers"
seoTitle: "TestFlight “No Builds Available” for External Testers"
seoDescription: "See “No Builds Available” in TestFlight? Check tester groups, internal-only uploads, beta review and public link criteria before uploading a new build."
datePublished: 2026-12-28T04:03:14.565Z
cuid: cmy6r53xa000108lh23o8anmx
slug: testflight-no-builds-available-for-external-testers
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dfc14bff-3bdf-4508-a7a9-da24e9fb766f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dfc14bff-3bdf-4508-a7a9-da24e9fb766f.png

---

You can install your iOS app through TestFlight. Your customer opens the invitation and sees “No Builds Available.” Before you send another build, compare the group that gave you access with the group behind their invitation. Your own phone can be a perfectly good test of the app and a poor test of the invitation.

If you uploaded through [Despia](https://despia.com/), match the version and build number in [your iOS release](https://setup.despia.com/deployment/apple-ios/automatic) to the ones assigned to the tester’s group. An upload receipt alone won’t tell you who can install it.

This walkthrough assumes the developer can already see the build in App Store Connect. If the upload itself is missing, start with [the bundle ID check](https://blog.despia.com/build-not-showing-in-testflight-fix-the-bundle-id). If the app is missing from your own phone, try [our device troubleshooting guide](https://blog.despia.com/testflight-build-not-showing-on-your-phone-here-s-why).

## Can anyone in the external group install this exact build?

Ask for the version and build number from a successful install. “I installed 2.0” can mean 2.0 (41) while you're investigating 2.0 (42). In App Store Connect, open Apps, choose your app, select TestFlight and compare the groups under Internal Testing and External Testing.

Here's a sample release log. Use group names in your notes instead of copying private invitation links or tester email addresses into a support ticket.

```text
Build         Group          Audience    Result
2.0 (41)      Customers      external    Installed last week
2.0 (42)      Team           internal    Installed today
2.0 (42)      Customers      external    Missing from group
```

The second line proves that build 42 runs on one team device. The third tells you where to look next. The first doesn't establish whether 41 is still available today. Check its current status independently.

## How do you make the build available to customers?

1. Select the external group associated with the invitation. Inspect the builds assigned to **that group**. If your team runs separate customer and partner betas, check both names carefully.
2. If the build isn't listed, use the group's add-build control. If it cannot be selected, open its details. Apple marks uploads made with **TestFlight Internal Only** as internal. Those uploads cannot be added to an external group. You'll need an upload eligible for external distribution.
3. For an eligible build, complete any requested test information and check its TestFlight App Review status. If Apple requires beta review, wait for clearance before promising access. A successful internal install doesn't complete that step.
4. Check whether testing has stopped or the build has expired. If a newer build is needed, assign that replacement to the same external group and confirm testing has started.

See [Apple's external testing instructions](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/) for the current group controls. When you use [Despia to build the iOS app](https://despia.com/), record the build number from each delivery. Changing the web app won't move a binary from one TestFlight group to another.

## Does the invitation fail before or after the tester joins?

**Before joining**, confirm the public link is enabled, has room for another tester and belongs to the intended group. Apple lets you restrict a public link by device and OS. A tester outside those criteria can fail to join even if the group has an active build. Don't publish an unrestricted link to diagnose a private beta.

**After joining**, check whether another external tester in the same group can install the same build. If they can, compare device family and OS version against the build requirements. For email invitations, confirm the person accepted the intended invitation. Ask for a screenshot with personal details covered and the precise point where installation stops.

## What counts as a successful retest?

Use a tester who has no internal access. Have them open the intended invitation on a supported device, install the app and read back the version and build. Record the result alongside the group and time. Only then send the link to the rest of that audience.

Keep beta delivery separate from the public launch. Once the external test passes, you still need to [attach the intended iOS version to your App Store submission](https://blog.despia.com/app-store-connect-says-add-an-app-version-for-the-selected-platform).
