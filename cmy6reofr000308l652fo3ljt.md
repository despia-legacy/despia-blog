---
title: "Why Does My Lovable App Only Open as a Website on iPhone?"
seoTitle: "Why Does My Lovable App Only Open as a Website on iPhone?"
seoDescription: "Turn the Lovable website that opens in Safari into an iPhone app with Despia. Choose the customer URL, install through TestFlight and submit to Apple."
datePublished: 2026-12-28T04:10:41.067Z
cuid: cmy6reofr000308l652fo3ljt
slug: why-does-my-lovable-app-only-open-as-a-website-on-iphone
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8aeaac62-9bac-4258-920f-e2b708fccd1a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8aeaac62-9bac-4258-920f-e2b708fccd1a.png

---

If tapping your Lovable link opens Safari, you’re opening a web address. To let a customer install your existing web app from the App Store, you can use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=why-does-my-lovable-app-only-open-as-a-website-on-iphone&utm_content=home_1) to create a signed iOS app from that address.

## Which Lovable project do I need?

If your project already has a working mobile build, open the build invitation on your iPhone. A web preview alone won’t install it. If the experience you want to ship is the one on your published website, use the web project for the steps below.

[Open Despia Studio](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=why-does-my-lovable-app-only-open-as-a-website-on-iphone&utm_content=studio_1) and paste the Lovable app’s published URL into **Dynamic App Store Source**. For an ordering app, choose the page that lets customers pick a location and browse the menu. Avoid the editor link or a temporary checkout session. [See the Lovable connection guide](https://setup.despia.com/platform-support/lovable).

## Get an icon that opens the installed iPhone app

Add an icon and name in Studio. [Register your Apple bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and create the App Store Connect entry under the main ID. In Despia, open **Publish → iOS → Build Settings → Add Development Team** and [connect the App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) using its .p8 file, Key ID and Issuer ID.

Choose **Publish App** for iOS. Assign the processed build to a TestFlight internal group and invite an eligible tester. Open that invitation on your iPhone and install through TestFlight. Start the app from its icon. You should reach the menu without having to find the original Lovable link.

## Make the app available to customers

1. Choose a location and add an item.
2. Return to the menu, then reopen the cart. Check that the item and location still match.
3. Restart the order at another location and check that unavailable items are flagged.

Give Apple a way to try the order flow without dispatching a real order. Supply screenshots and privacy details, select the tested build in App Store Connect and choose **Add for Review**. Open the submission and click [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

A customer can install the public app once Apple approves it and you release it. If the icon is missing, check that TestFlight shows the app as installed under the invited account. A normal website link can still open Safari. If you want a product link to open the installed app, [set up deep links](https://blog.despia.com/lovable-deep-links).

For the other store, [use the same Lovable project on Google Play](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

Once the website opens correctly on the phone, [build the Lovable mobile app from its published URL](https://blog.despia.com/convert-lovable-to-a-mobile-app-for-ios-and-android) and compare the installed launch with the browser visit.