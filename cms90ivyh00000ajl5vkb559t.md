---
title: "Invalid URL Scheme: Fix the ITMS-90158 Upload Error"
seoTitle: "Invalid URL Scheme: Fix the ITMS-90158 Upload Error"
seoDescription: "Fix ITMS-90158 during iOS upload. Validate the scheme, rebuild your Despia app and test OAuth callbacks on the installed version before submitting again."
datePublished: 2026-07-31T14:03:12.351Z
cuid: cms90ivyh00000ajl5vkb559t
slug: invalid-url-scheme-fix-the-itms-90158-upload-error
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6930eb44-2c59-4562-b287-08d4c24a5f9c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6930eb44-2c59-4562-b287-08d4c24a5f9c.png
tags: ios-apps, ios, ios-app-development

---

If Apple’s upload message says **ITMS-90158** and names an invalid URL scheme, copy just the rejected scheme. You can check its syntax locally before spending time on another build. In [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=invalid-url-scheme-fix-the-itms-90158-upload-error&utm_content=home_1), the scheme you control lives in the native app settings.

## Which characters can I use?

The [URI syntax in RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-3.1) starts a scheme with an ASCII letter. The remaining characters may be ASCII letters, digits, plus signs, periods or hyphens. Enter the scheme alone. The delimiter and route belong in the link.

Run this in a browser console. Replace the example strings with the scheme names from your upload message. Leave out any private callback data.

```javascript
const schemes = ['4fit', 'my_app', 'café', 'fitclub://', 'fit-club2']
console.table(schemes.map(scheme => ({
  scheme,
  validSyntax: /^[A-Za-z][A-Za-z0-9+.\-]*$/.test(scheme)
})))
```

Only the last entry should show `true`. The check tests syntax. It cannot establish ownership, check for conflicts with other apps or predict whether Apple will accept the build.

## Which entry did the uploaded app register?

If you own the Xcode project, inspect the URL types of the app target in the archived release. For a managed build, compare the rejected value with the one shown in the build configuration. A difference may indicate an earlier build or another URL type registered by an integration.

In Despia open [App → Settings → Dynamic App Source](https://setup.despia.com/native-features/url-scheme). Enter the valid name in **URL Scheme** and save it. For example, entering `fit-club2` allows links starting with `fit-club2://`.

## What else changes when I choose a new scheme?

1. Find the old scheme in the login callback, provider allowlist, shared links and any fallback used by the app. Keep unrelated HTTPS callbacks in place.
2. Bind the return path to the login attempt on your server. Validate OAuth state and use only an approved destination. Never turn an arbitrary value received in a callback into a credential destination.
3. Make a fresh native build. Try a real sign-in from the installed version and a cancelled attempt. During a staged rollout, test the previous binary too.
4. [Upload the corrected binary](https://setup.despia.com/deployment/apple-ios/automatic) and confirm the processed build number. If validation reports another string, test it separately.

A browser preview can check the web page. The installed app is where you can check whether the operating system actually opens the right product.

If a builder generated the project, follow the matching configuration path for [Base44 URL schemes](https://blog.despia.com/base44-app-store-error-invalid-url-scheme-fix) or [Lovable URL schemes](https://blog.despia.com/lovable-app-store-error-invalid-url-scheme-fix) before creating the replacement binary.