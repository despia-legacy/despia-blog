---
title: "Turn a Base44 Web App into a Mobile App"
seoTitle: "Turn a Base44 Web App into a Mobile App"
seoDescription: "Convert your Base44 web app into a native mobile app and publish it to the App Store and Google Play, straight from the codebase you already built."
datePublished: 2026-07-23T10:13:12.379Z
cuid: cmrxcsai500000aj83yk876qo
slug: turn-a-base44-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/3b3975e6-28d5-49d6-93b8-053791462a62.png
tags: webview, webapp, pwa, base44

---

If you already have a Base44 web app, how do you get it on the App Store and Google Play and give people mobile features without starting again? You can use [Despia](https://despia.com/) to build iOS and Android apps from your published Base44 URL. Your pages, records and account logic stay in the web project.

Here’s a first release you can actually test. A customer opens a published listing in your app, taps **Share** and sends it through the phone’s native share sheet. The recipient should be able to open the listing without your login or a link to the Base44 editor.

## Which Base44 URL goes into Despia?

Start with the [published Base44 project](https://setup.despia.com/platform-support/base44). Open its HTTPS address in a private browser window. If the main product requires sign-in, check that you reach your customer login screen. If it requires access to your builder workspace, you have the wrong address.

Create a Despia project. Set **Dynamic App Store Source** to the stable address that should open when a customer taps the app icon. Keep your chosen bundle ID and Android package name with the release notes. If the app is already in a store, verify the existing identifiers, store accounts and signing setup before uploading a replacement.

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

## Publish and verify the first build

1. Publish the updated Base44 site. Open the public listing from a different browser with no active session. Confirm it exposes only the intended information.
2. Follow [Despia’s iOS setup](https://setup.despia.com/deployment/apple-ios/automatic) to configure the Apple identifiers and publishing credentials. Install the uploaded build through TestFlight.
3. Follow [the Android setup](https://setup.despia.com/deployment/google-android/automatic) for your Play Console account. Install the bundle through a test track.
4. Try a public listing, a private listing and a missing record. In a test environment, open the public page with a harmless preview query. Share to a second phone and confirm the query didn’t travel with it.

If the sheet opens but the recipient sees a login page, check the public route directly. Avoid granting anonymous access to the entire entity to make one link work. If the Share button is missing, check the installed build, the deployed site, visibility and slug in that order.

## What happens after the test?

Submit the tested versions through the respective store consoles. Provide review access for signed-in features and describe the app’s main task. A share sheet by itself cannot guarantee approval. For a paid product, the next useful step is to [connect the Base44 account to its subscription](https://blog.despia.com/base44-in-app-purchases-without-webhooks-revenuecat) so a returning subscriber can pick up where they left off.
