---
title: "How to Run Google Play Closed Testing for a Base44 App"
seoTitle: "How to Run Google Play Closed Testing for a Base44 App"
seoDescription: "Check whether your Base44 Android app needs Google Play closed testing. Verify opt-ins, separate Google and app accounts and document tester feedback."
datePublished: 2026-08-05T07:55:20.145Z
cuid: cmsfsl2a100020ajmbqochph4
slug: base44-google-play-closed-testing-12-testers-14-days
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2c870b36-b916-40c3-b153-49c1d561d763.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2c870b36-b916-40c3-b153-49c1d561d763.png
tags: android-app-development, android, android-apps, googleplay

---

If your Base44 app opens from a shared link, you’ve tested the website. Google Play closed testing requires a release on the Play track and testers who actually opt in.

If you need the signed bundle first, follow the Android steps in the [Base44 App Store and Google Play walkthrough](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## Do I need 12 testers?

Check the developer account that owns the listing. For personal accounts created after November 13, 2023, Google requires at least 12 continuously opted-in testers for 14 days before applying for production access. [See how the time is counted](https://blog.despia.com/12-testers-for-14-days-passing-google-play-s-gate).

## Prepare the Base44 test accounts

There are two sign-ins to check. The invited Google account needs permission to install the app. The account inside your Base44 project needs access to the data and actions being tested. When someone can install but sees an empty screen, check the second account first.

Use test records with no customer data. Give testers one action that saves a change and another that retrieves it after reopening the app. Test a second user with different access. Ask them to confirm they can only see the records intended for their role.

## What should I report to Google?

Keep the version installed from Play and the Base44 deployment together in your notes. A change to the website can affect the same Android build halfway through the test. Record what changed and ask the original reporter to repeat the failing step before describing it as resolved.

Check your current eligibility in [Play Console’s testing guide](https://support.google.com/googleplay/android-developer/answer/14151465).

Ask one Base44 tester to join the track, install through Play and complete a task with a regular app account. Record any difference between tester enrollment and app sign-in. Follow [Despia’s Android deployment steps](https://setup.despia.com/deployment/google-android/manual) to prepare your build. [Test the installed app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-google-play-closed-testing-12-testers-14-days&utm_content=home_1).
