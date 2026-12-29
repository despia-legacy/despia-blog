---
title: "WebView or Native Rebuild for an Existing Web App?"
seoTitle: "WebView or Native Rebuild for an Existing Web App?"
seoDescription: "Decide whether to wrap a working web app or rebuild the mobile interface. Test the hardest interaction and compare long-term maintenance costs."
datePublished: 2026-07-08T14:59:31.679Z
cuid: cmrc7eq4n00000aja0icw68r5
slug: convert-a-web-app-to-a-native-app-wrapper-or-rebuild
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/20e066a7-db0a-4a9f-b7fa-6621c5149efa.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/20e066a7-db0a-4a9f-b7fa-6621c5149efa.png
tags: react-native, webview, webapp, appstore, googleplay

---

Before rewriting a working web app, test the interaction most likely to fail on a phone. That single result can change the estimate for the entire project.

## Pick the hardest part of the app

Choose an interaction that depends on scrolling, keyboard behavior, gestures, hardware or unreliable connectivity. Use real data on a representative phone. Compare time to first useful screen, whether the task finishes and what happens after the phone locks.

## Compare the three paths

A Despia build keeps your web screens and supplies supported native actions. [Capacitor](https://capacitorjs.com/docs) gives a development team a way to maintain its own native projects and plugins. A separate mobile interface lets you redesign navigation and rendering around the phone.

If the issue is a supported device action, try the SDK call before estimating a rewrite. If the issue is the core rendering or interaction model, use a small dedicated mobile prototype to test it directly.

## What should the estimate include?

Budget for feature parity, migration of existing accounts, handling old app links, testing updates and supporting the website after launch. Ask who maintains both implementations a year later.

Compare [Capacitor maintenance costs with the Despia license](https://blog.despia.com/despia-vs-capacitor-the-real-cost-over-10-years).

For a visual builder example, compare a [WeWeb PWA and an installed mobile build](https://blog.despia.com/weweb-pwas-vs-weweb-native-apps-with-despia-what-you-really-need-to-know) using the same button workflow.

Check [Despia’s update model](https://setup.despia.com/best-practices/updates/overview). You can [build and test the mobile app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=convert-a-web-app-to-a-native-app-wrapper-or-rebuild&utm_content=home_1) using your published project.

For a release-by-release example, [check which changes can ship through the web app](https://blog.despia.com/update-your-app-without-app-store-resubmission) and which require new native builds.