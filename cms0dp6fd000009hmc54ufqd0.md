---
title: "Base44 App Store Review Checklist for iPhone"
seoTitle: "Base44 App Store Review Checklist for iPhone"
seoDescription: "Reproduce the App Store reviewer’s experience in a Base44 app. Test account roles, an empty workspace and the paths that open native features."
datePublished: 2026-07-25T13:02:05.279Z
cuid: cms0dp6fd000009hmc54ufqd0
slug: base44-app-store-approval-the-rejection-checklist
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b0813491-ba56-45e6-9421-6e532011a2bc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b0813491-ba56-45e6-9421-6e532011a2bc.png
tags: android-app-development, ios, android, ios-app-development, wix, base44, appreview

---

If your Base44 app works for you but fails for App Review, compare the reviewer’s access with your own. The project owner can have more permissions than a new customer.

In a Despia build, a Base44 administrator can see a working screen while another customer sees a blank list. Try this sequence before changing the layout.

1. Create a sample record through the normal customer flow.
2. Close the app and open the same record again from the customer account.
3. Try the record from a second account without permission. A missing ownership check is a separate bug from an empty review account.

If you still need an iOS build for this checklist, [connect Base44 to Despia and install through TestFlight](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## Try three account states

Start signed out. Check the public screen and privacy information. Next, create a test user with no records. Make sure there’s a clear way to begin. Finally, use a populated demo account and complete the main task. This catches empty screens caused by role assignments or missing test data.

## Check the screens that leave Base44

Tap the sign-in provider, a shared link and a subscription button. Confirm that the correct account is still active when you come back. Test [purchase recovery](https://blog.despia.com/how-to-get-base44-in-app-purchases-approved) independently of checkout. Where a feature needs protected data, confirm the [purpose string](https://blog.despia.com/base44-app-permissions-fix-the-5-1-1-rejection) matches that exact action.

## Respond with a reproducible path

Map the reviewer’s message to [Apple’s guidelines](https://developer.apple.com/app-store/review/guidelines/). In the notes, identify the account role, the starting screen, the action and the expected result. Put login details in the secure review fields. Avoid generic promises that the next release will fix the problem.

If your build came from a different publisher workflow, confirm which package you’re changing. A permission added in Despia won’t modify an existing Base44 export.

See the [Base44 release sequence](https://blog.despia.com/convert-base44-to-a-mobile-app-and-publish-it) when a replacement binary is required.

Use the Base44 role assigned to the review account. If your walkthrough depends on administrator data, supply suitable sample records for that role. See the [Despia submission guide for iOS](https://setup.despia.com/deployment/apple-ios/manual). [Open Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-app-store-approval-the-rejection-checklist&utm_content=home_1).

If the reviewer specifically cites 4.2.6, start with [the Base44 template-app rejection guide](https://blog.despia.com/base44-app-rejected-by-apple-check-guideline-4-2-6-first). Keep the original review message beside you as you check who submitted the app.