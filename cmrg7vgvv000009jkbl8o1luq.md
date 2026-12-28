---
title: "Build a Mobile App Without Mandatory Sign-In"
seoTitle: "Build a Mobile App Without Mandatory Sign-In"
seoDescription: "Plan a mobile app without mandatory registration. Connect guest accounts, RevenueCat purchases and OneSignal delivery while protecting private data."
datePublished: 2026-07-11T10:23:37.551Z
cuid: cmrg7vgvv000009jkbl8o1luq
slug: loginless-mobile-apps-anonymous-login-iap-and-push
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/79edf0fb-423b-4591-ad36-384c49cd820d.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/79edf0fb-423b-4591-ad36-384c49cd820d.png
tags: mobile-app-development, login, auth, push-notifications, in-app-purchase

---

Can people use a mobile app, buy a subscription and receive notifications without registering first? Yes, if you give the app a way to distinguish a guest from a returning customer.

In Despia, you can keep a harmless display preference in [Storage Vault](https://setup.despia.com/native-features/storage-vault) and handle a subscription separately in RevenueCat. A local “trial used” flag can help choose what the screen shows. It cannot establish eligibility or prevent abuse on its own.

For a first-run test without a browser session, [install your web app through TestFlight and Google Play](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) with Despia.

## Choose the lightest identity you need

For a local-only feature, the device may be all you need. For private server data, create an authenticated guest session through your backend or auth provider. Keep the account identifier separate from the credential that proves someone owns it. Never grant access just because the app presents a stored ID.

## Connect each service at the right point

| Service | What it needs | What to test |
| --- | --- | --- |
| Backend | A valid guest session and access rules | Two installations cannot read each other’s records |
| RevenueCat | A defined customer identity and restore policy | A reinstall can recover eligible store purchases |
| OneSignal | Device permission and the intended recipient | A signed-out device stops receiving private account messages |

A restored purchase does not establish access to a person’s private documents. Offer a recovery method before someone trusts the app with data they can’t replace.

## What if the guest registers later?

Bind the existing guest to the verified account through your backend. If the email already belongs to another account, require sign-in to that account before combining records. Test a failed upgrade and a retry. Make sure one order doesn’t create two purchases or two grants.

Plan for account deletion as well as sign-out. If your app supports account creation, check [Apple’s deletion requirements](https://developer.apple.com/app-store/review/guidelines/). Explain separately how users manage an active store subscription.

For implementation details, see [Base44 guest access](https://blog.despia.com/base44-loginless-mobile-app-anonymous-login) or [converting a Lovable guest into a registered customer](https://blog.despia.com/lovable-loginless-mobile-app-anonymous-login-iap-push).

## How do I keep a guest from losing a purchase?

Decide how your billing provider identifies the customer before checkout. If you allow a guest purchase, document which step connects that customer to a permanent account. An email typed into a form is not enough. Have the backend finish the link only after the person verifies the account.

On the original phone, check the subscription immediately after upgrade. On a fresh installation, sign in to the permanent account and check again. If the person has a store subscription but cannot recover a guest’s private records, explain the two outcomes separately. An entitlement can be restored without recovering unsynced work.

## Which data should survive sign-out?

Keep a written rule for each type of data. Preferences can be device-wide when that is intentional. A private draft belongs to an account. A notification subscription needs the current recipient. A paid service must check authorization even when the interface already shows a premium badge.

For a sign-out test, leave an unsent draft on the first account. Switch users, open the same screen and receive a test notification. Check that neither the draft nor the previous customer’s private message appears. Try the same sequence after a cold start. A stale local value can otherwise undo a correct logout.

## Before offering account deletion

Explain which stored data will be removed, how to request deletion and where to manage billing. Test the deletion flow with disposable accounts. Afterward verify that the old account can’t fetch protected records and that a new guest doesn’t acquire the previous person’s profile.

Interrupt the guest upgrade after authentication and retry. Verify that a second attempt cannot duplicate a record or transfer another account’s purchases. Check [Storage Vault](https://setup.despia.com/native-features/storage-vault), [RevenueCat customer identity](https://setup.despia.com/payments/revenuecat/reference) and [OneSignal identity verification](https://setup.despia.com/native-features/onesignal/reference) before linking providers. [Test the installed app with Despia](https://despia.com/).
