---
title: "Google Play Closed Testing for Lovable Android Apps"
seoTitle: "Google Play Closed Testing for Lovable Android Apps"
seoDescription: "Run a Google Play closed test for a Lovable Android app. Track the web deployment and Play build together and record the fixes your testers verified."
datePublished: 2026-08-05T07:53:45.826Z
cuid: cmsfsj1i600020ajoajuegjqd
slug: lovable-google-play-closed-testing-12-testers-14-days
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/de2ba12f-d22e-4728-87f5-f3633083e034.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/de2ba12f-d22e-4728-87f5-f3633083e034.png
tags: android-app-development, android, android-apps, googleplay

---

If your Lovable project changes during a Google Play closed test, record which version each tester actually used. A Play build number can tell only part of the story.

To create the AAB you’ll upload, [follow the Google Play section of the Lovable publishing guide](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

## Does the account need a closed test?

Google’s rule for personal developer accounts created after November 13, 2023 requires 12 or more people opted in continuously for at least 14 days before you can apply for production. [Check the timeline and eligibility examples](https://blog.despia.com/12-testers-for-14-days-passing-google-play-s-gate).

## Which version did the tester see?

For a Despia app loading your published Lovable project, record the web deployment and Android version together. For a separately built mobile interface, record the release that includes the change. A Lovable preview link is useful for design feedback but doesn’t enroll anyone in the Play track.

## Keep a release log you can actually use

| Test | Evidence to keep |
| --- | --- |
| Install through the closed track | Build number and whether first launch worked |
| Open a shared link from another app | Expected screen and actual landing screen |
| Return after publishing a correction | Deployment identifier and retest outcome |

Ask testers to report problems in their own words. If a deep link opens the wrong screen, compare it with the [Lovable domain association guide](https://blog.despia.com/lovable-deep-links). Use real feedback and fixes when explaining readiness to Google. Avoid promising access on a particular calendar date.

Check your current eligibility in [Play Console’s testing guide](https://support.google.com/googleplay/android-developer/answer/14151465).

Ask a tester outside your Lovable workspace to open the Play opt-in link and reach the published app. Check the selected Google account before changing track settings. Follow [Despia’s Android deployment steps](https://setup.despia.com/deployment/google-android/manual) to prepare your build. [Test the installed app with Despia](https://despia.com/).
