---
title: "Lovable App Permissions and Apple Guideline 5.1.1"
seoTitle: "Lovable App Permissions and Apple Guideline 5.1.1"
seoDescription: "Fix a Lovable app’s iOS permission message under Guideline 5.1.1. Check the explanation on the page and the native prompt in the submitted build."
datePublished: 2026-07-27T14:13:29.469Z
cuid: cms3b4pgj00000ajhav50d54s
slug: lovable-app-permissions-fix-the-5-1-1-rejection
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9439e925-37bf-4743-a579-79c5d14551e4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9439e925-37bf-4743-a579-79c5d14551e4.png
tags: ios, ios-app-developer, ios-app-development, appstore, lovable, appreview

---

If Lovable changed your permission explanation but Apple still sees the old wording, compare the in-app explanation with the native iOS prompt.

In [Despia](https://despia.com/), make that difference visible by testing a new install with permission still undecided. Write down the sentence shown by iOS separately from any explanation your Lovable component displays first.

To try your permission message on an iPhone, [follow the Lovable publishing steps through TestFlight](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) before review.

## Check all three pieces of text

Read the feature label, the explanation shown before the request and the system prompt itself. The first two can come from Lovable. The last can come from the signed build. [Apple’s data collection rules](https://developer.apple.com/app-store/review/guidelines/) require a clear account of why access is needed.

## Give Lovable a precise task

> Read https://setup.despia.com/deployment/apple-ios/manual first. Separate the native purpose string from the sentence rendered by the website. Identify which one needs a new build. Find the first place the app requests location. Show me which user action leads to it. Preserve the manual address field when the user declines. Don’t request location while rendering the home page.

Use that prompt only if the product genuinely supports manual entry. For location-based search, “Use your location to show nearby results” explains the immediate use. If you also track a journey while the phone is locked, explain that separately and check the [background location requirements](https://blog.despia.com/lovable-background-location-tracking).

## Verify the signed result

Rebuild after changing the native declaration. Test a new permission request, a denial and a later return from Settings. If one language still displays placeholder text, inspect the purpose string for that locale in the submitted version.

Use the [Lovable update checklist](https://blog.despia.com/lovable-ota-updates) to decide which changes require a new binary.

Ask Lovable to identify where the feature is invoked. Then check the permission wording on a fresh installation of the signed build. See the [Despia submission guide for iOS](https://setup.despia.com/deployment/apple-ios/manual). [Open Despia](https://despia.com/).

1. Install the build you plan to submit. Record the build number and device language.
2. Trigger the location request from the feature that needs it and compare both messages.
3. If the wrong explanation persists, check for a missing localization before changing the permission logic.
