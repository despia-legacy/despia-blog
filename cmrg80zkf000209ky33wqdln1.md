---
title: "How to Add Guest Access to a Base44 Mobile App"
seoTitle: "How to Add Guest Access to a Base44 Mobile App"
seoDescription: "Offer guest access in a Base44 mobile app. Keep public content separate from private records and test recovery when a visitor creates an account."
datePublished: 2026-07-11T10:27:55.042Z
cuid: cmrg80zkf000209ky33wqdln1
slug: base44-loginless-mobile-app-anonymous-login
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/858a686a-125e-42ae-9b65-af9a3f0deeea.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/858a686a-125e-42ae-9b65-af9a3f0deeea.png
tags: mobile-app-development, login, auth, push-notifications, in-app-purchase, base44

---

If visitors should be able to try a Base44 app before signing in, first decide which records can be public and which ones need a private owner.

When your Base44 project runs inside Despia, start by testing what a guest can do without a session. For example, allow a guest to draft a shopping list. At sign-in, show which list will be attached to the account and verify that a second sign-in cannot claim it again.

Use the [Base44 mobile publishing guide](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) to test a fresh installation on iOS and Android before signing in.

## Audit one Base44 entity at a time

Start with a public catalogue and a private saved list. A visitor might need to read the first without permission to change it. A saved list belongs to a particular person. A filter in the interface alone cannot enforce that boundary.

If you can’t establish an authenticated guest identity for a private server action, keep the draft on the phone or require sign-in for that action. A client-generated identifier is useful for matching local work but can’t authorize a server read.

## Try two fresh installations

1. Save a test item as a guest on the first phone.
2. Open the same app on another phone. Check that public content appears and private saved items do not.
3. Register on the first phone and confirm the chosen items transfer once.
4. Sign out and check that local records and targeted notifications no longer appear for the next person.

## Add purchases after ownership works

When offering a paid feature, verify the customer’s entitlement before exposing the protected action. Keep a visible [restore purchases option](https://setup.despia.com/native-features/restore-purchase). If the phone can recover the store entitlement but the guest account is missing, explain what can be recovered and offer the proper account recovery path.

Compare the [Base44 billing walkthrough](https://blog.despia.com/how-to-get-base44-in-app-purchases-approved) with the [guest identity model](https://blog.despia.com/loginless-mobile-apps-anonymous-login-iap-and-push).

In Base44, try signing in with an account that already has records. Choose how to resolve a conflict before moving any guest data. Check [Storage Vault](https://setup.despia.com/native-features/storage-vault), [RevenueCat customer identity](https://setup.despia.com/payments/revenuecat/reference) and [OneSignal identity verification](https://setup.despia.com/native-features/onesignal/reference) before linking providers. [Test the installed app with Despia](https://despia.com/).

If you use an age signal during onboarding, [add it to the Base44 app](https://blog.despia.com/base44-mobile-app-clear-age-verdict-logout) and check that a second person using the same phone starts with a clean session.