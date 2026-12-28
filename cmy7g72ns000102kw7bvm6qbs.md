---
title: "How to Publish a Replit Web App on iOS and Android"
seoTitle: "How to Publish a Replit Web App on iOS and Android"
seoDescription: "Turn a Replit web app into an iPhone and Android app with Despia. Choose a deployment, keep your API online and submit to the App Store and Google Play."
datePublished: 2026-12-28T15:44:36.638Z
cuid: cmy7g72ns000102kw7bvm6qbs
slug: replit-web-app-to-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5cb58c57-27e4-41b7-8bf9-24203f764cd7.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5cb58c57-27e4-41b7-8bf9-24203f764cd7.png
tags: javascript, mobile-development, replit

---

You’ve built a web app with Replit Agent and the Publish button gives you a website. How do you get an app people can download on iPhone and Android? [Despia](https://despia.com/) takes the published Replit address and builds the apps for the App Store and Google Play. You can keep using Replit for your website, database and server.

## Which Replit URL should I use in Despia?

Open **Publishing** in Replit and [publish the web project](https://docs.replit.com/cloud-services/deployments/about-deployments). Copy the deployed HTTPS address or the custom domain connected to that deployment. [Create your project in Despia Studio](https://v3.despia.com/) and set **Dynamic App Store Source** to the published URL.

If you have a customer portal, choose the page customers actually visit. For example, `https://example.com/requests` should take someone through sign-in and back to their requests. Try the URL on your phone while signed out of Replit. A workspace invitation or preview that only works while your editor is running is the wrong entry point.

## My Replit app has a server. What do I publish?

A static deployment can serve a frontend that uses an API hosted elsewhere. If the same project runs a server that accepts bookings, signs users in or reads a database, use a [Replit deployment type](https://docs.replit.com/cloud-services/deployments/autoscale-deployments) that runs your server, such as Autoscale for a suitable request-driven application.

Here’s a prompt for Agent if you’re unsure which one you need.

> Read <https://setup.despia.com/platform-support/replit>. Find the handler that creates a customer request in this web app. Does it run in this project or on a separate host? Recommend a Replit publishing option that keeps it working. Show the customer-facing HTTPS entry page and the names of required production secrets without printing their values. Check that a phone won’t call localhost.

Create a test request from your phone. Look for it in the customer account on the website. If the page loads but saving fails, verify the published app has access to its production database and the intended API origin. Never put a database credential in frontend code.

## Get the iPhone app into TestFlight

Set your app name and artwork in Despia. With an Apple Developer membership, [register the bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic) for the main app and any included extensions. Create the iOS record in App Store Connect and select the main identifier.

1. Generate a team API key with App Manager access. Under **Publish → iOS → Build Settings → Add Development Team** in Despia, [upload the key file and enter the Key ID and Issuer ID](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Keep this file out of Replit chat and the repository.
2. Start **Publish App** for iOS. Once Apple finishes processing, add the build to an internal TestFlight group. Invite an eligible team member.
3. Install the app on iPhone. Create a new request and attach a sample photo if your form supports it. Check that the request remains visible after signing out and back in.

## Build an Android app for Google Play

In Studio copy your package name from **Project → Android → Bundle ID**. Register that value in Play Console and create the app. Choose **Publish App → Google Android**. For a direct test install use an APK. To distribute through Google Play, [build and download a signed AAB](https://setup.despia.com/deployment/google-android/automatic).

In Play Console open **Testing → Internal testing** and create a release. Complete signing, upload the AAB, add a tester list and roll out. Share the opt-in link. Ask a tester to install from Play and sign in with the Replit app’s customer account. The Google account used to accept the invitation is separate from that login.

## Submit both listings

Give each reviewer a safe way to create a request. Provide credentials in the review fields, upload screenshots of the installed app and complete the privacy and content declarations.

* **Apple**. Select the processed iOS build, choose **Add for Review** and [submit the draft to Apple](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).
* **Google**. Complete App access and Data safety. Follow any [required closed testing](https://support.google.com/googleplay/android-developer/answer/14151465). When production access is available, [select your tested bundle for the production release](https://support.google.com/googleplay/android-developer/answer/9859348) and send changes for review from Publishing overview.

## Optional — share a public service page from the phone

A repair request may include a customer’s address. If they want to recommend the business, give them a button to share the public service page. Keep their private request URL out of the message.

Ask Replit Agent to install the NPM package, or run `npm install despia-native` in the web package. You can give the agent the exact behavior.

> Read <https://setup.despia.com/native-features/share-dialog>. Add a Share service button beside the existing public service link. Use the canonical service URL and its public title only. Keep the link usable on the website and leave the private request ID out of the payload.

Use this markup with your own published service address.

```html
<a id="service" href="https://example.com/services/bike-repair">Bike repair</a>
<button id="send-service" type="button" hidden>Share service</button>
```

In the bundled client module that runs after these elements exist, connect the button to [Despia’s native share sheet](https://setup.despia.com/native-features/share-dialog).

```javascript
import despia from 'despia-native'

const service = document.querySelector('#service')
const send = document.querySelector('#send-service')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  send.hidden = false
  send.addEventListener('click', () => {
    const message = encodeURIComponent(service.textContent.trim())
    const url = encodeURIComponent(service.href)
    despia('shareapp://message?=' + message + '&url=' + url)
  })
}
```

Publish the web change. Before submitting the mobile build, open Share and cancel. You should still see the request. Then send the link to a signed-out phone and check that Bike repair opens without exposing the request. Opening the sheet alone tells you nothing about delivery.

## What can you build around your Replit service page?

For an on-site service, [read an NFC tag in the Replit app](https://blog.despia.com/replit-nfc-mobile-app) to open the right location. If a particular service needs an age signal, [add a native age check](https://blog.despia.com/replit-mobile-app-age-assurance-old-build) at that step.

Building a game instead? [Try rewarded and interstitial ads with AdMob](https://blog.despia.com/replit-admob-interstitial-rewarded-ads). Use test ads and close one early to check that a skipped ad doesn’t grant a reward.

[Connect your published Replit app to Despia](https://despia.com/).
