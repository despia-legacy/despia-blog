---
title: "Turn a Base44 Web App into a Mobile App"
seoTitle: "Turn a Base44 Web App into a Mobile App"
seoDescription: "Convert your Base44 web app into a native mobile app and publish it to the App Store and Google Play, straight from the codebase you already built."
datePublished: 2026-07-23T10:13:12.379Z
cuid: cmrxcsai500000aj83yk876qo
slug: turn-a-base44-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/012a1756-9190-490b-9292-fd4f9ed3edaa.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/012a1756-9190-490b-9292-fd4f9ed3edaa.png
tags: webview, webapp, pwa, base44

---

Have you finished your Base44 web app and want a customer to find it in the App Store or Google Play? With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-base44-web-app-into-a-mobile-app&utm_content=home_1), you can publish both mobile apps from your existing Base44 URL. Keep the pages, data and account permissions you’ve already set up.

## Which Base44 link do I paste into Despia?

Publish the app in Base44 and copy its customer-facing HTTPS address. [Create a Despia project](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=turn-a-base44-web-app-into-a-mobile-app&utm_content=studio_1) and set **Dynamic App Store Source** to that URL. For a directory, open the searchable list instead of a link to one record. People can choose an item after launch.

Open the URL in a private tab. A private directory should ask for a customer login. If you see the Base44 editor, copy the published link instead. [See the Base44 setup](https://setup.despia.com/platform-support/base44).

Upload your icon and set the display name. Choose an iOS bundle ID and Android package name under accounts you control. If you’d like users to share listings from their phones, follow the optional example below before your final store tests.

## Get the Base44 app onto an iPhone

Use your Apple Developer membership to [register the identifiers for the build](https://setup.despia.com/deployment/apple-ios/automatic). Create the app record in App Store Connect with the same primary bundle ID. Generate a team API key with App Manager access.

In Despia go to **Publish → iOS → Build Settings → Add Development Team**. Upload the [private key file](https://setup.despia.com/deployment/apple-ios/publishing-credentials), supply the Key ID and Issuer ID and save. Choose **Publish App**. After Apple processes the upload, open TestFlight in App Store Connect, add the build to an internal testing group and invite an eligible tester.

Install it from TestFlight. Save a listing to your favorites on the phone and open your account on the website. If the item is missing, check that you used the same Base44 account and that favorites are stored in your backend.

## Create the Android listing and upload the app

1. In **Project → Android → Bundle ID**, copy the package name. Register that exact value in Play Console and create your app.
2. In **Publish App → Google Android**, select [Android App Bundle](https://setup.despia.com/deployment/google-android/automatic). Download the signed AAB. Choose APK only for a direct device install outside Play.
3. In Play Console, create a release on **Internal testing**. Upload the AAB, complete signing and roll out to your test list. Share the opt-in link. Test with a second account and verify that it cannot see the first account’s private favorites.

## Send the two builds for review

Prepare screenshots and a reviewer account with sample listings. Describe how to search, save and reopen an item. Complete the privacy forms for each store.

**Apple**. Attach the tested build to your app in App Store Connect and choose **Add for Review**. Open the submission and [submit it to App Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

**Google**. Finish App access and Data safety. Check [whether closed testing is required](https://support.google.com/googleplay/android-developer/answer/14151465) before applying for production. Once eligible, [prepare your production release](https://support.google.com/googleplay/android-developer/answer/9859348) with the tested AAB and send pending changes for review.

## Optional — let customers share a Base44 listing

A link sent to a friend should open the public listing without exposing the sender’s account. Here’s how to add the phone’s share sheet.

## Give Base44 the native share documentation

You can add [Despia’s optional documentation MCP](https://setup.despia.com/mcp-server) through [Base44’s custom MCP settings](https://docs.base44.com/documentation/account-and-billing/setting-up-a-custom-mcp) if available in your workspace. Use `https://setup.despia.com/mcp` for the server. The connector helps the builder read the current API. The app still needs its own JavaScript integration.

Paste this into the builder.

> Read https://setup.despia.com/native-features/share-dialog and https://setup.despia.com/platform-support/base44. Identify the existing public listing route and the field that holds its public slug. Install despia-native from NPM. Add the native share action to the published listing view only. Keep the web share action in a normal browser. Never send the current location, preview parameters, customer IDs or private attachments. Show me how a signed-out recipient is authorized to view the public fields.

## Choose the public record, not the current browser URL

For an example project, assume an existing public route at `/listing/:slug` and a record named `listing`. These field names are an example of your application data. Adapt them to the actual entity in Base44.

```json
{"slug":"summer-workshop","visibility":"public","title":"Summer workshop"}
```

The route here uses `listing.slug`. The database must independently enforce which records and fields are public. Hiding a button can’t protect a private record. If your entire product is private, use a public landing page or a deliberately designed invitation flow instead.

## Open the iOS or Android share sheet

Add the import at the top of your existing React page. If you use the repository directly, install it with `npm install despia-native`.

```javascript
import despia from 'despia-native'
```

Place this JSX in the existing client-rendered listing view, after the record loads. Replace `https://example.com` with your production origin and adapt the path. Keep your existing browser share link outside the mobile branch.

```jsx
{navigator.userAgent.toLowerCase().includes('despia') &&
  listing?.visibility === 'public' &&
  /^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(listing.slug ?? '') && (
    <button type="button" onClick={() => {
      const link = new URL('/listing/' + listing.slug, 'https://example.com')
      const message = encodeURIComponent('Take a look at this listing')
      const url = encodeURIComponent(link.href)
      despia('shareapp://message?=' + message + '&url=' + url)
    }}>
      Share
    </button>
  )}
```

This example accepts lowercase slugs separated by hyphens. For the sample data, the recipient should get `https://example.com/listing/summer-workshop`. The phone chooses which share destinations are available. Dismissing the sheet doesn’t mean somebody sent the link.

Publish the Base44 page. Send a listing to a phone that has never signed into your app. Check that the recipient can open the public details and that any private actions still require authorization. Cancel the share sheet and confirm that the same listing remains open.

If customers also find listings in person, [use NFC in Base44](https://blog.despia.com/base44-nfc-mobile-app) to open a listing from a physical tag. Compare the record with the one reached through the shared link.

If your app follows a trip after the user leaves the map, [review the Base44 background GPS setup](https://blog.despia.com/base44-background-gps-tracking) before choosing a refresh policy.