---
title: "How Despia was Created"
seoTitle: "How Despia was Created"
seoDescription: "Read the story behind Despia, from WebView experiments to a mobile runtime for web developers, and find the current guide for building your first app."
datePublished: 2025-06-29T20:32:11.090Z
cuid: cmci4lxle000102l3105kcyzn
slug: how-despia-was-created
cover: https://cdn.hashnode.com/res/hashnode/image/stock/unsplash/tysecUm5HJA/upload/fa0be90b7b8b109e0869b86b9d261a37.jpeg
tags: android-app-development, ios, android, ios-app-development, cicd-cjy1vtdk2005kjjs17n8couc3

---

In 2011, long before hybrid mobile frameworks were common, John created a lightweight runtime called **Advanced Web View**. At just 14 years old, he built a framework that allowed web apps to be packaged into native iOS and Android binaries. It filled a technical gap that wasn’t broadly addressed at the time and quietly became a foundational tool for web-to-native workflows.

This framework predated popular solutions like Capacitor and served as a foundational prototype for hybrid app development before the category had a name.

In 2024, John partnered with **NoCode ProCode**, a tool-builder and content creator in the no-code space, to bring the framework into a modern context. Instead of competing with Capacitor-based solutions, they combined their strengths to build something new.

The result is [**Despia**](https://despia.com/), a platform that merges a proven hybrid runtime with a one-click build pipeline, native SDK access, and automatic code signing. The platform is designed for developers, product teams, and no-code users looking for a fast, reliable path from web app to native deployment.

## What changed for web developers?

The practical question behind the project was how to keep a working website while adding the parts that need a phone. Consider a customer who opens a booking page on a laptop, then needs to find that booking at the venue. The website already knows the customer and the booking. The mobile app can give them a faster way back to it.

A developer can add a [home screen shortcut](https://setup.despia.com/native-features/quick-actions), connect it to an existing web route and keep the booking checks on the server. The work splits across two places. The website handles the customer’s data. The mobile build registers the shortcut with the operating system.

## From the original idea to the current product

If you’re following an older demonstration, check the current documentation for the release steps. Build settings, integrations and available plans have changed over time.

1. Start with the [current Despia introduction](https://setup.despia.com/introduction) and open your published application on a phone.
2. Pick a feature that needs an installed app. For the booking example, try the shortcut while signed in and again with an expired session.
3. Compare a [website update and a native rebuild](https://setup.despia.com/best-practices/updates/overview). A change to a booking description and a change to the phone’s icon menu follow different release paths.

The original design decision is still visible in that workflow. Teams can keep improving the web product while deciding which interactions deserve a native integration. For current plans and availability, visit [Despia](https://despia.com/).

For a current overview of the product, see [what Despia does for an existing web app](https://blog.despia.com/what-is-despia).