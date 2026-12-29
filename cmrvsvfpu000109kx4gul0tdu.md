---
title: "Fix the Google Play Billing Library Warning in Despia"
seoTitle: "Fix the Google Play Billing Library Warning in Despia"
seoDescription: "Fix the Google Play Billing Library warning in Despia. Check version 8 and 9 deadlines, find the affected Android build and inspect the packaged manifest."
datePublished: 2026-07-22T08:08:00.603Z
cuid: cmrvsvfpu000109kx4gul0tdu
slug: fix-the-google-play-billing-library-warning-in-despia
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/17204e1c-53b8-4756-b4e9-3c7f3883e98a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/17204e1c-53b8-4756-b4e9-3c7f3883e98a.png
tags: app-development, android-app-development, android-development, android, playstore, in-app-purchases, googleplay

---

If Play Console says your app must use Google Play Billing Library version 8.0.0 or later, check which Android release the notice identifies before you rebuild. Compare its version code with the bundle you intend to ship. An older release and your latest test build can have the same customer-facing version name.

For a Despia mobile app, updating the `despia-native` NPM package on your website won’t replace the Android billing library inside an existing app bundle. If the native dependency needs updating, you need a new Android build that contains a supported version.

For the bundle upload steps, use the Google Play section of the [web app publishing walkthrough](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## Which Google Play Billing Library version do I need?

As of December 26, 2026, the version 7 deadline and its extension window have both passed. For new apps and updates that use Play Billing, version 8 is the minimum supported major version under [Google’s deprecation schedule](https://developer.android.com/google/play/billing/deprecation-faq).

| Billing Library | Standard submission deadline | Deadline with an approved extension |
| --- | --- | --- |
| 7 | August 31, 2026 | November 1, 2026 |
| 8 | August 31, 2027 | November 1, 2027 |
| 9 | August 31, 2028 | November 1, 2028 |

The dates apply to submitting new apps and updates. An installed app doesn’t stop working solely because its library reached the submission deadline. Check the warning details in Play Console for your app’s specific status.

## Which build should I check first?

Open **Policy status** in Play Console and read the full warning. Note the package name and any affected version codes Google lists. Then open the app’s releases and compare those codes with your production and testing tracks.

| What you find | Next step |
| --- | --- |
| The affected code matches your planned release | Check the library in that build before submitting it. |
| A newer build exists in internal testing | Verify its billing dependency and purchase flow before deciding whether to promote it. |
| A manual upload says the code is already used | Look up the existing bundle. Compare the upload time and build record before concluding it’s the same file. |
| The new build still shows a warning | Check the packaged manifest and the dependency version with whoever built the native app. |

Here’s an example. Production uses version code 41 and internal testing has 42. Both display version 2.4. If Google identifies 41, the presence of 42 in testing tells you a new build exists. It doesn’t confirm that 42 contains an updated library.

## How do I update my Android build in Despia?

1. Open **Settings → Configuration → Versioning**. Choose the appropriate version increase and compare it with your existing store releases.
2. Open **Publish App**, select **Google Android** and press **Publish Project** once. Check Build History for completion. An accepted build request means processing has started.
3. If you use [automatic deployment](https://setup.despia.com/deployment/google-android/automatic), check **Internal testing** in Play Console for the expected version code. If the upload failed, review the deployment log before retrying.
4. If the bundle is already there, use the existing release where eligible. If you’re uploading manually, confirm that Google hasn’t received the same bundle already. See [how to resolve a reused version code](https://blog.despia.com/google-play-version-code-already-used-the-fix).
5. Check the new release for warnings and test billing before promoting it. Follow [Despia’s update instructions](https://setup.despia.com/editor/publishing-an-update) for the remaining submission steps.

If you only use the Despia dashboard, you can stop here and send Support the build reference, affected version code and exact warning if it persists. Leave out signing keys and account credentials.

## Why does Google still warn after a library update?

Google recommends checking for `com.google.android.play.billingclient.version` in the final Android manifest. A manifest merge can remove the entry. If you have the AAB, open it with [Android Studio’s APK Analyzer](https://developer.android.com/studio/debug/apk-analyzer) and inspect the base module’s `AndroidManifest.xml`.

If you have an APK for the release you want to inspect, use the [Android SDK command-line analyzer](https://developer.android.com/tools/apkanalyzer). Replace `example.apk` with your APK path. These commands assume `apkanalyzer` is on your PATH.

```bash
apkanalyzer apk summary example.apk
apkanalyzer manifest print example.apk
```

Compare the application ID and version code in the summary with the release you’re investigating. Search the XML output for the full metadata name above.

### What can this check prove?

We built two small test APKs with Android Build Tools 36.0.0. Both used the same application ID, version code 42 and version name 1.0. We deliberately included a sample metadata entry in only one file.

| Test APK | Summary | Decoded billing entry |
| --- | --- | --- |
| With sample metadata | com.example.manifestcheck, 42, 1.0 | 8.0.0 |
| Without sample metadata | com.example.manifestcheck, 42, 1.0 | Absent |

Neither sample contained a billing implementation. This shows why the version code alone can’t identify the dependency and why a metadata value alone can’t prove compliance. Don’t manually insert a version string to silence a warning. Have the native build owner verify the resolved dependency and the merged manifest together.

## What should I test before releasing?

For an app with purchases, use [Google’s license testing instructions](https://developer.android.com/google/play/billing/test) to configure a tester and test payment methods. Confirm that a successful purchase unlocks the intended feature, a cancelled purchase leaves it locked and reopening the app shows the correct account access.

If you use [RevenueCat with Despia](https://setup.despia.com/payments/revenuecat/introduction), compare the customer’s entitlement with what the app displays. A working payment screen alone doesn’t establish that the customer received access.

[Open Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=fix-the-google-play-billing-library-warning-in-despia&utm_content=home_1) to prepare your Android release. Keep the tested version code with your release notes so you can match the next Play Console notice to the right build.