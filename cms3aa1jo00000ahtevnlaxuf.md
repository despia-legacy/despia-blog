---
title: "How to Fix Placeholder iOS Permission Purpose Strings"
seoTitle: "How to Fix Placeholder iOS Permission Purpose Strings"
seoDescription: "Replace placeholder iOS purpose strings with clear camera, microphone and location explanations. Verify the messages on the signed app before review."
datePublished: 2026-07-27T13:49:38.802Z
cuid: cms3aa1jo00000ahtevnlaxuf
slug: placeholder-purpose-strings-fix-the-5-1-1-rejection
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/285b87bf-ffaf-44c8-aa7b-4d305b987418.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/285b87bf-ffaf-44c8-aa7b-4d305b987418.png
tags: ios, ios-app-developer, ios-app-development, appstore, appreview

---

A purpose string is the sentence iOS displays when your app requests a protected resource. A placeholder can survive every web deployment until you rebuild the native app.

On a Despia project, ask the person who owns the build to read the configured purpose string aloud while you walk through the feature. “Scan the barcode on your library card to add it to your account” explains a camera request. “We need camera access” leaves the customer guessing.

## What should the message say?

Name the resource and the action a user just chose. Match the description to the actual handling of the data. For example, the following requests need different explanations.

| Action | Example text |
| --- | --- |
| Photograph a page | Use your camera to scan pages into the document you’re editing. |
| Dictate text | Use your microphone to turn your speech into editable notes. |
| Find nearby places | Use your current location to sort results by distance. |

These examples assume those exact behaviors. If the app sends recordings to a service, don’t suggest all processing stays on the phone.

## Which setting do I change?

Trace each system prompt to the relevant capability. Camera, microphone and speech recognition are separate requests. Review the matching purpose strings in the build configuration, including localized versions. If a feature is unused, investigate the source of the request before removing its declaration.

## Test before submission

Generate a signed build, trigger each prompt from the intended feature and compare it with [Guideline 5.1.1](https://developer.apple.com/app-store/review/guidelines/). Confirm the user can decline without losing unrelated functionality. Keep a record of the build and the steps used to see each message.

See the [Base44](https://blog.despia.com/base44-app-permissions-fix-the-5-1-1-rejection) and [Lovable](https://blog.despia.com/lovable-app-permissions-fix-the-5-1-1-rejection) walkthroughs for builder-specific troubleshooting.

For a site using plain JavaScript, [follow the iOS build and submission steps in the JavaScript publishing guide](https://blog.despia.com/turn-a-web-app-into-a-mobile-app).

Save a screenshot of the new system prompt beside the build number. If the old wording still appears, confirm which binary is installed. See the [Despia submission guide for iOS](https://setup.despia.com/deployment/apple-ios/manual). [Open Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=placeholder-purpose-strings-fix-the-5-1-1-rejection&utm_content=home_1).

If the upload names NSUserTrackingUsageDescription specifically, [check the tracking usage description issue](https://blog.despia.com/fix-nsusertrackingusagedescription-app-store-block) against the integrations included in your build.