---
title: "Update Your App Without App Store Resubmission"
seoTitle: "Update Your App Without App Store Resubmission"
seoDescription: "Some app changes ship over the air. Others need an App Store resubmission. Learn how to update your app without resubmitting, on iOS and Android."
datePublished: 2026-07-03T11:23:18.983Z
cuid: cmr4uhf0900000ajdg63fd0fk
slug: update-your-app-without-app-store-resubmission
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a45ec791-59f5-451c-8c4f-aae125464c86.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a45ec791-59f5-451c-8c4f-aae125464c86.png
tags: webview, webapp, pwa, appreview

---

Can you update your Despia mobile app without a new store submission? For a copy fix on an existing web screen, you can usually publish at your production URL. Changing what the signed app contains is a different release.

Try this on a [Despia test project](https://despia.com/) before changing the live app. Update a help sentence on the website, then add an app icon shortcut in the native settings. Compare what appears on the existing installation with what appears after a rebuild. The shortcut is compiled into the binary.

Check both the installed build and the applicable store rules before deployment. A technical ability to deliver an update doesn’t establish permission to ship it.

If your app isn’t in the stores yet, [start with the first iOS and Android release](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) in Despia.

## What ships over the air and what needs a resubmission

Every change to a Despia app is one of two things: a web layer change or a native binary change.

A connected app gets updated web content when it loads a fresh version. Cache settings, offline operation and service workers can delay that change. See [Despia’s OTA guidance](https://setup.despia.com/best-practices/updates/overview).

Native binary changes require a new build submitted to Apple and Google. New permissions, new entitlements, new native SDKs, and anything compiled into the container itself.

Ask whether the installed build already supports the change and whether the feature stays within the app’s reviewed behavior. Check both before treating it as a web-only release.

## Why does changing the App Start URL need a resubmission?

The App Start URL is the first thing the native container loads when the app launches. It is not fetched from your web layer at runtime, it is compiled into the binary as the entry point. Changing it changes the binary itself, which puts it firmly on the native side of the line.

That means the same process on both platforms:

1.  Change the App Start URL in Despia.
    
2.  Increment the bundle version in Despia > Settings > Versioning.
    
3.  Rebuild for iOS and Android.
    
4.  Submit both builds for review.
    

Keep the current version working while the update rolls out. Existing installations can remain on older binaries.

## Which changes need a new App Store and Google Play build?

| Change | Where it lives | How it ships |
| --- | --- | --- |
| Layout, styling, copy, components | Web layer | OTA |
| New API call or data transformation | Web layer | OTA |
| Change to login flow | Depends on provider | Check callbacks, entitlements and store login rules |
| New analytics integration | Web script or native SDK | Review consent and disclosures. Rebuild for native SDKs |
| New use of an existing permission | Depends on scope | Check purpose strings, actual behavior and review requirements |
| **App Start URL** | **Native binary** | **App store submission** |
| New permission | Native binary | App store submission |
| New native SDK (payments, biometrics) | Native binary | App store submission |
| Changing entitlements | Native binary | App store submission |

Inspect the signed binary and its current permissions. Check purpose strings and privacy disclosures for the proposed use. A camera permission by itself doesn’t mean a new feature is ready to ship.

## Keep OTA updates within App Store and Play Store rules

Read [Apple’s guidelines 2.3 and 2.5.2](https://developer.apple.com/app-store/review/guidelines/) and [Google Play’s device and network abuse rules](https://support.google.com/googleplay/android-developer/answer/16559646?hl=en). A WebView does not exempt your app from store policy.

If the change affects the main purpose, payment flow, data collection or access to device capabilities, check the relevant policy and release requirements before enabling it.

Three checks before release

**Explain the available features.** Make the submitted experience reviewable and disclose functionality in your review notes.

**Be conservative with a full redesign.** An overhaul that makes the app look and behave like a different product can attract review questions even when it is technically web-layer only. If a change substantially alters the experience, ship it as a binary so the version bump is honest and the intent is unambiguous.

**Declare tracking before you add it.** Adding PostHog, Segment, or Mixpanel via OTA is fine on its own. The caveat is Apple's App Tracking Transparency framework: if the tool shares data with advertisers, the consent prompt must be declared in the binary. Add the ATT declaration upfront and store consent server-side, so a later OTA deployment can check it before it initialises anything.

## Ship the binary before the web layer that depends on it

If a change spans both sides, meaning new native capability plus web code that calls it, the order is not optional.

1.  Make the native change in Despia.
    
2.  Increment the bundle version.
    
3.  Submit to both stores.
    
4.  Wait for approval.
    
5.  Deploy the web layer via OTA.
    
6.  Gate the new code with VersionGuard.
    

Deploy step 5 before step 4 finishes and users on the old binary hit web code calling a native API their device does not have yet. That is the most common self-inflicted bug in hybrid deployment.

## Gate the transition with VersionGuard

After any binary update there is a window where some users have the new build and some do not. VersionGuard reads `window.bundleNumber` from the runtime, which is available synchronously before your app starts, so you can gate on it with no loading state and no flash of wrong content.

A guard renders its children only when the version is in range and renders nothing otherwise. To handle the transition, pair a `min_version` guard for the new path with a `max_version` guard for the old one. The bounds are inclusive.

```jsx
import { VersionGuard } from 'despia-version-guard';

// New flow: only users on the 2.1.0 binary or later
<VersionGuard min_version="2.1.0">
  <NewFeature />
</VersionGuard>

// Old flow: anyone still on the previous binary
<VersionGuard max_version="2.0.0">
  <LegacyFlow />
</VersionGuard>
```

Test the older and newer binaries against the same deployment. Verify that an unsupported device can continue the existing workflow without calling a missing API.

## Test before it reaches users

Whether the change went out OTA or as a binary, the verification is the same. Deploy a visible change, confirm it is live in a browser, force close the native app completely rather than backgrounding it, wait a couple of seconds, reopen, and confirm the change appears. If it does not, check for service worker caching, purge your CDN cache, and make sure the app was fully closed.

Display a build timestamp or version hash somewhere in your UI during development. It removes all guesswork about which version is running in the container.

## Common questions

### Can you update an app without resubmitting to the App Store?

Often, for routine fixes to existing web content. New native capabilities require a new build. Changes to the app’s behavior may need review even when implemented on the web.

### Does changing the App Start URL require a new build?

Yes. The App Start URL is compiled into the native binary as the launch entry point, so changing it requires a rebuild and a resubmission to both the App Store and Google Play. OTA does not apply to it.

### Do OTA updates need App Store review?

Check the proposed change. Correcting a typo in an existing screen and adding a new payment flow carry different review obligations.

### Will Apple or Google reject an OTA update?

Stores can take action if an update violates their rules. Avoid introducing undisclosed functionality and keep the store listing accurate.

### Is the process different on iOS and Android?

Both can load updated web content. Evaluate each store’s requirements separately before shipping.

## Get it on the stores

Take the app you already built and ship it to iOS and Android from one codebase, with native device access and over-the-air updates for everything that lives in the web layer. Code signing and submission run from the browser, no CLI and no Mac required.

[See the setup docs at setup.despia.com](https://setup.despia.com)
