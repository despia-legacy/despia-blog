---
title: "Base44 App Rejected by Apple? Check Guideline 4.2.6 First"
seoTitle: "Base44 App Rejected by Apple? Check Guideline 4.2.6 First"
seoDescription: "Diagnose a Base44 iOS rejection under 4.2.6, verify the content provider and submitting team, then test a useful mobile workflow before resubmitting."
datePublished: 2026-12-28T04:04:18.457Z
cuid: cmy6r6h7o000107js89vkeur0
slug: base44-app-rejected-by-apple-check-guideline-4-2-6-first
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/19c05dc2-68d2-4708-b0c6-e0b01275a4d6.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/19c05dc2-68d2-4708-b0c6-e0b01275a4d6.png

---

If you used Base44 to build an iPhone app for a client and Apple rejected it under Guideline 4.2.6, check whose developer account submitted the app before you buy another wrapper. An agency can build a beautiful app for a restaurant and still leave the most important question unanswered. Who provides the content and who is submitting it?

In this guide we'll work through a client handoff, the difference between 4.2 and 4.2.6, and where it makes sense to keep the Base44 web app and add a mobile workflow with [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=base44-app-rejected-by-apple-check-guideline-4-2-6-first&utm_content=home_1).

If you choose Despia for your submission, [connect the existing Base44 app and build it under your own store accounts](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide).

## Does Apple want a different submitter or a better app?

Read the full message in App Store Connect. Under [Apple's minimum functionality rules](https://developer.apple.com/app-store/review/guidelines/#minimum-functionality), 4.2.6 addresses apps made with commercial templates or app generation services. Apple says these apps must be submitted directly by the provider of the content. The guideline also discusses a single aggregated app that hosts multiple providers. It doesn't say that every app built with Base44 fails review.

The broader 4.2 question is whether a customer gets something useful beyond a repackaged website. You can have both problems in the same submission. Adding a scanner won't change who submitted the app, and changing the account won't make a brochure useful.

## Audit the handoff before generating store files again

Open the app in App Store Connect and check which organization owns the record. Ask the client who controls the service, maintains its content and handles customer support. Compare that answer with the organization shown in the developer account and the business named on the support and privacy pages.

Here's a fictional example of a handoff sheet you can reuse. It contains no signing keys or account passwords.

```json
{
  "service": "Harbor Kitchen",
  "contentProvider": "Harbor Kitchen LLC",
  "appRecordTeam": "Example Studio LLC",
  "supportOwner": "Harbor Kitchen LLC",
  "coreTask": "Change a pickup time on an existing order"
}
```

The two company names are a reason to investigate. They don't prove a violation. Identify whether the studio is a contractor or the actual service provider. If the restaurant provides the content and the agency is publishing for it, resolve the submission arrangement with Apple and the client. Use team access for development work. Don't share account credentials or create duplicate app records as an experiment.

## What should you check in Base44?

Open the dashboard's Mobile app area. For a first scan, use **Check my app** where available. If you already generated store files, look under Store readiness for **Scan for App Store**. If the sidebar entry isn't visible, check the Mobile app tab in the Publish menu. [Base44 documents the different entry points here](https://docs.base44.com/documentation/building-your-app/preparing-your-app-for-app-stores).

Compare the findings with Apple's actual message. A scan can flag implementation issues. It can't establish the business relationship between your agency and a restaurant.

## What would improve this app under 4.2?

Follow a customer after checkout. Can they retrieve a real order, see the current pickup time, change it within the kitchen's allowed window and get confirmation? A menu and a link to a website leave that job unfinished.

Give a tester a sample order with a changeable time. Open the same order on a second device. Change the time on the first device, then attempt an outdated change on the second. The server should validate the current state and return the latest time if the slot has gone. The customer needs to see that result before leaving the screen.

If customers often return from an order message, [Despia's Base44 integration](https://setup.despia.com/platform-support/base44) and [native deep links](https://setup.despia.com/native-features/deeplinking) give you a route to explore. Open the relevant order after sign-in and verify ownership on the server. Test a signed-out user and a different customer. Neither should see another person's order.

## What do you send back to App Review?

Explain the content provider's relationship to the submitting organization truthfully. Then give the exact path to the sample order, the available time window and the expected result. Supply working demo access through App Store Connect. If the account question remains unresolved, ask Apple about that specific issue before resubmitting. The right delivery tool helps you build a better customer experience. Apple still makes the review decision.

If your message cites 4.2 or 4.8 instead, [review the Base44 functionality and sign-in checks](https://blog.despia.com/base44-app-store-rejection-guideline-4-2-and-4-8) against the exact wording from Apple.