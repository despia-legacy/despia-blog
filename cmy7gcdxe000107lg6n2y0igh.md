---
title: "Turn a Webflow and Wized Web App Into a Mobile App"
seoTitle: "Turn a Webflow and Wized Web App Into a Mobile App"
seoDescription: "Publish your Webflow and Wized app to the App Store and Google Play with Despia. Test member access on both phones and add native feedback to a button."
datePublished: 2026-12-28T15:48:44.529Z
cuid: cmy7gcdxe000107lg6n2y0igh
slug: webflow-wized-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/56ff27c2-d0fd-4423-9da4-e7209de20088.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/56ff27c2-d0fd-4423-9da4-e7209de20088.png
tags: javascript, mobile-development, webflow

---

If you built your customer portal with Webflow and Wized, you already have most of what you need for a mobile app. [Despia](https://despia.com/) can open the published portal when customers tap your icon. You can keep designing pages in Webflow and managing requests and interactions in Wized.

Here’s how to give a member an app they can install from the App Store or Google Play and use to access their account.

## Which Webflow page should the app open?

Start with a signed-out visitor. Open the published URL in a private browser window. If the home page sells memberships and the portal lives at `/members`, try opening that path directly. A new customer should see a sign-in screen or a useful public view. A returning member should reach their own dashboard after authentication.

In [Despia Studio](https://v3.despia.com/) create a project. Name the app, upload its icon and set **Dynamic App Store Source** to the full HTTPS address of that entry page. Use the domain where your Wized configuration works in production. A Designer preview link can leave everyone except you looking at a login screen for the wrong product.

## Give your first member a Google Play install

1. Open **Project → Android → Bundle ID** in Despia. Use that package name when registering the app in Google Play Console. Create the app and complete the account setup prompts.
2. In **Publish App → Google Android** [build a signed AAB](https://setup.despia.com/deployment/google-android/automatic). Use an APK if you only need a direct installation for a quick check.
3. In Play Console open Internal testing, add your tester’s Google account and create a release. Complete app signing, upload the bundle, review the release and roll it out. Send the tester the opt-in link.

Ask the member to save a listing, close the app and sign in on the website. If the saved item is missing there, check whether your Wized action wrote to the backend or only changed a local variable. A device installation gives you another session. It won’t synchronize local state for you.

## Get the same portal into TestFlight

[Register the Apple identifiers](https://setup.despia.com/deployment/apple-ios/automatic) shown for the project, including any required extensions. Create an iOS record in App Store Connect under the main bundle ID. Generate an App Manager team API key and [connect it to Studio](https://setup.despia.com/deployment/apple-ios/publishing-credentials) through **Publish → iOS → Build Settings → Add Development Team**. Enter the Key ID and Issuer ID and upload the .p8 file there. Keep the private key out of Webflow custom code.

Run **Publish App** for iOS. Once Apple finishes processing, add the build to an internal TestFlight group and invite an eligible App Store Connect user. Install it on iPhone and open the saved listing. Sign out, then sign in with a second test account. Verify that the first member’s details disappear and the server limits access to the second member’s records.

## Make a Wized button feel native

Suppose members tap a heart to save a place. Keep the save action. You can add a light tap when the user touches the control without making a second request to the database.

In [Webflow’s site head code](https://help.webflow.com/hc/en-us/articles/33961357265299-Custom-code-in-head-and-body-tags) load the SDK once, then republish the site.

```html
<script src="https://cdn.jsdelivr.net/npm/despia-native/index.min.js"></script>
```

In Wized select the heart’s [click event](https://docs.wized.com/elements/events). Add a [Run function action](https://docs.wized.com/global-events/actions-available) with this JavaScript.

```javascript
const despia = globalThis.despia
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia && typeof despia === 'function') {
  despia('lighthaptic://')
}
```

Publish the Wized changes. The [haptic](https://setup.despia.com/native-features/haptic-feedback) acknowledges a tap. Fill the heart only after the save succeeds, and show a retry if it fails. Check that the button still saves in Safari. For a member check-in, [connect an NFC scan to a Wized action](https://blog.despia.com/webflow-wized-nfc-mobile-app). Try a second scan with an unknown tag and check that the first member’s details no longer appear.

## Submit a portal the reviewer can open

Provide a working review account with sample listings and instructions to find the saved screen. Complete both listings and disclose the data handled by the portal and integrations. In App Store Connect select the tested build, complete App Privacy and review details, then [Add for Review and Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). On Google Play fill out App access and Data safety, meet any [closed testing requirement](https://support.google.com/googleplay/android-developer/answer/14151465) and [submit the production release](https://support.google.com/googleplay/android-developer/answer/9859348) for review.
