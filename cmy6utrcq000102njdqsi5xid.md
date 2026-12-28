---
title: "Does Your PWABuilder iOS App Support Apple Declared Age Range?"
seoTitle: "Check Apple Declared Age Range in a PWABuilder iOS App"
seoDescription: "Inspect your signed PWABuilder iOS app, trace the native bridge and compare maintaining your own Apple integration with using Despia."
datePublished: 2026-12-28T05:46:23.540Z
cuid: cmy6utrcq000102njdqsi5xid
slug: pwabuilder-ios-declared-age-range-audit
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0941f545-39e7-46ff-897e-a55bd7ffe230.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0941f545-39e7-46ff-897e-a55bd7ffe230.png
tags: ios, pwa

---

If you packaged a PWA with PWABuilder, how do you know whether the installed iPhone app can request Apple’s Declared Age Range? Looking at the web manifest won’t tell you. Start with the native project and the version you actually signed.

[PWABuilder’s iOS project](https://github.com/pwa-builder/pwabuilder-ios-app-store) gives you native source you can inspect and customize. You may already have some of the work in place. Here’s how to check before deciding whether to extend that project or move the integration to [Despia](https://despia.com/).

## Inspect the app inside your archive

On a Mac, open Xcode’s Organizer and locate the archive for your test release. Reveal it in Finder. In Terminal set the path to that archive’s app bundle, replacing both example names.

```bash
APP="/path/MyApp.xcarchive/Products/Applications/MyApp.app"
/usr/libexec/PlistBuddy -c 'Print :CFBundleIdentifier' "$APP/Info.plist"
/usr/libexec/PlistBuddy -c 'Print :CFBundleVersion' "$APP/Info.plist"
codesign -d --entitlements :- "$APP"
```

Compare the first two lines of output with the bundle identifier and build you intended to test. In the entitlement output look for [Apple’s Declared Age Range key](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.declared-age-range). The relevant fragment looks like this when enabled.

```xml
<key>com.apple.developer.declared-age-range</key>
<true/>
```

If the command fails, resolve the path or signing issue before drawing conclusions. If it succeeds but the key is missing, check the target’s capabilities, the matching App ID and the provisioning profile. Inspect the newly signed product again after rebuilding. A setting in the developer portal alone doesn’t tell you what shipped.

## Follow the trip from JavaScript to iOS and back

From the exported project root, use this first pass to find likely integration points.

```bash
grep -R -n -E 'DeclaredAgeRange|AgeRangeService|WKScriptMessageHandler|callAsyncJavaScript|evaluateJavaScript' --include='*.swift' .
```

A search can miss a dependency distributed in compiled form. It can also find a message handler that only handles unrelated features. Follow one actual button tap through the code. Which message does the page send? Where does native code ask Apple? Which response updates the page if the person declines?

If your team owns that path and it works on your supported devices, keeping the project can make sense. If you want a documented JavaScript interface across iOS and Android, compare that maintenance work with the following Despia route.

## Run a separate Despia proof of concept

1. Use the same web test page in a Despia project. Open **App → Addons → Age Assurance**.
2. Enable Declared Age Range for the matching Apple identifier. Regenerate the profile, increment the version code and install the rebuilt app. See the [configuration reference](https://setup.despia.com/native-features/age-assurance).
3. Add this read-only block to the top-level HTML page. It checks the Despia integration specifically. It cannot diagnose a custom PWABuilder bridge.

```html
<output id="provider"></output>
<script>
  const ready = window.ageAssuranceAvailable === true
  const apple = window.ageAssuranceProvider === 'apple'
  document.querySelector('#provider').textContent = ready && apple
    ? 'Apple provider available'
    : window.ageAssuranceReason || 'No Despia provider detected'
</script>
```

On a supported iPhone look for **Apple provider available**. Then run the [interactive request and callback test](https://blog.despia.com/webview-age-assurance-apple-declared-age-range-google-play) and exercise both sharing and declining. Provider availability alone supplies no age information.

Before replacing an existing release, compare signing, authentication redirects, push delivery, stored sessions and upgrade behavior on a test device. A successful age check answers one integration question. It doesn’t establish that the rest of a migration is ready.
