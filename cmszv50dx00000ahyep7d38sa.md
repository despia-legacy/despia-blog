---
title: "Apple Guideline 5.6 for WebView Apps Explained"
seoTitle: "Apple Guideline 5.6 for WebView Apps Explained"
seoDescription: "Investigate an Apple Guideline 5.6 rejection in a WebView app. Check redirects, publisher identity and app quality against the reviewer’s message."
datePublished: 2026-08-19T09:02:13.571Z
cuid: cmszv50dx00000ahyep7d38sa
slug: webview-app-rejected-under-guideline-5-6-the-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0a7499b1-c80f-4896-ba6b-923f9575a3d8.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0a7499b1-c80f-4896-ba6b-923f9575a3d8.png
tags: ios, ios-app-developer, webview, ios-app-development, appstore, appreview

---

A WebView can show a different product tomorrow at the same URL. If App Review flags your app under 5.6, establish exactly what the submitted version displays.

For a [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=webview-app-rejected-under-guideline-5-6-the-fix&utm_content=home_1) app, pair the installed version with the [hosted release](https://setup.despia.com/best-practices/updates/overview) it loaded. For example, if the app opened a different checkout after a website deploy, identify the redirect or flag responsible before changing the binary.

When the review issue is resolved, [prepare the WebView build for submission with Despia](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) and give reviewers a way to reproduce the same flow.

## Separate the website from the signed app

Record the start URL, final host after redirects and build number. Install the submitted version on a clean device. Try the public path and the review account. Look for unavailable pages, misleading redirects and links that stop responding inside the WebView.

## Which guideline applies?

Use [Apple’s current review guidelines](https://developer.apple.com/app-store/review/guidelines/) and the wording in your message.

| Concern | First thing to inspect |
| --- | --- |
| 5.6, developer conduct | The specific behavior identified by Apple, including identity or app quality |
| 4.2, minimum functionality | What a person can accomplish in the installed app |
| 4.3, spam | Whether multiple submissions deliver substantially the same experience |

A native feature helps when it completes a real task. Adding vibration to a broken checkout won’t fix it.

## Reproduce the problem after the fix

Try a fresh install and an update from the previous version. Check both with a slow connection. If stale web assets explain why an old version still appears, document how you confirmed the new content reached that build. If the change required a capability, submit the replacement binary and identify it in your response.

For a product that needs a different interface, compare the [cost of keeping the WebView with rebuilding](https://blog.despia.com/convert-a-web-app-to-a-native-app-wrapper-or-rebuild).

Compare a cold launch inside the submitted WebView with a direct visit to the same URL. Tell the reviewer which screen each path reaches. See the [Despia submission guide for iOS](https://setup.despia.com/deployment/apple-ios/manual). [Open Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=webview-app-rejected-under-guideline-5-6-the-fix&utm_content=home_2).
