---
title: "Sign in With Apple in a WebView App on iOS and Android"
seoTitle: "Sign in With Apple in a WebView App on iOS and Android"
seoDescription: "Connect Sign in with Apple to a web app on iOS and Android. Check the App ID, Services ID, native sheet and system browser return path with Despia."
datePublished: 2026-07-19T05:29:51.737Z
cuid: cmrrcwi1m00000aj8a1qvfvw6
slug: web-app-apple-login-native-sign-in
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d4c70665-9476-4352-b701-a9271f248fad.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d4c70665-9476-4352-b701-a9271f248fad.png
tags: oauth, webview, webapp, pwa

---

You can offer Sign in with Apple from a web app on both phones. The important decision is which client is asking Apple for the credential.

For the first device test, [set up the WebView app in Despia and build for iOS and Android](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one).

## Which integration do I need?

| Context | Start here | Check first |
| --- | --- | --- |
| Installed iOS app | Native sheet on a compatible Despia build | App ID capability and signed profile |
| Android app | Apple web authorization through a system browser | HTTPS return page and link back to the installed app |
| Website | Apple JS popup or redirect | Services ID, allowed domain and return URL |

Apple’s [login rules](https://developer.apple.com/app-store/review/guidelines/) include exceptions. Read section 4.8 in the context of the services your app actually offers. A sign-in sheet alone doesn’t establish compliance.

## Configure Apple before changing the page

Enable Sign in with Apple on the App ID and refresh the provisioning profile before rebuilding. For web sign-in, associate a Services ID with the primary App ID and register the domain and exact return URL. Keep private credentials on your backend.

If you already use [Sign in with Apple JS](https://developer.apple.com/documentation/signinwithapplejs), load Apple’s library once. Initialize it with your own registered client and return URL. For popup mode set `usePopup` to true. Despia can handle that request through its compatibility bridge on supported builds and origins. Inside the existing async button handler, use Apple’s method directly.

```javascript
const response = await window.AppleID.auth.signIn()
```

Pass the result to your configured authentication provider for verification. Never print the response. For a Supabase integration using Despia’s native Apple handler, follow the [separate Supabase instructions](https://setup.despia.com/native-features/oauth/apple). That route uses the returned identity token and nonce. Choose one path per tap.

## Configure the Apple JS client

For a website using the popup integration, load Apple’s library from [Apple’s JavaScript SDK](https://developer.apple.com/documentation/signinwithapplejs). Keep initialization in your existing client setup. Use the actual Services ID and exact HTTPS return address registered for the website. The `state` and `nonce` values below must come from your own provider’s fresh, validated sign-in attempt.

```javascript
window.AppleID.auth.init({
  clientId: servicesId,
  scope: 'name email',
  redirectURI: returnUrl,
  state,
  nonce,
  usePopup: true
})
```

Your authentication provider must validate the result against the attempt that started it. Follow that provider’s requirements for the nonce. Avoid mixing an Apple JS popup and a second native request in the same handler.

A returning user may decline to share their real email. Keep the verified account association independent of the contact address a person chooses to display.

## Why can web sign-in work while iOS fails?

The audience for a native credential is the bundle ID. The web flow uses the Services ID. Check that your provider validates the correct one for the chosen path. Keep signature, issuer, expiry and nonce verification enabled.

## What about Android?

For Despia’s Android OAuth flow, have your backend prepare the authorization URL. Install `npm install despia-native` in the frontend and import the SDK once.

```javascript
import despia from 'despia-native'
```

Use the trusted authorization URL returned by your backend as `url` in the Android branch of your button handler.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('oauth://?url=' + encodeURIComponent(url))
```

Configure the registered callback and app return path before testing. Check cancellation and retry. Confirm that the same test customer sees the same profile on the website and phone. Never merge accounts based only on a matching display name.

## What should I enter for the return URL?

List each address by the system that receives it. These values can differ even if all the pages belong to the same company.

| Setting | Where it points |
| --- | --- |
| Apple Services ID return URL | The HTTPS receiver for Apple’s web response |
| Hosted provider’s allowed return address | The approved destination after the provider completes sign-in |
| App return route | The route your installed build can handle after authorization |

When a hosted provider handles Apple’s response, copy that provider’s registered callback exactly. If your backend handles Apple directly, register its HTTPS endpoint instead. Compare the scheme, host, path and trailing slash. Keep production return addresses separate from preview deployments.

## What changes with an existing Supabase account?

If you use the native handler described in the [Apple integration guide](https://setup.despia.com/native-features/oauth/apple), the provider must accept the iOS bundle ID for native tokens while retaining the website’s Services ID. Keep nonce verification enabled. Once the handler returns a credential, pass the returned nonce through the provider’s documented verification path.

Check a returning customer before allowing new account creation. If the same person lands on a blank profile, investigate how the provider maps the native identity. A change of Apple developer team can require a separate account migration. Plan another way for existing users to sign in before that change.

## A practical sign-in test

Use an account with a known saved item. Open the website, sign out and return through Apple. Repeat on the iPhone build and then Android. Confirm that a cancelled attempt never creates a profile. Test a second attempt without refreshing the page. For a Vue project, check [cached login views](https://blog.despia.com/vue-js-apple-login-native-sign-in). In React, inspect [which action launches the sheet](https://blog.despia.com/react-apple-login-native-sign-in).

Use [Despia’s Apple sign-in reference](https://setup.despia.com/native-features/oauth/apple) for the provider-specific setup. [Build your signed app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=web-app-apple-login-native-sign-in&utm_content=home_1).
