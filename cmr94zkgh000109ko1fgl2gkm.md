---
title: "Google Play Version Code Already Used? Fix the Upload"
seoTitle: "Google Play Version Code Already Used? Fix the Upload"
seoDescription: "Fix the Google Play version code already used error. Find the uploaded bundle, reuse a tested release or generate a new build with a higher code."
datePublished: 2026-07-06T11:28:26.725Z
cuid: cmr94zkgh000109ko1fgl2gkm
slug: google-play-version-code-already-used-the-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b569a753-f68a-451d-b304-a5ef9d352687.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b569a753-f68a-451d-b304-a5ef9d352687.png
tags: android-app-development, android, android-studio, playstore, playconsole, googleplay

---

If Google Play says “Version code 1 has already been used. Try another version code,” first check whether the bundle you want is already in Play Console. If it is, you may be able to select that upload for your release. If the app changed, build a new bundle with a higher version code.

Open the last Android release in Despia and compare its numeric version code with the highest code already uploaded in Play Console, including test tracks. For example, if production uses 40 but an internal build already uses 42, choose an unused higher code such as 43 for the next release.

Changing the filename or the version name customers see won’t change the integer inside the Android App Bundle.

## Where do I find the version code Google Play already has?

Open the correct app in Play Console. Check App bundle explorer and the releases on your testing tracks. A version can be present in internal testing even when the production page is empty.

Record the application ID, version code, version name and upload time. Compare them with your build history. The same display name can refer to several builds.

| What you find | What to do |
| --- | --- |
| The exact tested bundle is in the library | When creating an eligible release, choose **Add from library** and select the existing version. |
| The intended release is already on a testing track | Check whether you can promote it to the intended track. Confirm eligibility and review the selected bundle before rollout. |
| The code belongs to an older build with different contents | Generate a new signed build with a higher unused code. |
| You can’t find the code | Check the developer account, package name, track and your access before changing the app configuration. |

Google documents both [adding an existing bundle to a release](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en) and [Android versioning](https://developer.android.com/studio/publish/versioning).

## Why did this happen after a Despia build?

If you configured [automatic Android deployment in Despia](https://setup.despia.com/deployment/google-android/automatic), check **Internal testing** before manually uploading a downloaded AAB. A successful automated upload may already have registered that version code.

If the delivery log reports a permission error, check the configured service account’s access to this app and testing track. A permissions error alone doesn’t establish that the upload succeeded.

## Can two releases have the same version name?

Yes. Suppose your production release shows version name 2.4 and code 41. Internal testing has version name 2.4 and code 42.

* If code 42 is the exact build you tested and want to ship, select that existing build where eligible.
* If you fixed a native bug after testing 42, you need a new build. Code 43 would work in this example if 42 is the highest used code and 43 is available.
* If you maintain your own Gradle build, update `versionCode` in the configuration that produces the release. Check for any CI override. If a managed service assigns the number, check the resulting artifact before uploading.

## How do I confirm the fix?

Open the release summary and match the code to the bundle you intended to distribute. Install the release using an eligible tester account and verify the change on the phone. If the release is accepted but production access is unavailable, check the separate [Google Play closed testing requirements](https://blog.despia.com/12-testers-for-14-days-passing-google-play-s-gate).

For a hosted web app, [configure Android delivery in Despia](https://despia.com/) and choose one upload workflow so your team knows which release to check.

If Play accepts the new version code but also warns about symbols, [read the Android debug symbols warning](https://blog.despia.com/app-bundle-debug-symbols-warning-safe-to-ignore) separately before starting another build.