---
title: "How to Update Your Lovable Mobile App Without Resubmitting It to the App Store"
seoTitle: "Lovable OTA Updates for iOS and Android with Despia"
seoDescription: "Use Lovable OTA updates with Despia to publish changes to your web interface on iOS and Android. Learn when to rebuild and how to fix a stale screen."
datePublished: 2026-12-23T09:30:00.000Z
cuid: cmxzxn28p000208ld5latgwqm
slug: lovable-ota-updates
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dc845368-b284-4aef-8914-977dfeec9fea.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dc845368-b284-4aef-8914-977dfeec9fea.png
tags: ios, android, webview, ota, lovable

---

If you’ve turned your Lovable project into an iOS and Android app, do you have to submit a new version to both stores every time you change something in Lovable? With Despia, a change to an existing web screen can reach your installed app as soon as it loads the updated deployment.

That’s an over-the-air update, usually shortened to OTA. Here’s how to use it, what still requires a new build and what to check if your phone keeps showing the old version.

## How do Lovable updates reach the installed app?

When you [connect your Lovable project to Despia](https://setup.despia.com/platform-support/lovable), you give Despia the published URL. The native iOS and Android apps open your interface from that address. They can also use native features included in the installed build.

Change a heading in Lovable, publish the project and open the production URL in a browser. Once you see the new heading there, load the page again in the installed app. You’ve just tested the entire update path without uploading another binary.

An already open page may still have the previous JavaScript in memory. Publishing doesn’t force an immediate refresh in every user’s hands.

## What can I change without another store submission?

| Change | How it reaches the installed app |
| --- | --- |
| Fix spacing, copy or validation on a web screen | Publish the updated web project |
| Change data returned by your backend | The app receives it on its next request |
| Use a native command the current build already supports | Publish the web code and check compatibility with older versions |
| Add a new permission, entitlement or native SDK | Build and distribute a new app version |
| Change the app icon packaged in the binary | Create a new native build |

A web deployment still has to respect the rules of each store. If a release materially changes the purpose or behavior of the app, review the applicable requirements before shipping it. [Despia’s update guide](https://setup.despia.com/best-practices/updates/overview) covers the distinction.

## Why does the website update while the mobile app stays the same?

Start with the URL in Despia. It’s common to have a Lovable preview, a published Lovable address and a custom domain open at the same time. Check the exact address the installed build uses, including any redirects.

Next, check your browser’s network panel. If the HTML still references an older JavaScript bundle, look at the deployment and caching headers before changing anything in the mobile app. If a service worker controls the page, check which version it serves when the phone goes back online.

There’s one more place to check if you enabled [Despia Local Server](https://setup.despia.com/local-server/reference). The app can load a downloaded web build from the device. Confirm that your deployment updates the files used by Local Server, then test a launch with a connection and a subsequent launch offline.

## What happens to users who haven’t updated the native app?

They can still receive the new web interface. That’s why it’s worth checking for a feature before displaying a control that depends on it.

For example, if you already use the Despia NPM package, you can check whether the installed runtime exposes contact records.

```javascript
import despia from 'despia-native'

const hasContactRecords = despia.contactsReadAvailable === true
```

Use that value to decide whether to offer the native option. Keep the existing web experience available on older builds. When a feature requires a native update, distribute the binary first and then enable the interface for versions that support it.

## Keep publishing from Lovable

[Read how Despia handles OTA updates](https://setup.despia.com/best-practices/updates/overview) or [connect your Lovable app to Despia](https://despia.com/). You can keep one web project for your website and your installed mobile apps.
