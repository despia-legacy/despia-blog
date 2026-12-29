---
title: "Why iOS Universal Links and Android App Links Stop Working After a Hosting Move"
seoTitle: "Fix iOS Universal Links and Android App Links After a Move"
seoDescription: "Fix iOS Universal Links and Android App Links after changing hosts. Catch redirects and HTML fallbacks, then check the signed app and test real links."
datePublished: 2026-12-26T12:50:00.061Z
cuid: cmy4f2tjb000008k1hj1h66wp
slug: universal-links-android-app-links-hosting-migration
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e409a97b-4577-42bc-9ee0-17d1197d81ee.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e409a97b-4577-42bc-9ee0-17d1197d81ee.png
tags: javascript, web-development, android, claude-code

---

You’ve moved your web app to a new host. The homepage loads, your customers can sign in, but a link in an email opens the browser instead of your mobile app. Before changing your React router or asking Claude Code to rewrite navigation, check what your new host serves under `/.well-known/`.

In [Despia](https://despia.com/), compare the host in the installed build’s link configuration with the host in the actual message. A redirect that makes the home page look healthy in Safari can hide a missing association file on the original domain. Test the URL someone received before testing its final destination.

We reproduced a hosting mistake where both verification files returned HTTP 200 and neither one contained JSON. The response body told us why. The site was sending its homepage for every unknown path.

For a new app, [set up the domain and store builds in Despia](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) before testing links on iPhone and Android.

## What should my domain return?

Check the exact hostname in the shared link. If the link starts with `https://app.example.com`, a successful test on `www.example.com` tells you nothing about that host.

| Platform | Path on the HTTPS host | What to look for |
| --- | --- | --- |
| iOS | `/.well-known/apple-app-site-association` | A JSON object with the expected app identifier and link rules. The filename has no extension. |
| Android | `/.well-known/assetlinks.json` | A JSON array with the intended package name, signing certificate fingerprint and link handling relation. |

For the [Despia deep linking setup](https://setup.despia.com/native-features/deeplinking), serve each file directly as `application/json` without a redirect. Make both paths available without signing in.

## How can I check the response without following redirects?

Replace the example domain with your own production host. Run these in a terminal. Keep the response headers visible and inspect the first lines of the body.

```bash
curl -i https://app.example.com/.well-known/apple-app-site-association
curl -i https://app.example.com/.well-known/assetlinks.json
```

If the body starts with `an HTML doctype`, check which route handled the request. A deployment may send the single-page app’s entry document for any file it can’t find. If you see a redirect, inspect the Location header. A browser can follow a redirect and show the correct JSON while hiding the first response from you.

## What did the local test catch?

We requested both paths from a local Node.js server in three configurations. We disabled automatic redirects in the test client and tried to parse each response as JSON.

| Server configuration | First response for both paths | JSON parsing |
| --- | --- | --- |
| Homepage fallback | 200, text/html | Failed |
| Redirect to the homepage | 302, empty body | Failed |
| Direct JSON files | 200, application/json | Passed |

These six requests tested delivery only. We used placeholder JSON with no valid app association. They didn’t test production HTTPS, Apple’s CDN, Android verification or an installed app. A valid JSON response is only the first check.

## What should I ask Claude Code to change?

Start in the repository that builds your deployed website. Give [Claude Code](https://setup.despia.com/platform-support/claude-code) the failing path and the response type, then ask it to trace the file through deployment.

> Read <https://setup.despia.com/native-features/deeplinking>. Locate both association files in the source tree and production build output. Check whether the deployment includes the hidden .well-known directory. Trace the order of static file handling, authentication redirects and the single-page fallback. Show the smallest change that serves these two public JSON files directly. Keep login protection on private routes. Leave the app IDs and signing fingerprints unchanged.

If the files are missing from the production output, correct the static asset copy step. If they’re present but you get the homepage, give the two exact paths priority over the fallback. Deploy to a test host first, then repeat the requests on the production hostname.

## Both files look right. Why does the browser still open?

**On iOS**, check the associated domain in the signed app and confirm that the exact link path matches the file’s rules. Apple’s CDN can have a different copy from the origin after a deployment. Follow [Apple’s Universal Links troubleshooting guide](https://developer.apple.com/documentation/technotes/tn3155-debugging-universal-links). Try a link from Notes instead of typing an address into Safari.

**On Android**, compare the package name and SHA-256 fingerprint against the build customers installed. When Google Play signs your release, check the app signing certificate. Your upload certificate can be different. See [Google’s Digital Asset Links instructions](https://developer.android.com/training/app-links/configure-assetlinks).

**In Despia**, check the HTTPS production host, the domain declared by the signed app and the Web App Synchronization setting for each platform. Serving the same domain from a different host provider is different from moving customers to a new domain. A website deployment alone can’t add a missing domain declaration to an installed binary.

## Read the JSON before changing the router

Here are two illustrative response bodies for a fictional app. Replace the identifiers with values from your signed build. The certificate below is deliberately abbreviated and cannot be deployed.

**iOS** uses an object at the root. This example uses the components form of the association file and covers links like `/orders/42`.

```json
{
  "applinks": {
    "details": [{
      "appIDs": ["ABCDE12345.com.example.orders"],
      "components": [{ "/": "/orders/*" }]
    }]
  }
}
```

For this shape, `ios.applinks.details[0].appIDs[0]` reads the application identifier. Compare the prefix and bundle ID with the app's signed application identifier. `ios.applinks.details[0].components[0]["/"]` gives the path rule. The slash is a literal JSON key, so JavaScript needs brackets. A link to `/order/42` has a different path and misses this rule.

**Android** starts with a list of statements.

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.orders",
      "sha256_cert_fingerprints": ["AA:BB:…"]
    }
  }
]
```

If you have several apps on one domain, inspect all statements. In a console on your own production origin, run this after the direct HTTP check.

```js
const response = await fetch('/.well-known/assetlinks.json', {
  redirect: 'error', cache: 'no-store'
})
if (!response.ok) throw Error('HTTP ' + response.status)
const statements = await response.json()
if (!Array.isArray(statements)) throw Error('Expected a list')
console.table(statements.map(item => ({
  app: item.target?.package_name,
  handlesLinks: item.relation?.includes(
    'delegate_permission/common.handle_all_urls'
  ),
  fingerprints: item.target?.sha256_cert_fingerprints?.length
})))
```

Expect a row for the installed package with `handlesLinks` set to `true`. A fingerprint count of one only proves an entry exists. Compare its full value with the certificate that signed the distributed app. For Play App Signing check the app signing certificate, which may differ from the upload certificate. A service worker can intercept browser requests, so keep the direct HTTP check as a separate test.

## How do I confirm the migration worked?

Send one real link to an existing page by email. On both iOS and Android, test it with the app installed and check that the intended screen opens. Repeat without the app and verify the website can serve that path directly.

If the app opens but displays the homepage, trace the destination inside the app. If the browser returns a 404 for just one route, check the [Next.js static export example](https://blog.despia.com/nextjs-mobile-app-static-export-404). If you’re leaving Lovable, use the [Claude Code migration guide](https://blog.despia.com/move-off-lovable) to separate editor, hosting and domain changes.

[Configure your mobile app in Despia](https://despia.com/) and keep one known working link in your release checklist for each domain you support.

When the exact same link fails only inside TikTok, [test the AppsFlyer OneLink handoff](https://blog.despia.com/fix-appsflyer-onelink-white-pages-in-tiktok-s-webview) before changing the destination page.