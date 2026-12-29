---
title: "Google Play Closed Testing With 12 Testers for 14 Days"
seoTitle: "Google Play Closed Testing With 12 Testers for 14 Days"
seoDescription: "Find out who needs 12 testers for 14 days on Google Play, how continuous opt-in works and what to prepare before applying for production access."
datePublished: 2026-08-05T07:46:50.610Z
cuid: cmsfsa54d00000ajg5sfd4ycn
slug: 12-testers-for-14-days-passing-google-play-s-gate
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5db2759b-9f72-4ed2-aa5d-143b2e727426.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5db2759b-9f72-4ed2-aa5d-143b2e727426.png
tags: android-app-development, android, android-apps, googleplay

---

[Google’s closed testing requirement](https://support.google.com/googleplay/android-developer/answer/14151465) applies to personal developer accounts created after November 13, 2023. At least 12 testers must remain opted in continuously for at least 14 days before you apply for production access.

If you’re publishing through [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=12-testers-for-14-days-passing-google-play-s-gate&utm_content=home_1), use the Android bundle for your existing Play listing. Copy its version code into your test notes. A friend who tried a preview URL can give valuable feedback, but that visit does not enroll them in your Play test. A missing opt-in can leave you short even if everyone tried the app.

## What actually counts toward the 14 days?

An invitation gives someone access to the test. The person still has to join. Check the opted-in count in Play Console before treating the test as started. Google looks for a continuous qualifying period for each tester who counts.

Suppose 11 people joined on Monday and the twelfth joined on Thursday. Even if all 12 stay, the last person’s eligibility matters. If someone drops out, another tester’s earlier continuous participation can count only if that person independently qualifies.

## How to run the test

1. Choose a closed track, add the testers and roll out the release.
2. Share the opt-in link and ask each tester to open it with the invited Google account. Have them install from Google Play.
3. Give them tasks that exercise the product, including a return visit. Keep a feedback channel open.
4. For each problem, keep the screen, build number, fix and retest result.

## Is production access automatic?

No. When Play Console offers the application, explain how people used the app, what feedback you received and why it’s ready. Google can ask for more testing. An opt-in count alone provides no evidence that the release works.

For project-specific examples, see the [Base44 testing plan](https://blog.despia.com/base44-google-play-closed-testing-12-testers-14-days) and the [Lovable release log](https://blog.despia.com/lovable-google-play-closed-testing-12-testers-14-days).

Check your current eligibility in [Play Console’s testing guide](https://support.google.com/googleplay/android-developer/answer/14151465).

## How should I organize the test?

Start with a short release note for testers. Include what the app does, how to report a problem, any test credentials they need and which actions use a sandbox. Keep private account details out of the group discussion.

| Stage | Useful task | Evidence to keep |
| --- | --- | --- |
| First install | Complete onboarding without developer help | Step where a person needed assistance |
| Normal use | Complete the core action and return later | Whether the result survived reopening |
| Updated build | Retry a reported issue | Version tested and observed outcome |
| Readiness | Repeat the most important task on another device | Any remaining blocker and your decision |

## What if a tester drops out?

Check Play Console’s current count. An invited email address isn’t a substitute for a continuously opted-in person. If the count falls short, recruit someone who can genuinely use the app and allow time for their own qualifying period. Replacing a tester doesn’t transfer the previous person’s days.

## What to include in the production application

Describe how you recruited people, how closely they resemble the intended audience and how they used the product. Pick a concrete issue and explain the observed problem, the change you made and the retest. If you didn’t receive useful feedback on a feature, say so and describe the additional testing you did. Avoid copying a sample response into the application.

Record the track, version code and opt-in date for your test. Use Play Console to check the conditions that apply to your developer account. Follow [Despia’s Android deployment steps](https://setup.despia.com/deployment/google-android/manual) to prepare your build. [Test the installed app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=12-testers-for-14-days-passing-google-play-s-gate&utm_content=home_2).
