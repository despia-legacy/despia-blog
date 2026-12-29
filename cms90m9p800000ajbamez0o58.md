---
title: "Lovable App Store Error: Invalid URL Scheme Fix"
seoTitle: "Lovable App Store Error: Invalid URL Scheme Fix"
seoDescription: "Fix an invalid iOS URL scheme for a Lovable web app packaged with Despia. Keep your project name and check the Supabase return path on a fresh build."
datePublished: 2026-07-31T14:05:50.143Z
cuid: cms90m9p800000ajbamez0o58
slug: lovable-app-store-error-invalid-url-scheme-fix
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4677a3e2-e099-4fc6-bd42-ccebae7b40b2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/4677a3e2-e099-4fc6-bd42-ccebae7b40b2.png
tags: ios, ios-app-development, ai-tools, aitools, iosdevx, lovable

---

If your Lovable website signs users in correctly but the iOS upload fails with an invalid URL scheme, keep the working website configuration intact. In [Despia](https://despia.com/) you can give the mobile build its own scheme without renaming the Lovable project.

To check the corrected iPhone build, [follow the Lovable guide from Despia to TestFlight and store review](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

## Which redirect should I change in Supabase?

Open the sign-in code in Lovable. Follow one login from the button to the page that opens after the provider returns. If your project uses Supabase, you may see a provider callback, an allowed redirect back to your site and a final link into the app. They serve different purposes.

For example, the provider can send the browser to a registered HTTPS callback. Your web callback can then return control to a Despia app using a link such as `weekplan://oauth/auth`. In that example the editable scheme is **weekplan**. Replacing every HTTPS address with the app link could break the browser login that already works.

## Trace the change in Lovable

Paste this into the project before asking for edits.

> Read https://setup.despia.com/native-features/url-scheme and https://setup.despia.com/native-features/oauth/introduction. Find the login button, the Supabase redirectTo value, the callback page and any deeplink_scheme fallback. List the file and line for each one. Identify which addresses must remain HTTPS and which reference the old native scheme. Do not change production settings, weaken state checks, print tokens or show secrets.

Check the findings against the provider dashboard. Your coding agent may see the repository without having access to allowed redirect URLs configured outside it.

## Set the scheme in the iOS build

1. Use the deployed Lovable site as the Despia source. Open **App → Settings → Dynamic App Source → URL Scheme**. Enter a value that starts with an ASCII letter and contains only letters, digits, dots, hyphens or plus signs.
2. Update only the allowed redirects and callback configuration that depended on the previous value. For a live product, plan for customers who still have the previous binary. Select the correct return destination from trusted configuration for each login attempt.
3. [Rebuild for iOS](https://setup.despia.com/deployment/apple-ios/automatic) and install that exact version. A website deployment alone leaves the old registration on the device.

## Test the old and new login paths

| Start here | What to verify |
| --- | --- |
| Website in a private browser window | Sign-in completes on the website |
| New TestFlight build | The system browser returns to the same customer’s account |
| Previous build during rollout | Existing users can still return after authentication |
| Cancel, then start again | No stale login completes the new request |

If upload still fails, compare the rejected string to the one in your [Despia URL Scheme field](https://setup.despia.com/native-features/url-scheme). If they differ, check the uploaded build number and any other registered schemes before changing Supabase again.
