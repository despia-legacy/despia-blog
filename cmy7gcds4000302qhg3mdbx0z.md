---
title: "How to Publish a PWA on the App Store and Google Play"
seoTitle: "How to Publish a PWA on the App Store and Google Play"
seoDescription: "Take your PWA from a hosted URL to TestFlight and Google Play with Despia. Keep web installation available and check offline access in each store build."
datePublished: 2026-12-28T15:48:44.350Z
cuid: cmy7gcds4000302qhg3mdbx0z
slug: publish-pwa-app-store-google-play-despia
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3aaed33b-5182-481a-986d-cf86539e815b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3aaed33b-5182-481a-986d-cf86539e815b.png
tags: javascript, mobile-development, pwa

---

Can you keep the install button on your website and offer a store download too? Yes. Give [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=publish-pwa-app-store-google-play-despia&utm_content=home_1) the published URL of your progressive web app. You can continue serving the PWA to browser users while you prepare signed apps for the App Store and Google Play.

If you’ve already used PWABuilder, you can start with the same hosted web app. There’s no need to upload an exported Xcode project or an Android package to Despia.

## Choose the first screen from your PWA

Look at the manifest linked by your production site. For example, a transit app might have this fragment.

```json
{
  "name": "City departures",
  "start_url": "/transit/departures",
  "scope": "/transit/",
  "display": "standalone"
}
```

With a manifest on `https://example.com`, the launch path here resolves to `https://example.com/transit/departures`. Open your own equivalent address on a phone with no cookies. Check that a direct visit loads the timetable. If you get a 404 until you start at the homepage, fix the deep route on your host first.

Create the project in [Studio](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=publish-pwa-app-store-google-play-despia&utm_content=studio_1). Enter that full address under **Dynamic App Store Source** and choose the app name and icon. The manifest helps you find a good destination. [Browser installation](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Installing) and the store builds have separate setup steps.

## Do you already have a store listing?

If a [PWABuilder iOS project](https://github.com/pwa-builder/pwabuilder-ios-app-store) is already on the store, pause before creating another record. Confirm control of the existing Apple team, bundle ID, Android package, signing arrangements and store accounts. Check compatibility with Despia before attempting a replacement. Test an upgrade with existing user data. A fresh install cannot tell you whether a saved route survives an upgrade.

For a first release, follow the two paths below.

## Let an iPhone tester install the timetable

Follow the [Despia iOS setup](https://setup.despia.com/deployment/apple-ios/automatic) to register the main app and required extension identifiers with Apple. Select the main ID when creating your App Store Connect record. In Studio open **Publish → iOS → Build Settings → Add Development Team**. [Connect an App Manager team API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) using its Key ID, Issuer ID and private .p8 file.

Choose **Publish App** for iOS. Assign the processed build to an internal TestFlight group. Invite an eligible tester to download it via TestFlight. Leave the browser-installed PWA on the same iPhone so you can compare the two launches. Be ready to sign in again and select a route inside the new app.

## Roll out a Google Play test

Find the package name under **Project → Android → Bundle ID**. Register the package in Play Console and create the app. In **Publish App → Google Android** [generate a signed app bundle](https://setup.despia.com/deployment/google-android/automatic). An APK is useful for direct testing. Upload the AAB to an internal Play release, complete app signing and roll it out to your tester list. Use the opt-in link to install from Play.

## Will my service worker still serve saved trips?

Check [Despia’s service worker setup](https://setup.despia.com/native-features/service-workers) for the build you’re using. A manifest scope and a [worker registration scope](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/scope) are separate. Run this in the page’s browser module after your normal registration step.

```javascript
if ('serviceWorker' in navigator) {
  const registration = await navigator.serviceWorker.getRegistration(location.href)
  console.log('Matching scope', registration?.scope ?? 'none')
  console.log('Controls this page', Boolean(navigator.serviceWorker.controller))
}
```

A matching scope only tells you there’s a registration for this URL. It doesn’t tell you which trips were cached. On each installed app, open a trip online, disconnect, then reopen it. Try a route you’ve never viewed. Show when saved departures were last refreshed and give the traveler a retry button if the requested data is missing. Avoid presenting cached arrivals as live predictions.

## Which features belong in the installed PWA?

A rider might [scan an NFC tag at a stop](https://blog.despia.com/pwa-nfc-ios-android) to open its departures. Try the tag with no connection and check that the page identifies any saved timetable. The [PWABuilder offline screen example](https://blog.despia.com/pwabuilder-ios-offline-screen-app-review) walks through keeping one useful screen available.

For a PWA with age-sensitive features, see [how to request Apple’s age range in a Despia build](https://blog.despia.com/pwabuilder-ios-declared-age-range-audit). Treat a missing response separately from a shared range.

## From testing to public download

Capture the installed screens, complete store privacy information and explain how reviewers can try the offline route. On Apple’s version page attach your tested build, supply any login details and [add the app for review and submit](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). On Play complete App access and Data safety, check [production access and testing eligibility](https://support.google.com/googleplay/android-developer/answer/14151465), then [create a production release and send changes for review](https://support.google.com/googleplay/android-developer/answer/9859348). Keep your browser install instructions available to people who prefer the PWA.
